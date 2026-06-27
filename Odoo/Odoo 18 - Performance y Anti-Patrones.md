# Odoo 18 — Performance y Anti-Patrones

> Extraído de skill `odoo-code-review` — sección Performance (18%) y ORM (28%)

Ver también: [[Odoo 18 - Desarrollo]]

---

## Anti-Patrones — Tabla Rápida

| Anti-Patrón | Consecuencia | Fix |
|-------------|-------------|-----|
| `search()` dentro de loop | N+1 queries | `search_read()` con dominio `IN` |
| `browse()` dentro de loop | N queries | Batch con `env[model].browse(ids)` |
| `create()` dentro de loop | N INSERTs | `create([{...}, {...}])` |
| `write()` dentro de loop | N UPDATEs | `recordset.write({...})` |
| `unlink()` dentro de loop | N DELETEs | `recordset.unlink()` |
| Override `unlink()` para validar | Rompe desinstalación de módulo | `@api.ondelete(at_uninstall=False)` |
| `@api.depends('a')` accede `a.b` | N queries al campo | Agregar `@api.depends('a.b')` |
| `Float` para dinero | Problemas de precisión | `Monetary` |
| `<tree>` en Odoo 18 | Deprecated | `<list>` |
| `Exception` genérica | Mala UX | `UserError`, `ValidationError` |
| UniqueViolation sin savepoint | Transacción abortada | `with self.env.cr.savepoint():` |
| `noupdate="0"` en datos de referencia | Datos pisados en update | `noupdate="1"` |
| `fields_get()` sin filtro | Lento con muchos campos | `search_read()` con campos explícitos |
| `compute` sin `store=True` en list view | N computes al renderizar | Evaluar `store=True` + trigger correcto |
| SQL directo sin `invalidate_all()` | ORM lee datos viejos del cache | `self.env.invalidate_all()` después |

---

## N+1 — Detección y Fix

```python
# ❌ N+1 clásico
orders = self.env['sale.order'].search([('state', '=', 'sale')])
for order in orders:
    partner = self.env['res.partner'].search([('id', '=', order.partner_id.id)])
    # → 1 query por orden

# ✅ Fix con IN domain
orders = self.env['sale.order'].search([('state', '=', 'sale')])
partner_ids = orders.mapped('partner_id').ids
partners = self.env['res.partner'].search([('id', 'in', partner_ids)])
# → 1 sola query

# ✅ Mejor aún con search_read si solo necesitás datos
data = self.env['sale.order'].search_read(
    [('state', '=', 'sale')],
    ['name', 'partner_id', 'amount_total']
)
```

---

## Prefetch automático

Odoo hace prefetch automático cuando accedés a campos relacionados en un recordset. Esto es correcto:

```python
orders = self.env['sale.order'].search([...])
for order in orders:
    # ✅ partner_id.name se prefetchea automáticamente para todos los orders
    print(order.partner_id.name)
```

Pero falla si usás `browse()` de a uno:

```python
# ❌ Pierde prefetch
for order_id in order_ids:
    order = self.env['sale.order'].browse(order_id)
    print(order.partner_id.name)  # N queries

# ✅ Browse todos juntos
orders = self.env['sale.order'].browse(order_ids)
for order in orders:
    print(order.partner_id.name)  # 1 query (prefetch)
```

### `prefetch_fields=False` — trampa silenciosa

```python
# ❌ Deshabilita el prefetch para todo el contexto
records = self.env['sale.order'].with_context(prefetch_fields=False).browse(ids)
for r in records:
    print(r.partner_id.name)  # N queries — prefetch desactivado

# Usarlo solo si necesitás leer 1-2 campos de un recordset enorme
# y no querés que el prefetch cargue todos los campos en memoria
```

---

## read_group — Para agregados

```python
# ✅ Nunca sumar en Python si podés en DB
result = self.env['account.move.line'].read_group(
    domain=[('account_id', '=', account_id)],
    fields=['debit:sum', 'credit:sum'],
    groupby=['account_id']
)
total_debit = result[0]['debit'] if result else 0
```

---

## Transacciones y Savepoints

```python
# ❌ UniqueViolation sin savepoint — aborta toda la transacción
try:
    self.env['my.model'].create({'unique_field': value})
except Exception:
    pass  # ya es tarde, la transacción está rota

# ✅ Con savepoint
try:
    with self.env.cr.savepoint():
        self.env['my.model'].create({'unique_field': value})
except Exception:
    pass  # solo el savepoint se revirtió, la transacción sigue viva
```

---

## Advisory Locks — Para operaciones concurrentes

```python
# Previene que dos workers procesen el mismo recurso simultáneamente
def _process_exclusive(self):
    lock_id = hash(('my_lock', self.id)) % (2**31)
    self.env.cr.execute('SELECT pg_try_advisory_xact_lock(%s)', [lock_id])
    got_lock = self.env.cr.fetchone()[0]
    if not got_lock:
        return  # otro worker lo está procesando
    # procesar...
```

---

## Binarios — bin_size

```python
# ✅ Evita cargar el binario completo en search_read
data = self.env['ir.attachment'].search_read(
    [('res_model', '=', 'sale.order')],
    ['name', 'datas'],
    context={'bin_size': True}  # datas devuelve el tamaño, no el contenido
)
```

---

## Índices y Schema

### `index` en campos — tipos disponibles

Definidos en `odoo/fields.py`. El parámetro `index` acepta:

| Valor | Tipo de índice | Cuándo usarlo |
|-------|---------------|---------------|
| `True` o `"btree"` | B-tree estándar | Many2one, campos usados en `domain`, FK frecuentes |
| `"btree_not_null"` | B-tree sin NULLs | Campos donde NULL es el caso común y nunca se busca NULL |
| `"trigram"` | GIN con trigramas | Búsqueda de texto libre (`ilike`), v16+ |
| `False` o `None` | Sin índice (default) | Campos que solo se muestran, no se filtran |

```python
# ✅ Índice B-tree para FK frecuente
partner_id = fields.Many2one('res.partner', index=True)

# ✅ Índice para fecha usada en dominios de búsqueda
date = fields.Date(index=True)  # ejemplo real en l10n_ar_eynes

# ✅ Trigram para búsqueda de texto (v16+)
reference = fields.Char(index='trigram')

# ❌ NO indexar campos que cambian frecuentemente
# (state con muchos cambios de estado genera fragmentación)
state = fields.Selection([...])  # no index salvo que se filtre mucho
```

### Índices compuestos con `init()`

Para índices multi-columna que el ORM no puede crear directamente, usar `init()`:

```python
# ✅ Ejemplo real de stock.move en Odoo core
def init(self):
    self._cr.execute(
        'SELECT indexname FROM pg_indexes WHERE indexname = %s',
        ('stock_move_product_location_index',)
    )
    if not self._cr.fetchone():
        self._cr.execute(
            'CREATE INDEX stock_move_product_location_index '
            'ON stock_move (product_id, location_id, location_dest_id, company_id, state)'
        )
```

El chequeo previo hace que el `init()` sea idempotente — no falla si el índice ya existe.

### `_sql_constraints` — Unicidad a nivel DB

```python
_sql_constraints = [
    ('name_company_uniq', 'unique(name, company_id)',
     'Ya existe un registro con ese nombre en esta empresa.'),
    ('code_uniq', 'unique(code)',
     'El código debe ser único.'),
]
```

Diferencia con `@api.constrains`: `_sql_constraints` es una constraint de DB (más robusta ante concurrencia), `@api.constrains` corre en Python (permite lógica compleja).

### Cuándo NO agregar índices

- Campos que cambian frecuentemente (generan fragmentación y ralentizan writes)
- Tablas muy pequeñas (el full scan es igual de rápido)
- Campos que siempre tienen el mismo valor (baja cardinalidad)
- No duplicar índices: Odoo ya indexa `id` y los campos con `unique` constraint

---

## `with_context()` — Trampas de performance

`with_context()` crea un nuevo entorno, lo cual es barato por sí mismo. El problema está en los valores que se pasan:

```python
# ✅ Sin impacto en performance
records = self.with_context(mail_notrack=True)

# ⚠️ Deshabilita prefetch — usar solo cuando sea necesario
records = self.with_context(prefetch_fields=False)

# ⚠️ Expande el dominio de todos los searches dentro del contexto
records = self.with_context(active_test=False)

# ✅ Para operaciones masivas donde el chatter es innecesario
self.with_context(
    mail_notrack=True,
    tracking_disable=True,
    mail_activity_automation_skip=True,
).write({'state': 'done'})
```

### `company_id` vs `allowed_company_ids`

```python
# ❌ Fuerza una sola compañía, puede romper vistas multi-empresa
self.with_context(company_id=1)

# ✅ Permite múltiples compañías (v17+)
self.with_context(allowed_company_ids=[1, 2])
```

---

## `sudo()` — Impacto en performance y seguridad

`sudo()` retorna el mismo recordset bajo el usuario administrador. Su impacto en performance es real:

```python
# sudo() elimina los WHERE extra generados por record rules
# → queries más simples y rápidas en tablas con muchos registros filtrados

# ✅ Cuando las record rules son el cuello de botella
# (por ejemplo, multi-empresa con muchos registros por compañía)
total = self.env['account.move.line'].sudo().search_count([
    ('account_id', '=', account_id)
])

# ❌ No usar sudo() para evitar errores de acceso sin entender la causa
# ❌ No usar en controllers sin verificar permisos antes
```

**Regla**: usar `sudo()` solo cuando el usuario legítimamente necesita acceder a datos
a los que no tiene acceso directo, y siempre con un comentario explicando el por qué.

---

## Computed fields: `store=True` vs tiempo real

### La decisión

| Caso | Decisión | Motivo |
|------|----------|--------|
| Campo en list/tree view | `store=True` | Evita N computes al renderizar la lista |
| Campo en form view solo | Sin store | No penaliza writes innecesariamente |
| Campo usado en `domain` o `search()` | `store=True` obligatorio | Un campo no stored no es searchable |
| Campo usado en `read_group` | `store=True` recomendado | Agregados sobre computed son complejos |
| Campo que cambia muy frecuentemente | Evaluar cuidadosamente | `store=True` genera N UPDATEs al trigger |

### `compute_sudo`

```python
# Definido en odoo/fields.py — comportamiento por defecto:
# - stored fields: compute_sudo=True (el ORM los recalcula sin restricciones)
# - non-stored fields: compute_sudo=False
# - related fields: compute_sudo=True

# ✅ Explícito cuando el compute necesita ver registros de otras compañías
total_group = fields.Float(
    compute='_compute_total_group',
    store=True,
    compute_sudo=True,  # necesita ver movimientos de todas las compañías
)

# ❌ compute_sudo=True en campos no stored sin store=True expone datos
# (el valor se calcula con sudo pero se devuelve al usuario)
```

### Ejemplo: campo en list view sin store

```python
# ❌ Para 100 registros en list → 100 computes, potencialmente 100*N queries
amount_pending = fields.Monetary(
    compute='_compute_amount_pending',
    # sin store=True
)

# ✅ Con store y depends bien definido → 1 query al leer la lista
amount_pending = fields.Monetary(
    compute='_compute_amount_pending',
    store=True,
)

@api.depends('invoice_ids.amount_residual', 'invoice_ids.state')
def _compute_amount_pending(self):
    for rec in self:
        rec.amount_pending = sum(
            inv.amount_residual
            for inv in rec.invoice_ids
            if inv.state == 'posted'
        )
```

---

## Flush e Invalidate

El ORM mantiene un cache en memoria. Cuando ejecutás SQL directo, el ORM no sabe que los datos cambiaron.

```python
# Patrón correcto para SQL masivo:

# 1. Forzar que el ORM escriba sus cambios pendientes antes del SQL
self.env.flush_all()

# 2. Ejecutar el SQL directo
self.env.cr.execute(
    "UPDATE my_table SET state = 'done' WHERE create_date < %s",
    [cutoff_date]
)

# 3. Limpiar el cache para que el ORM lea los datos actualizados
self.env.invalidate_all()
```

### Variantes más granulares

```python
# Invalidar solo un modelo
self.env['my.model'].invalidate_model()

# Invalidar solo ciertos campos de un recordset
self.invalidate_recordset(['state', 'amount_total'])

# flush_all() con flush=False en invalidate evita doble flush
self.env.flush_all()
self.env.cr.execute("...")
self.env.invalidate_all(flush=False)  # ya flusheamos arriba
```

---

## ORM vs SQL — Tabla de decisión

| Situación | Herramienta | Razón |
|-----------|-------------|-------|
| Búsqueda estándar | `search()` / `search_read()` | Record rules, prefetch, API estable |
| Agregados simples | `read_group()` | GROUP BY optimizado, tipado correcto |
| Aggregados complejos (HAVING, subconsultas) | SQL directo | `read_group` no lo soporta |
| UPDATE de miles de registros | SQL directo | Evita triggers ORM, mucho más rápido |
| DELETE masivo | SQL directo + `unlink()` para cleanup | ORM no escala para millones de rows |
| Conteo simple | `search_count()` | SELECT COUNT(*) eficiente |
| Conteo con GROUP BY | `read_group(lazy=False)` | Más eficiente que traer IDs |

```python
# ✅ SQL directo para update masivo
self.env.flush_all()
self.env.cr.execute("""
    UPDATE sale_order_line
    SET price_unit = price_unit * %s
    WHERE order_id IN (
        SELECT id FROM sale_order WHERE state = 'draft' AND company_id = %s
    )
""", [factor, self.env.company.id])
self.env.invalidate_all()
```

---

## Batch operations — patrones

### `create()` en batch

```python
# ❌ N INSERTs separados
for vals in list_of_vals:
    self.env['my.model'].create(vals)

# ✅ 1 INSERT con múltiples VALUES (o N pequeños batches)
self.env['my.model'].create(list_of_vals)

# ✅ Definir @api.model_create_multi en el modelo para soportar batch
@api.model_create_multi
def create(self, vals_list):
    # vals_list es siempre una lista (incluso si se llamó con un dict)
    for vals in vals_list:
        if not vals.get('ref'):
            vals['ref'] = self.env['ir.sequence'].next_by_code('my.seq')
    return super().create(vals_list)
```

### `write()` sobre recordset

```python
# ✅ 1 UPDATE con WHERE id IN (...)
records = self.env['sale.order'].search([('state', '=', 'draft')])
records.write({'state': 'cancel'})
# → UPDATE sale_order SET state='cancel' WHERE id IN (1,2,3,...)

# ✅ filtered() antes de write evita writes innecesarios
records.filtered(lambda r: r.amount_total > 0).write({'has_amount': True})
```

### `mapped()` vs list comprehension

```python
# ✅ mapped() en campos simples — más idiomático
names = records.mapped('name')
partner_ids = records.mapped('partner_id.id')

# ✅ Para transformaciones complejas, list comprehension es más claro
totals = [r.amount_total * r.currency_rate for r in records]
```

---

## Caché de métodos Python — `ormcache`

`ormcache` es un decorador LRU que cachea resultados de métodos de modelo a nivel de registry (compartido entre workers del mismo proceso).

```python
from odoo.tools import ormcache

class ResCountry(models.Model):
    _inherit = 'res.country'

    @ormcache('mode')
    def _get_countries_by_mode(self, mode='default'):
        # Este resultado se cachea por (db_name, model, method, mode)
        # Se invalida automáticamente cuando el registry se recarga
        return self.search([('active', '=', True)])
```

### Reglas de uso

```python
# ✅ Cachear resultados que dependen de datos que cambian raramente
@ormcache('self.env.uid', 'self.id')
def _get_user_config(self):
    return ...

# ✅ ormcache_context para incluir keys del context en la cache key
from odoo.tools import ormcache_context

@ormcache_context('self.id', keys=('lang',))
def _get_translated_name(self):
    return ...

# ❌ Nunca cachear recordsets — el cursor puede cerrarse
@ormcache()
def _get_config(self):
    return self.env['res.config.settings'].browse(1)  # MAL

# ✅ Cachear valores primitivos (str, int, dict, list)
@ormcache()
def _get_config(self):
    rec = self.env['res.config.settings'].browse(1)
    return {'value': rec.some_field}  # BIEN
```

### Invalidar el caché

```python
# Invalidar todo el cache del registry (todas las ormcaches)
self.env.registry.clear_all_caches()

# Nota: el método ormcache.clear() está deprecated desde v17
# NO usar: cache_instance.clear(model, *args)
```

---

## Profiling y Diagnóstico

### SQL logging en desarrollo

```python
# En odoo.conf o como variable de entorno
log_handler = odoo.sql_db:DEBUG

# O en código Python (solo para debugging temporal)
import logging
logging.getLogger('odoo.sql_db').setLevel(logging.DEBUG)
```

### `--dev=werkzeug` + logs

```bash
# Ver queries en consola durante desarrollo
./odoo-bin -d mydb --dev=werkzeug --log-sql
```

### Odoo Profiler integrado (v16+)

Acceder via: **Configuración → Técnico → Profiling**

- Genera un flamegraph de ejecución Python
- Muestra queries SQL y su tiempo
- Filtra por URL o usuario

### `EXPLAIN ANALYZE` en psql

```sql
-- Ver el plan de ejecución de una query lenta
EXPLAIN ANALYZE
SELECT so.id, so.name, rp.name as partner_name
FROM sale_order so
JOIN res_partner rp ON rp.id = so.partner_id
WHERE so.state = 'sale'
  AND so.date_order > '2024-01-01';

-- Buscar: Seq Scan en tablas grandes = candidato para índice
-- Buscar: rows=X loops=Y — si loops es alto, posible N+1
```

### Queries activas en PostgreSQL

```sql
-- Ver queries en ejecución (útil en producción)
SELECT pid, now() - pg_stat_activity.query_start AS duration, query, state
FROM pg_stat_activity
WHERE state != 'idle'
  AND query_start < now() - interval '5 seconds'
ORDER BY duration DESC;

-- Tablas con más sequential scans (candidatas para índices)
SELECT relname, seq_scan, idx_scan
FROM pg_stat_user_tables
ORDER BY seq_scan DESC
LIMIT 20;
```

---

## Anti-Patrones en XML y Vistas

### `domain` con `eval` en Many2one

```xml
<!-- ❌ domain con Python eval — se evalúa en cada render del form -->
<field name="product_id" domain="[('categ_id', '=', categ_id)]"/>

<!-- ✅ domain dinámico controlado desde Python cuando es posible -->
<!-- ✅ O domain estático cuando aplica -->
<field name="product_id" domain="[('type', '=', 'product')]"/>
```

### `attrs` deprecated en Odoo 17+

```xml
<!-- ❌ attrs deprecated — Odoo 17+ -->
<field name="discount" attrs="{'invisible': [('state', '!=', 'sale')], 'required': [('type', '=', 'discount')]}"/>

<!-- ✅ Atributos directos en Odoo 17/18 -->
<field name="discount"
       invisible="state != 'sale'"
       required="type == 'discount'"/>
```

### `on_change` pesado en el cliente

```python
# ❌ onchange que hace búsquedas pesadas
@api.onchange('partner_id')
def _onchange_partner_id(self):
    # Carga todos los datos del partner + historial de facturas
    self.payment_term_id = self.partner_id.property_payment_term_id
    invoices = self.env['account.move'].search([
        ('partner_id', '=', self.partner_id.id),
        ('state', '=', 'posted'),
    ])
    self.note = f"Tiene {len(invoices)} facturas"  # query innecesaria

# ✅ onchange mínimo — solo datos inmediatos del objeto relacionado
@api.onchange('partner_id')
def _onchange_partner_id(self):
    if self.partner_id:
        self.payment_term_id = self.partner_id.property_payment_term_id
        # prefetch automático — no genera query extra
```

---

## Scoring en Code Review

```
total = 0.28*orm + 0.14*fields + 0.14*decorators + 0.18*performance
      + 0.10*transaction + 0.04*views + 0.06*security + 0.06*controllers
```

| Score | Significado |
|-------|-------------|
| 9-10 | Excelente, merge sin observaciones |
| 7-8 | Bueno, mejoras menores |
| 5-6 | Promedio, anti-patrones claros |
| 3-4 | Malo, errores serios |
| 1-2 | No mergear |

---

## Ver también

- [[Odoo/Desarrollo - Reportes SQL|Reportes SQL]]
- [[Odoo/Odoo 18 - Desarrollo|ORM y Desarrollo]]
