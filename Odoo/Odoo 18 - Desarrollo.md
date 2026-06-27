# Odoo 18 — Guía de Desarrollo

> Fuente: skill `odoo-code-review` + `odoo-code-tracer`

Ver también: [[Odoo 18 - Performance y Anti-Patrones]]

---

## ORM y Métodos de Modelo

```python
# ✅ search_read cuando necesitás dict
self.env['sale.order'].search_read([('state', '=', 'sale')], ['name', 'partner_id'])

# ✅ read_group para agregados
self.env['account.move'].read_group([...], ['amount_total:sum'], ['partner_id'])

# ✅ IN domain en vez de loop
self.env['account.move.line'].search([('move_id', 'in', moves.ids)])

# ✅ create en batch
self.env['res.partner'].create([{'name': 'A'}, {'name': 'B'}])

# ✅ write en recordset completo
records.write({'state': 'done'})

# ✅ filtered antes de operar
records.filtered(lambda r: r.state == 'draft').write({'state': 'confirmed'})
```

---

## Definición de Fields

```python
# ✅ Many2one siempre con ondelete
partner_id = fields.Many2one('res.partner', ondelete='restrict')

# ✅ Monetary con currency_field
amount = fields.Monetary(currency_field='currency_id')

# ✅ Computed con store=True si necesita búsqueda/agrupación
total = fields.Float(compute='_compute_total', store=True)

# ✅ @api.depends con paths completos
@api.depends('line_ids.price_unit', 'line_ids.quantity')
def _compute_total(self):
    ...
```

### Tipos de campos — errores frecuentes

| Mal | Bien | Por qué |
|-----|------|---------|
| `Float` para dinero | `Monetary` | Precisión de moneda |
| `@api.constrains('a.b')` | `@api.constrains('a')` | Paths punteados no soportados en constrains |
| `<tree>` en Odoo 18 | `<list>` | Cambio de API |

---

## Decoradores API

```python
# ✅ ondelete en vez de override unlink() — Odoo 18
@api.ondelete(at_uninstall=False)
def _check_no_invoices(self):
    if self.invoice_ids:
        raise UserError("No se puede eliminar con facturas")

# ✅ model_create_multi para batch create — Odoo 18
@api.model_create_multi
def create(self, vals_list):
    return super().create(vals_list)

# ✅ constrains solo con nombres simples
@api.constrains('vat')
def _check_vat(self):
    for rec in self:
        if not rec.vat:
            raise ValidationError("VAT requerido")

# ✅ depends con paths punteados
@api.depends('partner_id.email', 'partner_id.country_id.code')
def _compute_partner_info(self):
    ...
```

---

## Excepciones correctas

```python
from odoo.exceptions import UserError, ValidationError, AccessError

# Lógica de negocio → UserError
raise UserError(_("No se puede confirmar sin líneas"))

# Constrains → ValidationError
raise ValidationError(_("El VAT no es válido"))

# Permisos → AccessError
raise AccessError(_("Sin acceso a este registro"))

# ❌ Nunca
raise Exception("algo salió mal")
```

---

## Vistas XML — Odoo 18

```xml
<!-- ✅ <list> reemplaza <tree> en Odoo 18 -->
<list string="Pedidos">
    <field name="name"/>
    <field name="partner_id"/>
    <field name="amount_total" decoration-danger="amount_total &gt; 10000"/>
</list>

<!-- ✅ Herencia con xpath -->
<record id="view_order_form_inherit" model="ir.ui.view">
    <field name="inherit_id" ref="sale.view_order_form"/>
    <field name="arch" type="xml">
        <xpath expr="//field[@name='partner_id']" position="after">
            <field name="custom_field"/>
        </xpath>
    </field>
</record>
```

---

## Seguridad

```csv
# ir.model.access.csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_my_model,my.model,model_my_model,base.group_user,1,1,1,0
```

- `sudo()` solo cuando estrictamente necesario y con comentario del por qué
- Record rules en `security/` con `domain_force` correcto
- `auth='none'` solo para webhooks externos reales

---

## Mixins

```python
class MyModel(models.Model):
    _name = 'my.model'
    _inherit = ['mail.thread', 'mail.activity.mixin']
    _description = 'Mi Modelo'

    # ✅ tracking=True en campos relevantes
    state = fields.Selection([...], tracking=True)
    partner_id = fields.Many2one('res.partner', tracking=True)

    # ✅ message_post, nunca manipulación directa del chatter
    def action_confirm(self):
        self.write({'state': 'confirmed'})
        self.message_post(body=_("Confirmado"), subtype_xmlid='mail.mt_note')
```

---

## Testing

```python
from odoo.tests.common import TransactionCase
from odoo.tests import tagged

@tagged('standard', 'my_module')
class TestMyModule(TransactionCase):

    def setUp(self):
        super().setUp()
        self.partner = self.env['res.partner'].create({'name': 'Test'})

    def test_basic_flow(self):
        order = self.env['sale.order'].create({
            'partner_id': self.partner.id,
        })
        order.action_confirm()
        self.assertEqual(order.state, 'sale')
```

```bash
# Correr tests
docker-compose -f devel.yaml run --rm odoo odoo --test-enable --stop-after-init -d devel -i my_module
```

---

## Migrations

```
migrations/
└── 17.0.1.1.0/
    ├── pre-migrate.py   # limpieza antes de actualizar
    └── post-migrate.py  # migración de datos después
```

```python
# ✅ Scripts idempotentes
def migrate(cr, version):
    if not column_exists(cr, 'my_table', 'new_column'):
        cr.execute("ALTER TABLE my_table ADD COLUMN new_column varchar")
```
