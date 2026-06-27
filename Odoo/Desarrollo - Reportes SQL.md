# Reportes SQL y Vistas PostgreSQL

> Referencia para construir reportes analíticos en Odoo usando SQL views, `_auto = False`, `read_group()` y cursores directos. Complementa [[Odoo/Desarrollo - Reportes QWeb|Reportes QWeb]] (PDF/HTML).

---

## 1. Cuándo usar SQL en vez de ORM

### Usar SQL / `_auto = False` cuando

- Se necesitan **agregados complejos** con `GROUP BY` sobre múltiples tablas que el ORM no puede expresar en una sola llamada
- El reporte es de **solo lectura** y combina datos de varias tablas con `JOIN`
- Se construyen **dashboards** con vistas `graph` y `pivot` que necesitan datos pre-calculados
- La query implica funciones analíticas (`OVER`, `PARTITION BY`, `DISTINCT ON`, CTEs)
- Se necesita una **materialized view** para pre-calcular datos pesados (ver sección 6)

### Alternativas suficientes en muchos casos

| Caso | Alternativa ORM |
|------|----------------|
| Suma/conteo agrupado simple | `read_group()` |
| Lista filtrada con campos calculados | `search_read()` + `computed fields` |
| Reporte sobre un solo modelo | `fields.Float(compute=..., store=True)` + `read_group()` |
| Exportación Excel | `search_read()` con `fields` explícitos |

`read_group()` es suficiente para la mayoría de los dashboards. Recurrir a SQL cuando `read_group()` no puede expresar la lógica requerida.

---

## 2. Modelos de solo lectura: `_auto = False`

### Declaración del modelo

```python
# report/sale_report.py
from odoo import api, fields, models, tools

class SaleReport(models.Model):
    _name = "sale.report"
    _description = "Sales Analysis Report"
    _auto = False          # Odoo NO crea la tabla — la view la crea init()
    _rec_name = 'date'
    _order = 'date desc'

    # Campos idénticos a modelo normal, todos readonly=True
    name = fields.Char(string="Order Reference", readonly=True)
    date = fields.Datetime(string="Order Date", readonly=True)
    partner_id = fields.Many2one('res.partner', string="Customer", readonly=True)
    company_id = fields.Many2one('res.company', readonly=True)
    product_id = fields.Many2one('product.product', string="Product", readonly=True)
    state = fields.Selection([
        ('draft', 'Draft'),
        ('sale', 'Sales Order'),
        ('cancel', 'Cancelled'),
    ], string="Status", readonly=True)
    price_subtotal = fields.Monetary(string="Untaxed Total", readonly=True)
    currency_id = fields.Many2one('res.currency', compute='_compute_currency_id')
    nbr = fields.Integer(string="# of Lines", readonly=True)
    discount = fields.Float(string="Discount %", readonly=True, group_operator='avg')

    @api.depends_context('allowed_company_ids')
    def _compute_currency_id(self):
        self.currency_id = self.env.company.currency_id

    def init(self):
        tools.drop_view_if_exists(self.env.cr, self._table)
        self.env.cr.execute("""
            CREATE OR REPLACE VIEW %s AS (
                SELECT
                    MIN(l.id) AS id,
                    s.name AS name,
                    s.date_order AS date,
                    s.partner_id AS partner_id,
                    s.company_id AS company_id,
                    l.product_id AS product_id,
                    s.state AS state,
                    SUM(l.price_subtotal) AS price_subtotal,
                    COUNT(*) AS nbr,
                    l.discount AS discount
                FROM sale_order_line l
                LEFT JOIN sale_order s ON s.id = l.order_id
                WHERE l.display_type IS NULL
                GROUP BY
                    l.product_id,
                    s.id,
                    s.name,
                    s.date_order,
                    s.partner_id,
                    s.company_id,
                    s.state,
                    l.discount
            )
        """ % self._table)
```

### Punto clave: `_table_query` (Odoo 17+)

A partir de Odoo 16/17, el patrón moderno reemplaza `init()` con la propiedad `_table_query`:

```python
@property
def _table_query(self):
    return '%s %s %s' % (self._select(), self._from(), self._where())

@api.model
def _select(self):
    return 'SELECT line.id, line.product_id, ...'

@api.model
def _from(self):
    return 'FROM account_move_line line LEFT JOIN ...'

@api.model
def _where(self):
    return "WHERE move.move_type IN ('out_invoice', 'out_refund')"
```

Odoo gestiona el `CREATE OR REPLACE VIEW` automáticamente. Se puede seguir usando `init()` con `tools.drop_view_if_exists()`, pero `_table_query` es más limpio y facilita la herencia.

### Reglas de acceso (`security/ir.model.access.csv`)

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_sale_report,sale.report,model_sale_report,base.group_user,1,0,0,0
```

Solo `perm_read=1`. Intentar `create()`/`write()`/`unlink()` sobre un modelo `_auto=False` lanza `MissingError` o error de DB porque la view de PostgreSQL no es una tabla escribible.

### `_depends` — invalidación de caché

```python
_depends = {
    'sale.order': ['name', 'state', 'partner_id', 'date_order'],
    'sale.order.line': ['price_subtotal', 'product_id', 'discount'],
}
```

Indica a Odoo qué modelos invalidan el caché de este reporte. Importante para que `read_group()` no devuelva datos stale.

---

## 3. Estructura de la query SQL en `init()`

### El campo `id` — obligatorio y único

La view **debe** exponer un `id` entero único por fila. Odoo lo requiere para el ORM:

```sql
-- Opción 1: id de una tabla base (cuando hay 1 fila por registro)
SELECT line.id, ...
FROM account_move_line line ...

-- Opción 2: MIN del id de línea (cuando se agrupan líneas)
SELECT MIN(l.id) AS id, ...
FROM sale_order_line l
GROUP BY s.id, l.product_id, ...

-- Opción 3: id sintético con row_number (cuando no hay id natural único)
SELECT row_number() OVER () AS id, ...
FROM (SELECT ...) subquery

-- Opción 4: combinación de ids (riesgo de colisión si los ids son grandes)
SELECT am.id + aml.id AS id, ...   -- CUIDADO: solo válido si la suma es siempre única
```

La opción `row_number() OVER ()` garantiza unicidad pero el id cambia en cada refresh de la view. Usar cuando no se necesita referenciar registros individuales desde fuera.

### Tablas de Odoo más comunes en JOINs

| Modelo Odoo | Tabla PostgreSQL |
|-------------|-----------------|
| `sale.order` | `sale_order` |
| `sale.order.line` | `sale_order_line` |
| `account.move` | `account_move` |
| `account.move.line` | `account_move_line` |
| `res.partner` | `res_partner` |
| `res.company` | `res_company` |
| `product.product` | `product_product` |
| `product.template` | `product_template` |
| `product.category` | `product_category` |
| `uom.uom` | `uom_uom` |
| `stock.move` | `stock_move` |
| `stock.move.line` | `stock_move_line` |
| `stock.quant` | `stock_quant` |
| `purchase.order` | `purchase_order` |
| `purchase.order.line` | `purchase_order_line` |
| `hr.employee` | `hr_employee` |
| `res.currency.rate` | `res_currency_rate` |

La convención es: puntos del `_name` se reemplazan por guión bajo.

### Manejo de NULLs y defaults seguros

```sql
-- COALESCE para valor default cuando puede ser NULL
COALESCE(l.discount, 0) AS discount,
COALESCE(partner.country_id, commercial_partner.country_id) AS country_id,

-- NULLIF para evitar división por cero
line.quantity / NULLIF(uom.factor, 0.0) AS qty_normalized,

-- CASE para evitar división por cero en currency_rate
CASE COALESCE(s.currency_rate, 0)
    WHEN 0 THEN 1.0
    ELSE s.currency_rate
END AS safe_rate,

-- Versión corta usada en Odoo core (sale_report.py)
CASE COALESCE(s.currency_rate, 0) WHEN 0 THEN 1.0 ELSE s.currency_rate END

-- Cantidad con conversión de UoM
SUM(l.product_uom_qty / u.factor * u2.factor) AS product_uom_qty,
```

### CTEs para queries complejas

```sql
CREATE OR REPLACE VIEW mi_reporte AS (
    WITH ultimos_precios AS (
        SELECT DISTINCT ON (product_tmpl_id)
            product_tmpl_id,
            price,
            create_date
        FROM product_supplierinfo
        ORDER BY product_tmpl_id, create_date DESC
    ),
    totales_por_pedido AS (
        SELECT order_id, SUM(price_subtotal) AS total
        FROM sale_order_line
        GROUP BY order_id
    )
    SELECT
        row_number() OVER () AS id,
        s.partner_id,
        s.date_order,
        tp.total,
        up.price AS ultimo_precio_compra
    FROM sale_order s
    LEFT JOIN totales_por_pedido tp ON tp.order_id = s.id
    LEFT JOIN sale_order_line sol ON sol.order_id = s.id
    LEFT JOIN product_product pp ON pp.id = sol.product_id
    LEFT JOIN ultimos_precios up ON up.product_tmpl_id = pp.product_tmpl_id
)
```

---

## 4. `read_group()` — agregados sin SQL custom

`read_group()` es el método ORM para `GROUP BY`. Evita SQL custom para la mayoría de dashboards.

### Sintaxis

```python
result = self.env['sale.order'].read_group(
    domain=[('state', '=', 'sale'), ('date_order', '>=', '2024-01-01')],
    fields=['amount_total:sum', 'partner_id', 'user_id'],
    groupby=['partner_id', 'date_order:month'],
    lazy=False,
    limit=100,
    offset=0,
    orderby='amount_total desc',
)
# Cada elemento del resultado es un dict con los campos y __count
for row in result:
    print(row['partner_id'], row['amount_total'], row['__count'])
```

### Operadores de agregación

| Operador | Descripción |
|----------|-------------|
| `sum` | `SUM(campo)` |
| `avg` | `AVG(campo)` |
| `min` | `MIN(campo)` |
| `max` | `MAX(campo)` |
| `count_distinct` | `COUNT(DISTINCT campo)` |

Sintaxis: `'campo:operador'` en la lista `fields`.

### Truncación de fechas en `groupby`

```python
groupby=['date_order:day']      # por día
groupby=['date_order:week']     # por semana ISO
groupby=['date_order:month']    # por mes (más común)
groupby=['date_order:quarter']  # por trimestre
groupby=['date_order:year']     # por año
```

### `lazy=False` — qué cambia

- `lazy=True` (default): agrupa solo por el primer campo de `groupby`. Los grupos anidados se expanden bajo demanda desde la UI.
- `lazy=False`: agrupa por **todos** los campos de `groupby` en una sola query. Necesario cuando se consume el resultado en Python directamente.

### Limitaciones vs SQL puro

- No puede hacer `JOIN` con modelos no relacionados directamente
- No soporta `DISTINCT ON`, CTEs, funciones analíticas (`OVER`)
- No puede computar ratios o porcentajes entre grupos
- No permite `HAVING` (filtros post-agrupación sobre agregados)
- Para estas necesidades, usar `_auto = False` + SQL view

---

## 5. Queries SQL directas con `self.env.cr.execute()`

### Cuándo usarlo

- Performance crítica donde incluso `read_group()` genera queries ineficientes
- Queries con `OVER`, `PARTITION BY`, `LATERAL JOIN`
- Operaciones de mantenimiento/migración de datos
- Dentro de `init()` para crear la view

**Nunca** usar para lógica de negocio que podría expresarse con ORM — rompe el cache, las reglas de acceso y el multi-company.

### Parametrización correcta (prevención de SQL injection)

```python
# CORRECTO — parámetros como segundo argumento (psycopg2 los escapa)
self.env.cr.execute(
    "SELECT id, name FROM res_partner WHERE country_id = %s AND active = %s",
    (country_id, True)
)

# CORRECTO — para listas usar IN con tuple
partner_ids = [1, 2, 3]
self.env.cr.execute(
    "SELECT id, name FROM res_partner WHERE id IN %s",
    (tuple(partner_ids),)   # psycopg2 convierte tuple a (1,2,3)
)

# INCORRECTO — nunca formatear strings con valores de usuario
self.env.cr.execute(
    "SELECT * FROM res_partner WHERE name = '%s'" % user_input  # SQL INJECTION
)

# Para nombres de tabla/columna (no pueden parametrizarse con %s):
# usar AsIs o validar contra whitelist
from psycopg2 import sql as psql
query = psql.SQL("SELECT {} FROM {}").format(
    psql.Identifier(column_name),
    psql.Identifier(table_name),
)
self.env.cr.execute(query)
```

### Métodos de fetch

```python
self.env.cr.execute("SELECT id, name, email FROM res_partner WHERE id = %s", (partner_id,))

# Un solo registro como tupla
row = self.env.cr.fetchone()          # (1, 'ACME', 'acme@example.com') o None

# Todos como lista de tuplas
rows = self.env.cr.fetchall()         # [(1, 'ACME', ...), (2, 'Beta', ...)]

# Todos como lista de dicts (más legible, evita errores por posición)
rows = self.env.cr.dictfetchall()     # [{'id': 1, 'name': 'ACME', ...}, ...]

# Fetch parcial (útil para grandes volúmenes)
rows = self.env.cr.fetchmany(size=100)
```

### Sincronización con el cache del ORM

Cuando se escribe directo a la DB con `execute()`, el cache del ORM no se entera. Invalidar si es necesario:

```python
# Después de modificar registros con SQL directo
self.env['res.partner'].invalidate_model(['name', 'email'])

# O para registros específicos
self.env['res.partner'].browse(partner_ids).invalidate_recordset()

# Forzar flush del ORM antes de ejecutar SQL (para leer datos que el ORM aún no escribió)
self.env.flush_all()
self.env.cr.execute("SELECT ...")
```

---

## 6. Materialized Views — datos pre-calculados

Una variante del patrón `_auto = False` es usar `MATERIALIZED VIEW` en lugar de `VIEW`. La diferencia:

| | `VIEW` | `MATERIALIZED VIEW` |
|---|---|---|
| Datos | Calculados en cada consulta | Almacenados en disco |
| Performance | Lenta si la query base es pesada | Rápida (acceso directo) |
| Actualización | Siempre al día | Requiere `REFRESH` manual o por cron |
| Índices | No soporta | Soporta índices propios |

### Patrón con MATERIALIZED VIEW (ejemplo real de gross_profit_report)

```python
from odoo import api, fields, models

class GrossProfitReport(models.Model):
    _name = "gross.profit.report"
    _description = "Gross Profit Report"
    _auto = False

    invoice_date = fields.Date("Invoice Date", readonly=True)
    product_id = fields.Many2one('product.product', "Product", readonly=True)
    net = fields.Float("Venta Neta", readonly=True)
    gross_profit = fields.Float("Gross Profit", readonly=True)

    @api.model
    def init(self):
        # Drop y recrear la materialized view en cada upgrade
        self.env.cr.execute(
            "DROP MATERIALIZED VIEW IF EXISTS %s CASCADE" % self._table
        )
        self.env.cr.execute("""
            CREATE MATERIALIZED VIEW %s AS (
                SELECT
                    row_number() OVER () AS id,
                    am.invoice_date,
                    aml.product_id,
                    SUM(-aml.balance) AS net,
                    SUM(-aml.balance - COALESCE(aml.quantity * pp.standard_price, 0)) AS gross_profit
                FROM account_move_line aml
                JOIN account_move am ON am.id = aml.move_id
                JOIN product_product pp ON pp.id = aml.product_id
                WHERE am.move_type IN ('out_invoice', 'out_refund')
                  AND am.state = 'posted'
                  AND aml.display_type = 'product'
                GROUP BY am.invoice_date, aml.product_id
            )
        """ % self._table)

    @api.model
    def refresh_view(self):
        """Llamar desde cron para actualizar datos."""
        self.env.cr.execute(
            "REFRESH MATERIALIZED VIEW %s" % self._table
        )
```

### Cron para refresh automático

```xml
<record id="ir_cron_refresh_gross_profit" model="ir.cron">
    <field name="name">Refresh Gross Profit Materialized View</field>
    <field name="model_id" ref="model_gross_profit_report"/>
    <field name="state">code</field>
    <field name="code">model.refresh_view()</field>
    <field name="interval_number">1</field>
    <field name="interval_type">days</field>
    <field name="numbercall">-1</field>
</record>
```

---

## 7. `bi_sql_editor` (OCA) — SQL reports sin código

Disponible en los proyectos: `macro17`, `kasch`, `ypf17`, `aceros21` (instalado en `reporting-engine`).

### Qué es

Módulo OCA que permite crear reportes SQL desde la interfaz de Odoo, sin necesidad de un módulo custom. Genera automáticamente el modelo, las vistas y el menú.

Ruta en UI: **Configuración > Técnico > BI SQL Views** (o **Reporting > BI SQL Views**).

### Flujo de uso

1. Crear un `BI SQL View` con nombre técnico (ej: `ventas_por_mes`)
2. Escribir la query SQL en el campo "SQL Query" — debe incluir una columna `id`
3. Validar la query (botón "Validate SQL Expression")
4. Odoo genera el modelo `x_bi_sql_view.ventas_por_mes` y crea la view en PostgreSQL
5. Definir los campos que se expondrán y sus etiquetas
6. Crear la acción/menú con el botón "Create UI"
7. El reporte aparece con vistas `tree`, `pivot` y `graph`

Soporta tanto `VIEW` normal como `MATERIALIZED VIEW` (campo "Is Materialized View").

### Limitaciones vs módulo custom

- El nombre del modelo siempre tiene prefijo `x_bi_sql_view.` — no es configurable
- No se puede agregar lógica Python al modelo (campos compute, onchange, etc.)
- El `_depends` para invalidación de caché no se configura
- Más difícil de versionar en git (está en la base de datos)
- No permite herencia del modelo ni override de métodos ORM

### Cuándo elegir cada uno

| Situación | Elección |
|-----------|----------|
| Reporte interno rápido, sin necesidad de CI/CD | `bi_sql_editor` |
| Reporte que va a un módulo custom del cliente | Módulo custom con `_auto=False` |
| Necesita campos compute o lógica Python | Módulo custom obligatoriamente |
| Prototipado de query antes de codificar | `bi_sql_editor` → luego migrar a módulo |

---

## 8. Vistas XML sobre modelos `_auto = False`

### Vistas list, graph y pivot

```xml
<!-- views/sale_report_views.xml -->

<!-- Vista Lista -->
<record id="view_sale_report_tree" model="ir.ui.view">
    <field name="name">sale.report.tree</field>
    <field name="model">sale.report</field>
    <field name="arch" type="xml">
        <list string="Sales Analysis" editable="false">
            <field name="date"/>
            <field name="partner_id"/>
            <field name="product_id"/>
            <field name="state"/>
            <field name="nbr" sum="# of Lines"/>
            <field name="price_subtotal" sum="Total" widget="monetary"
                   options="{'currency_field': 'currency_id'}"/>
            <field name="discount" avg="Avg Discount"/>
            <field name="currency_id" invisible="1"/>
        </list>
    </field>
</record>

<!-- Vista Graph (predeterminada para dashboards) -->
<record id="view_sale_report_graph" model="ir.ui.view">
    <field name="name">sale.report.graph</field>
    <field name="model">sale.report</field>
    <field name="arch" type="xml">
        <graph string="Sales Analysis" type="bar">
            <field name="date" interval="month"/>
            <field name="price_subtotal" type="measure"/>
        </graph>
    </field>
</record>

<!-- Vista Pivot -->
<record id="view_sale_report_pivot" model="ir.ui.view">
    <field name="name">sale.report.pivot</field>
    <field name="model">sale.report</field>
    <field name="arch" type="xml">
        <pivot string="Sales Analysis" display_quantity="true">
            <field name="date" interval="month" type="col"/>
            <field name="partner_id" type="row"/>
            <field name="price_subtotal" type="measure"/>
            <field name="nbr" type="measure"/>
        </pivot>
    </field>
</record>

<!-- Vista Search con filtros y groupby predefinidos -->
<record id="view_sale_report_search" model="ir.ui.view">
    <field name="name">sale.report.search</field>
    <field name="model">sale.report</field>
    <field name="arch" type="xml">
        <search string="Sales Analysis">
            <field name="partner_id"/>
            <field name="product_id"/>
            <filter string="My Sales" name="my_sales"
                    domain="[('user_id', '=', uid)]"/>
            <filter string="Confirmed" name="confirmed"
                    domain="[('state', '=', 'sale')]"/>
            <separator/>
            <filter string="Order Date" name="date" date="date"/>
            <group expand="0" string="Group By">
                <filter string="Customer" name="group_partner"
                        context="{'group_by': 'partner_id'}"/>
                <filter string="Product" name="group_product"
                        context="{'group_by': 'product_id'}"/>
                <filter string="Month" name="group_month"
                        context="{'group_by': 'date:month'}"/>
                <filter string="Status" name="group_state"
                        context="{'group_by': 'state'}"/>
            </group>
        </search>
    </field>
</record>

<!-- Acción de ventana -->
<record id="action_sale_report" model="ir.actions.act_window">
    <field name="name">Sales Analysis</field>
    <field name="res_model">sale.report</field>
    <field name="view_mode">graph,pivot,list</field>
    <field name="context">{'search_default_confirmed': 1}</field>
</record>
```

### Atributos de campo en vistas pivot/graph

```xml
<!-- En pivot: type puede ser row, col o measure -->
<field name="partner_id" type="row"/>
<field name="date" interval="month" type="col"/>
<field name="price_subtotal" type="measure"/>

<!-- En graph: type="measure" para el eje Y -->
<field name="date" interval="month"/>   <!-- eje X -->
<field name="price_subtotal" type="measure"/>  <!-- eje Y -->

<!-- Tipos de graph: bar (default), line, pie -->
<graph type="line">
```

---

## 9. Índices en vistas SQL

La view de PostgreSQL es solo una query — **no tiene índices propios**. Los índices deben estar en las **tablas base**.

### `index=True` en el modelo fuente

```python
# En el modelo sale.order.line (tabla base)
class SaleOrderLine(models.Model):
    _name = 'sale.order.line'

    order_id = fields.Many2one('sale.order', index=True)   # ya tiene índice por FK
    product_id = fields.Many2one('product.product', index=True)
    date_order = fields.Datetime(related='order_id.date_order', store=True, index=True)
```

`index=True` en un campo stored crea un índice B-tree en PostgreSQL para esa columna.

### Índices manuales con `_sql_constraints` o migración

```python
# En el modelo o en un script de migración
self.env.cr.execute("""
    CREATE INDEX IF NOT EXISTS sale_order_line_date_idx
    ON sale_order_line (date_order)
    WHERE display_type IS NULL
""")
```

### Índices en MATERIALIZED VIEW

Las materialized views sí soportan índices propios:

```python
@api.model
def init(self):
    self.env.cr.execute("DROP MATERIALIZED VIEW IF EXISTS %s CASCADE" % self._table)
    self.env.cr.execute("CREATE MATERIALIZED VIEW %s AS (%s)" % (self._table, self._query()))
    # Agregar índices después de crear la view
    self.env.cr.execute("""
        CREATE INDEX %s_invoice_date_idx ON %s (invoice_date)
    """ % (self._table, self._table))
    self.env.cr.execute("""
        CREATE INDEX %s_partner_id_idx ON %s (partner_id)
    """ % (self._table, self._table))
```

---

## 10. Ejemplo completo

Reporte de ventas agrupadas por vendedor y mes, con margen bruto estimado.

### Estructura de archivos

```
mi_modulo/
├── __manifest__.py
├── __init__.py
├── report/
│   ├── __init__.py
│   └── seller_performance_report.py
├── security/
│   └── ir.model.access.csv
└── views/
    └── seller_performance_report_views.xml
```

### `report/seller_performance_report.py`

```python
from odoo import api, fields, models, tools


class SellerPerformanceReport(models.Model):
    _name = "seller.performance.report"
    _description = "Seller Performance Report"
    _auto = False
    _order = 'date desc'

    date = fields.Date(string="Month", readonly=True)
    user_id = fields.Many2one('res.users', string="Salesperson", readonly=True)
    partner_id = fields.Many2one('res.partner', string="Customer", readonly=True)
    company_id = fields.Many2one('res.company', string="Company", readonly=True)
    product_categ_id = fields.Many2one('product.category', string="Category", readonly=True)
    qty_ordered = fields.Float(string="Qty Ordered", readonly=True)
    price_subtotal = fields.Monetary(string="Revenue", readonly=True)
    cost_total = fields.Float(string="Cost", readonly=True)
    gross_margin = fields.Float(string="Gross Margin", readonly=True)
    nbr_orders = fields.Integer(string="# Orders", readonly=True)
    currency_id = fields.Many2one('res.currency', compute='_compute_currency_id')

    @api.depends_context('allowed_company_ids')
    def _compute_currency_id(self):
        self.currency_id = self.env.company.currency_id

    _depends = {
        'sale.order': ['state', 'user_id', 'partner_id', 'date_order', 'company_id'],
        'sale.order.line': ['product_uom_qty', 'price_subtotal', 'product_id', 'order_id'],
        'product.product': ['standard_price', 'product_tmpl_id'],
        'product.template': ['categ_id'],
    }

    @property
    def _table_query(self):
        return """
            SELECT
                MIN(l.id)                              AS id,
                DATE_TRUNC('month', s.date_order)::date AS date,
                s.user_id                              AS user_id,
                s.partner_id                           AS partner_id,
                s.company_id                           AS company_id,
                t.categ_id                             AS product_categ_id,
                SUM(l.product_uom_qty)                 AS qty_ordered,
                SUM(l.price_subtotal)                  AS price_subtotal,
                SUM(l.product_uom_qty * COALESCE(p.standard_price, 0)) AS cost_total,
                SUM(l.price_subtotal - l.product_uom_qty * COALESCE(p.standard_price, 0)) AS gross_margin,
                COUNT(DISTINCT s.id)                   AS nbr_orders
            FROM sale_order_line l
            JOIN sale_order s           ON s.id = l.order_id
            LEFT JOIN product_product p ON p.id = l.product_id
            LEFT JOIN product_template t ON t.id = p.product_tmpl_id
            WHERE s.state IN ('sale', 'done')
              AND l.display_type IS NULL
            GROUP BY
                DATE_TRUNC('month', s.date_order),
                s.user_id,
                s.partner_id,
                s.company_id,
                t.categ_id
        """
```

### `security/ir.model.access.csv`

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_seller_performance_report_user,seller.performance.report user,model_seller_performance_report,base.group_user,1,0,0,0
access_seller_performance_report_manager,seller.performance.report manager,model_seller_performance_report,sales_team.group_sale_manager,1,0,0,0
```

### `views/seller_performance_report_views.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<odoo>
    <record id="view_seller_performance_pivot" model="ir.ui.view">
        <field name="name">seller.performance.report.pivot</field>
        <field name="model">seller.performance.report</field>
        <field name="arch" type="xml">
            <pivot string="Seller Performance" display_quantity="true">
                <field name="date" interval="month" type="col"/>
                <field name="user_id" type="row"/>
                <field name="price_subtotal" type="measure"/>
                <field name="gross_margin" type="measure"/>
                <field name="nbr_orders" type="measure"/>
            </pivot>
        </field>
    </record>

    <record id="view_seller_performance_graph" model="ir.ui.view">
        <field name="name">seller.performance.report.graph</field>
        <field name="model">seller.performance.report</field>
        <field name="arch" type="xml">
            <graph string="Seller Performance" type="bar">
                <field name="user_id"/>
                <field name="price_subtotal" type="measure"/>
                <field name="gross_margin" type="measure"/>
            </graph>
        </field>
    </record>

    <record id="view_seller_performance_search" model="ir.ui.view">
        <field name="name">seller.performance.report.search</field>
        <field name="model">seller.performance.report</field>
        <field name="arch" type="xml">
            <search string="Seller Performance">
                <field name="user_id"/>
                <field name="partner_id"/>
                <filter string="This Year" name="this_year"
                        domain="[('date', '>=', (context_today().replace(month=1, day=1)).strftime('%Y-%m-%d'))]"/>
                <separator/>
                <filter string="Month" name="group_month"
                        context="{'group_by': 'date:month'}"/>
                <filter string="Salesperson" name="group_user"
                        context="{'group_by': 'user_id'}"/>
                <filter string="Customer" name="group_partner"
                        context="{'group_by': 'partner_id'}"/>
                <filter string="Category" name="group_categ"
                        context="{'group_by': 'product_categ_id'}"/>
            </search>
        </field>
    </record>

    <record id="action_seller_performance_report" model="ir.actions.act_window">
        <field name="name">Seller Performance</field>
        <field name="res_model">seller.performance.report</field>
        <field name="view_mode">pivot,graph,list</field>
    </record>

    <menuitem id="menu_seller_performance_report"
              name="Seller Performance"
              parent="sale.sale_menu_root"
              action="action_seller_performance_report"
              sequence="20"/>
</odoo>
```

---

## Ver también

- [[Odoo/Desarrollo - Reportes QWeb|Reportes QWeb]] — reportes PDF/HTML con Wkhtmltopdf
- [[Odoo/Odoo 18 - Performance y Anti-Patrones|Performance y Anti-Patrones]] — N+1, caché ORM, índices
- [[Odoo/Odoo 18 - Desarrollo|ORM y Desarrollo]] — modelos, campos, métodos ORM
- [[Repos Externos/OCA - Repositorios y Módulos|OCA]] — `bi_sql_editor` en `reporting-engine`
