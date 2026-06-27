# Percepciones y Retenciones

> Módulo: `l10n_ar_eynes` — `models/perception.py`, `models/retention.py`, `models/account_tax.py`
> Ver también: [[l10n_ar_eynes]], [[AFIP - WSAA y WSFE]]

---

## Conceptos fiscales argentinos

- **Percepción**: el vendedor retiene un adelanto de impuesto al cliente en la factura de venta. Se aplica sobre `account.move` tipo `out_invoice`/`out_refund`. El monto queda como deuda del fisco contra el cliente.
- **Retención**: el comprador retiene un adelanto de impuesto al proveedor al momento de pagar. Se aplica sobre `account.payment.order`. El monto queda como deuda del fisco contra el proveedor.

Tipos fiscales (campo `retention_type` en `account.tax`):

| Código | Tipo | Ejemplo |
|---|---|---|
| `vat` | IVA | Ret/Perc de IVA |
| `gross_income` | IIBB | Ret/Perc de Ingresos Brutos (ARBA, AGIP, etc.) |
| `profit` | Ganancias | Retención de Ganancias (SICORE) |
| `suss` | SUSS/Seguridad Social | Retención SUSS (SICORE) |
| `other` | Otro | Municipales, etc. |

---

## Arquitectura de modelos

```
account.tax.group  (group_type: perception | retention | vat | internals | others)
    └── account.tax  ← heredado por l10n_ar_eynes con ~20 campos extra
            ├── perception.tax.application  [1→N]  ← config de percepción
            │       ├── perception.concept
            │       ├── perception.activity
            │       └── perception.vat.tax
            └── retention.tax.application  [1→N]  ← config de retención
                    ├── retention.concept
                    ├── retention.activity
                    ├── retention.vat.tax
                    └── retention.scale → retention.scale.line  ← para aliq_type=scale

account.move (factura)
    └── perception.tax.line  [1→N]  ← líneas de percepción en la factura

account.payment.order (pago)
    └── account.payment.order.retention.line  ← líneas de retención en el pago
```

---

## account.tax — campos agregados por l10n_ar_eynes

```python
# Clasificación
retention_type      # Selection: vat | gross_income | profit | suss | other
group_type          # Related de tax_group_id.group_type → perception | retention | ...

# Jurisdicción y aplicabilidad
state_id            # Many2one res.country.state → provincia para la que aplica
applicable_state    # Selection: dest | source | always
                    # dest = se aplica si el partner de entrega está en state_id
                    # source = se aplica si la empresa está en state_id
                    # always = siempre aplica sin importar provincia

# Padrones y registros
from_register_ARBA  # Boolean: alícuota viene del padrón ARBA
from_register_AGIP  # Boolean: alícuota viene del padrón AGIP
always_apply_padron # Boolean: aplicar aunque haya exclusión, si viene del padrón
check_sit_iibb      # Boolean: si el partner es CM (Convenio Multilateral), siempre aplica
inform_arba         # Boolean: incluir en exportación ARBA
inform_arciba       # Boolean: incluir en exportación ARCIBA

# Código personalizado (percepciones complejas)
apply_custom_code   # Boolean: activar código Python personalizado
python_code         # Text: código Python evaluado con safe_eval

# Aplicaciones
perception_application_ids  # One2many → perception.tax.application
retention_application_ids   # One2many → retention.tax.application
```

---

## Modelos de Percepción

### perception.tax.line — línea en la factura

Se crea una por cada percepción aplicada en la factura. Relacionada con `account.move`.

```python
_name = "perception.tax.line"

invoice_id       # Many2one account.move (cascade)
perception_id    # Many2one account.tax (el impuesto configurado)
partner_id       # Many2one res.partner
base             # Float — base imponible
amount           # Float — monto de percepción
date             # Date
state_id         # Related de perception_id.state_id (provincia)
aml_id           # Many2one account.move.line (la línea contable generada)
manual           # Boolean — ingresada manualmente por el usuario
tax_app_id       # Many2one perception.tax.application
concept_id       # Many2one perception.concept
reg_code         # Integer — código de registro para exportadores
```

Validaciones: base y amount no pueden ser `0.0` (via `@api.constrains`).

Multi-moneda: campos `base_secondary_currency` y `amount_secondary_currency` computados según `currency_rate` de la factura.

### perception.tax.application — configuración de cómo calcular

Es la regla que conecta el impuesto con el concepto y define la lógica de cálculo.

```python
_name = "perception.tax.application"

perception_tax_id    # Many2one account.tax
concept_id           # Many2one perception.concept
activity_id          # Many2one perception.activity (opcional)
reg_code             # Integer — código de registro AFIP/provincial

calculation_base     # Selection: qué se usa como base
#   amount_taxed     → líneas con IVA (neto gravado)
#   amount_no_taxed  → líneas sin IVA (neto no gravado)
#   amount_total     → total de la factura con IVA
#   amount_untaxed   → subtotal sin IVA (price_subtotal)
#   proportional_vat → base proporcional al IVA (poco usado)

tax_allowance        # Float — mínimo no imponible (MNI)
exclude_tax_allowance# Boolean — si True, descuenta el MNI de la base
tax_minimum          # Float — mínimo de percepción (si el monto < esto → 0)
percent              # Float — alícuota porcentual
sit_iibb             # Many2one iibb.situation — situación de IIBB del partner
```

**Constraint SQL**: `unique(concept_id, activity_id, perception_tax_id)` — no puede haber dos reglas para el mismo trío.

### perception.concept — tipo de bien o servicio

Clasifica la cuenta contable del producto para determinar si aplica percepción.

```python
_name = "perception.concept"

type         # vat | gross_income | profit | other
code         # Char — código para exportadores
no_subject   # Boolean — si True, este concepto NO está sujeto a percepción
account_ids  # Many2many account.account — cuentas asociadas al concepto
```

La percepción se aplica línea por línea: si la cuenta de la línea de factura está en `concept.account_ids`, el concepto aplica. Si `no_subject=True`, se saltea esa línea.

### perception.activity — actividad económica

Similar a concept pero para actividades de IIBB. Permite diferenciar alícuotas por actividad dentro del mismo impuesto.

### perception.vat.tax — IVA proporcional

Para `calculation_base = proportional_vat`. Define qué proporción del IVA de cada alícuota contribuye a la base.

```python
tax_id          # Many2one account.tax (el IVA — ej: 21%)
application_id  # Many2one perception.tax.application
rate            # Float 0.0..1.0 — proporción aplicada
```

---

## Modelos de Retención

La estructura es paralela a percepciones con algunas diferencias clave.

### retention.tax.application — configuración de retención

```python
_name = "retention.tax.application"

retention_tax_id     # Many2one account.tax
concept_id           # Many2one retention.concept
activity_id          # Many2one retention.activity
calculation_base     # amount_untaxed | proportional_vat |
                     # payment_amount_untaxed | payment_amount

# DIFERENCIA CLAVE vs percepciones:
aliq_type            # Selection: percent | scale
#   percent → alícuota fija (igual que percepciones)
#   scale   → escala de tramos (ver más abajo)
scale_id             # Many2one retention.scale (solo si aliq_type=scale)
percent              # Float — solo si aliq_type=percent

sit_iibb             # Selection: 1=Local | 2=CM | 4=No Inscripto | 5=RSMP
                     # (en percepciones es Many2one, en retenciones es Selection)
```

### retention.scale / retention.scale.line — cálculo por tramos

Usado para Ganancias y retenciones escalonadas.

```python
# retention.scale
name      # Char

# retention.scale.line (ordenadas por limit ascendente)
limit     # Float — hasta qué monto acumula este tramo
percent   # Float — porcentaje de este tramo
```

**Algoritmo de escala** (`_compute_amount_via_scale`):

```python
# Ejemplo: escala con tramos 0-1000 @ 5%, 1000-5000 @ 10%, 5000+ @ 15%
# Base = 3000
# Tramo 1: limit=1000, range=1000, amount += 1000 * 0.05 = 50
# Tramo 2: limit=5000, b=3000-5000=-2000 < 0 → toma b=3000-1000=2000, amount += 2000 * 0.10 = 200
# Total = 250
```

El `limit=-1` indica el último tramo (sin tope). Si la base excede todos los límites, usa el último porcentaje.

---

## Flujo de cálculo — Percepciones

```
Factura de venta (out_invoice)
    │
    ├─ check_applicable(destination, source, sit_iibb, from_padron, excluded_percent)
    │       → Retorna False si: impuesto inactivo, excluded_percent=1.0
    │       → Retorna True si: applicable_state=always, siempre_apply_padron+from_padron,
    │                          partner es CM (check_sit_iibb), estado coincide
    │
    ├─ get_perception_data(partner, invoice_date)
    │       → Lee perception_ids del partner (líneas del padrón)
    │       → Retorna: {percent, excluded_percent, ex_date_from, ex_date_to,
    │                   sit_iibb, from_padron, coeficient, activity_id}
    │
    ├─ compute_base(lines, currency_rate)
    │       → Suma lines según calculation_base
    │       → Aplica sign (soporte NC)
    │       → Si base < tax_allowance → retorna 0.0
    │       → Si exclude_tax_allowance → descuenta MNI de la base
    │
    └─ apply_perception(perception_data)
            → base = compute_base(lines)
            → amount = base * percent / 100.0
            → Redondeo AGIP: round(amount + 10^(-len(str(amount))-1), 2)
              (evita sesgo en .5 hacia arriba)
            → Si amount < tax_minimum → retorna 0.0, 0.0
            → amount *= (1 - excluded_percent)
            → Retorna (base, amount)
```

### Redondeo especial AGIP

```python
# Problema: round(xx.xx5) en Python puede ir hacia arriba
# Solución usada para evitar discrepancias con presentación AGIP:
amount = round(amount + 10 ** (-len(str(amount)) - 1), 2)
```

---

## Flujo de cálculo — Retenciones

Las retenciones se calculan en `account.payment.order` (no en la factura).

```
Pago a proveedor (account.payment.order)
    │
    ├─ check_applicable(sit_iibb, from_padron, source_shipping_id, destination_shipping_id)
    │       → misma lógica que percepciones pero sobre el pago
    │
    ├─ _compute_base_retention(payment, move_line, factor_to_pay, factor_unrec, ...)
    │       → Parsea líneas del asiento (taxed_mls + untaxed_mls)
    │       → Verifica: voucher_type_id — FAC-A con leyenda excluye ret de IVA/Ganancias
    │       → Por cada línea de concepto:
    │           - Obtiene concept desde account_id.retention_concept_ids
    │           - Busca taxapp por (retention_id, concept_id, [sit_iibb])
    │           - Si calculation_base es payment_amount* → agrupa por (concept, False)
    │           - Si es de factura → agrupa por (concept, invoice)
    │
    └─ apply_retention(partner, percent, excluded_percent, vals, po_date)
            → Lógica especial para Ganancias (retention_type='profit'):
            │   - Busca pagos anteriores del mes al mismo proveedor/concepto
            │   - base = to_pay + period_payment_amount (acumulado mensual)
            │   - amount -= period_amount (deduce lo ya retenido)
            │
            ├─ Si aliq_type='percent':
            │       amount = round(base * percent / 100, 2)
            │
            └─ Si aliq_type='scale':
                    amount = _compute_amount_via_scale(base)
                    (cálculo por tramos)
            
            → Si amount < tax_minimum y period_amount == 0 → retorna 0, 0, 0
            → amount *= (1 - excluded_percent)
            → Retorna (base, amount, payment_order_base)
```

### Acumulación mensual de Ganancias

Para `retention_type='profit'` el sistema acumula los pagos del mes calendario al mismo proveedor/concepto. Esto implementa la regla AFIP de que la retención de Ganancias se calcula sobre el total pagado en el mes, deduciendo lo ya retenido:

```python
# get_period_base_amount → suma bases y montos de ret. de Ganancias
# ya practicadas en el mes para (partner, concept)
period_base, period_amount = self.get_period_base_amount(partner, concept, po_date)

# La nueva base incluye pagos previos del periodo
base = to_pay + period_payment_amount

# El nuevo monto deduce lo ya retenido
amount -= period_amount
```

---

## Casos especiales

### FAC-A con leyenda

Los comprobantes tipo "Factura A con leyenda" (`is_for_voucher_with_legend`) tienen tratamiento especial. Para retenciones de IVA o Ganancias:
- Si el comprobante ES "con leyenda" y la retención NO tiene `is_for_voucher_with_legend=True` → **no aplica**
- Si el comprobante NO es "con leyenda" y la retención SÍ tiene `is_for_voucher_with_legend=True` → **no aplica**

```python
# En account.tax._compute_base_retention:
if (move.voucher_type_id in [ref('factura_a_con_leyenda'), ...]
        and not retention.is_for_voucher_with_legend
        and retention.retention_type in ['vat', 'profit']):
    return {}
```

### Multi-moneda

`perception.tax.line` tiene campos computados para moneda secundaria:
```python
base_secondary_currency   # base en moneda secundaria
amount_secondary_currency # monto en moneda secundaria
```

Se calcula con `currency_rate` o `1/secondary_currency_rate` según la configuración de la factura.

### Python code personalizado

Para percepciones complejas que no encajan en la lógica estándar:

```python
# account.tax con apply_custom_code=True
# El python_code recibe este contexto:
eval_context = {
    'env': self.env,
    'partner': partner,          # res.partner
    'perception': self,          # account.tax
    'retention': self,           # alias
    'origin': origin,            # account.move
    'invoice_date': ...,
    'get_taxpayer_type': ...,    # función para consultar tipo de contribuyente
    'ValidationError': ...,
}
# El código debe setear: result = [{'taxapp_id': ..., ...}]
```

Validación de sintaxis automática via `@api.constrains('python_code')` con `safe_eval`.

---

## Padrón de IIBB — integración con percepciones

El padrón (gestionado por `l10n_ar_padron_ws_consumer`) agrega líneas en `partner.perception_ids` con:

```python
perception_id       # account.tax
period              # Date (mes del padrón)
percent             # Float — alícuota del padrón
excluded_percent    # Float — % de exclusión (0.0 = sin exclusión, 1.0 = excluido total)
from_padron         # Boolean
sit_iibb            # Many2one iibb.situation
coeficient          # Float — coeficiente CM
ex_date_from/to     # Date — período de exclusión
```

`get_perception_data()` en `perception.tax.application` busca la línea del padrón del partner que corresponda al período de la factura (o la más reciente anterior).

---

## group_type — diferenciando percepciones de retenciones

`account.tax.group` tiene el campo `group_type`:

```python
group_type = fields.Selection([
    ('vat', 'Vat'),
    ('perception', 'Perception'),
    ('retention', 'Retention'),
    ('internals', 'Internals'),
    ('others', 'Others'),
])
```

Cada `account.tax` hereda este valor via `group_type = fields.Selection(related='tax_group_id.group_type')`.

Uso clave: el dominio de `perception_id` en `perception.tax.line` filtra por `tax_group_id.group_type = 'perception'`:

```python
domain = [
    ('tax_group_id.group_type', '=', 'perception'),
    ('company_id', '=', env.company.id),
    ('type_tax_use', '=', 'sale'),  # para facturas de venta
]
```

---

## Exportadores regulatorios

Cada organismo fiscal tiene su propio wizard + formato de archivo.

### ARBA (Buenos Aires — IIBB)

| Archivo | Descripción |
|---|---|
| `wizard/arba_perception_exporter.py` | Percepciones IIBB Buenos Aires |
| `wizard/arba_retention_exporter.py` | Retenciones IIBB Buenos Aires |
| `utils/arba_fixed_width_dicts.py` | Definición de campos fixed-width |

Formato ARBA — campos principales por línea de retención:
```
cuit            (13 chars, right, 0-pad)
fecha_retencion (10 chars, left)
numero_sucursal (4 chars, right, 0-pad)
numero_emision  (8 chars, right, 0-pad)
importe_retencion (11 chars, right, 0-pad)
tipo_operacion  (1 char)
```

Para percepciones ARBA:
```
cuit                (13 chars)
fecha_percepcion    (10 chars)
importe_percepcion  (11 chars)
letra_comprobante   (1 char)
...
```

Activa con `inform_arba=True` en el impuesto. Filtra `from_register_ARBA=True`.

### ARCIBA (AGIP — Ciudad de Buenos Aires)

| Archivo | Descripción |
|---|---|
| `wizard/create_arciba_file.py` | Percepciones y retenciones AGIP |
| `utils/arciba_fixed_width_dicts.py` | Campos fixed-width |

Activa con `inform_arciba=True` en el impuesto.

### SICORE (AFIP — Ganancias y SUSS)

| Archivo | Descripción |
|---|---|
| `wizard/create_sicore_file.py` | Retenciones de Ganancias y SUSS |
| `utils/sicore_fixed_width_dicts.py` + `sicore_fixed_width.py` | Formato |

Campos SICORE por línea:
```
codigo_comprobante  (2 chars)
fecha_emision       (10 chars)
numero_comprobante  (16 chars)
monto_comprobante   (16 chars)
codigo_impuesto     (4 chars)  ← código AFIP del impuesto
codigo_regimen      (3 chars)  ← reg_code del taxapp
codigo_operacion    (1 char)
base_calculo        (14 chars)
fecha_emision_retenc(10 chars)
codigo_condicion    (2 chars)
...
```

`retention_type` de los impuestos incluidos: `profit` y `suss`.

### SIFERE (AFIP — IIBB Convenio Multilateral)

| Archivo | Descripción |
|---|---|
| `wizard/create_sifere_file.py` | Retenciones IIBB CM |
| `utils/sifere_fixed_width_dicts.py` | Campos fixed-width |

Para partners con `sit_iibb = '2'` (Convenio Multilateral) y `retention_type = 'gross_income'`.

### IVA Percepciones/Retenciones

| Archivo | Descripción |
|---|---|
| `wizard/create_iva_per_ret_files.py` | Percepciones y retenciones de IVA |

---

## Configuración completa — checklist

Para agregar un nuevo impuesto de percepción o retención:

1. **`account.tax.group`**: crear o asignar grupo con `group_type = 'perception'` o `'retention'`

2. **`account.tax`**: crear el impuesto
   - `type_tax_use`: `sale` (perc.) o `purchase` (ret.)
   - `retention_type`: `gross_income | profit | suss | vat | other`
   - `state_id` + `applicable_state`: si aplica por provincia
   - `inform_arba` / `inform_arciba`: según organismo
   - Configurar las repartition lines con la cuenta contable de destino

3. **`perception.concept` / `retention.concept`**: crear conceptos con las cuentas asociadas (`account_ids`)

4. **`perception.tax.application` / `retention.tax.application`**: crear regla de aplicación
   - `calculation_base`: elegir base de cálculo
   - `tax_allowance`: mínimo no imponible
   - `tax_minimum`: mínimo de percepción/retención
   - `percent` (o `scale_id` para retenciones con tramos)

5. **`res.partner`**: el partner debe tener configurada la provincia (`state_id`) si la percepción/retención es provincial

---

## Errores frecuentes

| Error | Causa | Solución |
|---|---|---|
| `Perception Base can't be zero` | `perception.tax.line.base == 0` | Revisar que `compute_base()` devuelva algo |
| `Perception Amount can't be zero` | `perception.tax.line.amount == 0` | El monto calculado fue 0 — revisar alícuota |
| `Account X must have an associated concept` | La cuenta de la línea no tiene concepto configurado | Agregar `account_id` al concepto correspondiente |
| `There is no configured a Retention Application` | No hay `retention.tax.application` para esa combinación concept+activity | Crear la tax application |
| `There is no State configured for the Supplier` | Partner sin `state_id` y la percepción filtra por `dest` | Configurar provincia en el partner |
| `There should only be one repartition line` | El impuesto tiene más de una repartition line tipo `tax` | Revisar configuración del impuesto en AFIP > Impuestos |

---

## Ver también

- [[l10n_ar_eynes]] — estructura general del módulo
- [[AFIP - WSAA y WSFE]] — facturación electrónica
- [[Desarrollo - ORM y Modelos]] — patrones de modelos Odoo
- [[Proyectos/ypf17]] · [[Proyectos/aceros21]] · [[Proyectos/eynes15]] — entornos con percepciones activas
