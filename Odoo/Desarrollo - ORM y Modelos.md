# ORM y Modelos — Odoo 17/18/19

> Referencia técnica. Válida para Odoo 17, 18 y 19. Fuente: skills de [[ypf17]].

## Importaciones estándar

```python
from odoo import models, fields, api
from odoo.exceptions import ValidationError, UserError
```

## Estructura base de un Model

```python
class MiModelo(models.Model):
    _name = 'mi.modulo.modelo'          # snake_case con puntos
    _description = 'Descripción clara'  # obligatorio en v17+
    _inherit = []
    _order = 'name asc'
    _rec_name = 'name'

    name = fields.Char(string='Nombre', required=True, size=128, tracking=True)
    active = fields.Boolean(default=True)
    state = fields.Selection(
        selection=[('draft', 'Borrador'), ('confirmed', 'Confirmado'),
                   ('done', 'Realizado'), ('cancel', 'Cancelado')],
        default='draft', string='Estado', tracking=True,
    )
    date = fields.Date(string='Fecha', default=fields.Date.today)
    amount_total = fields.Float(string='Total', digits=(16, 2))
    notes = fields.Html(string='Notas')
    document = fields.Binary(string='Documento', attachment=True)

    # Relaciones
    partner_id = fields.Many2one('res.partner', string='Cliente',
                                  required=True, ondelete='restrict')
    line_ids = fields.One2many('mi.modulo.modelo.line', 'parent_id', string='Líneas')
    tag_ids = fields.Many2many('res.partner.category',
                                relation='mi_modelo_tag_rel',
                                column1='modelo_id', column2='tag_id')

    # Computados
    amount_untaxed = fields.Float(compute='_compute_amounts', store=True, digits=(16, 2))
    company_id = fields.Many2one('res.company', default=lambda self: self.env.company)
    currency_id = fields.Many2one(related='company_id.currency_id', store=True)

    @api.depends('line_ids.price_subtotal')
    def _compute_amounts(self):
        for record in self:
            record.amount_untaxed = sum(record.line_ids.mapped('price_subtotal'))

    @api.constrains('quantity')
    def _check_quantity(self):
        for record in self:
            if record.quantity < 0:
                raise ValidationError('La cantidad no puede ser negativa.')

    _sql_constraints = [
        ('name_uniq', 'UNIQUE(name, company_id)', 'El nombre debe ser único por empresa.'),
    ]

    @api.model_create_multi
    def create(self, vals_list):
        for vals in vals_list:
            if not vals.get('name'):
                vals['name'] = self.env['ir.sequence'].next_by_code('mi.modulo.modelo')
        return super().create(vals_list)

    def unlink(self):
        for record in self:
            if record.state == 'done':
                raise UserError('No se puede eliminar un registro en estado "Realizado".')
        return super().unlink()

    def action_confirm(self):
        self.write({'state': 'confirmed'})
```

## Líneas de detalle (maestro-detalle)

```python
class MiModeloLine(models.Model):
    _name = 'mi.modulo.modelo.line'
    _description = 'Línea de Mi Modelo'
    _order = 'sequence, id'

    parent_id = fields.Many2one('mi.modulo.modelo', required=True, ondelete='cascade')
    sequence = fields.Integer(default=10)
    product_id = fields.Many2one('product.product', required=True)
    quantity = fields.Float(digits=(16, 4), default=1.0)
    price_unit = fields.Float(digits=(16, 2))
    price_subtotal = fields.Float(compute='_compute_price_subtotal', store=True)

    @api.depends('quantity', 'price_unit')
    def _compute_price_subtotal(self):
        for line in self:
            line.price_subtotal = line.quantity * line.price_unit

    @api.onchange('product_id')
    def _onchange_product_id(self):
        if self.product_id:
            self.name = self.product_id.name
            self.price_unit = self.product_id.lst_price
```

## Herencia de modelos

```python
# Extension: agregar campos sin nueva tabla
class ResPartner(models.Model):
    _inherit = 'res.partner'
    campo_extra = fields.Char(string='Campo extra')

# Delegación: nueva tabla que hereda de otra
class MiModeloExtendido(models.Model):
    _name = 'mi.modulo.extendido'
    _inherits = {'res.partner': 'partner_id'}
    partner_id = fields.Many2one('res.partner', required=True, ondelete='cascade')
```

## Decoradores de API

```python
@api.model              # método de clase (no recordset)
@api.model_create_multi # override de create() en v17+
@api.depends('campo1', 'relacion.campo2')
@api.constrains('campo1')
@api.onchange('campo1') # solo en UI, no en escrituras directas
```

## Dominio y búsquedas

```python
records = self.env['mi.modulo.modelo'].search([
    ('state', '=', 'confirmed'),
    ('partner_id.country_id.code', '=', 'AR'),
    ('amount_total', '>', 1000),
])

# OR explícito
domain = ['|', ('name', 'ilike', 'texto'), ('partner_id.name', 'ilike', 'texto')]

# Métodos en recordsets
records.filtered(lambda r: r.amount_total > 0)
records.mapped('partner_id.name')
records.sorted(key=lambda r: r.date, reverse=True)
```

## Chatter

```python
# El modelo debe heredar:
class MiModelo(models.Model):
    _inherit = ['mail.thread', 'mail.activity.mixin']

# Postear mensaje
self.message_post(body='Mensaje', message_type='comment')
```

## Reglas generales v17+

- `@api.multi` y `@api.one` **eliminados** desde v13
- `_description` obligatorio
- `active_test` activo por defecto — campos `active` filtran solos
- `@api.depends` debe listar TODOS los campos que afectan el cómputo
- `@api.onchange` deprecado en favor de `@api.depends` cuando sea posible

## Ver también

- [[Desarrollo - Vistas XML]]
- [[Desarrollo - Wizards]]
- [[Desarrollo - Reportes QWeb]]
- [[Desarrollo - Seguridad]]
- [[Desarrollo - Manifest]]
- [[OWL - Frontend Odoo]]
- [[Odoo 17 - Referencia]]
