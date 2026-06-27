# Wizards (TransientModel) — Odoo 17/18/19

> Formularios emergentes con lógica de negocio. Se borran automáticamente de la BD.
> Fuente: skills de [[ypf17]].

## Modelo Python

```python
from odoo import models, fields, api
from odoo.exceptions import UserError


class MiWizard(models.TransientModel):
    _name = 'mi.modulo.wizard'
    _description = 'Wizard para Mi Acción'

    record_id = fields.Many2one('mi.modulo.modelo', string='Documento', required=True)
    date = fields.Date(string='Fecha', required=True, default=fields.Date.today)
    reason = fields.Text(string='Motivo', required=True)
    amount = fields.Float(string='Monto', digits=(16, 2))

    # Campo readonly que muestra info del registro origen
    current_state = fields.Char(string='Estado actual', related='record_id.state', readonly=True)

    @api.model
    def default_get(self, fields_list):
        """Prefill desde el registro activo."""
        res = super().default_get(fields_list)
        active_id = self.env.context.get('active_id')
        if active_id:
            record = self.env['mi.modulo.modelo'].browse(active_id)
            res.update({
                'record_id': record.id,
                'amount': record.amount_total,
            })
        return res

    def action_apply(self):
        self.ensure_one()
        self.record_id.write({'state': 'confirmed', 'notes': self.reason})
        self.record_id.message_post(body=f'Wizard aplicado. Motivo: {self.reason}')
        return {'type': 'ir.actions.act_window_close'}

    def action_apply_and_print(self):
        self.action_apply()
        return self.env.ref('mi_modulo.action_report_mi_reporte').report_action(self.record_id)
```

## Wizard masivo (desde selección múltiple)

```python
class MiWizardMasivo(models.TransientModel):
    _name = 'mi.modulo.wizard.masivo'
    _description = 'Acción masiva'

    record_ids = fields.Many2many('mi.modulo.modelo', string='Registros')
    nueva_fecha = fields.Date(string='Nueva fecha', required=True)

    @api.model
    def default_get(self, fields_list):
        res = super().default_get(fields_list)
        active_ids = self.env.context.get('active_ids', [])
        res['record_ids'] = [(6, 0, active_ids)]
        return res

    def action_apply_masivo(self):
        self.ensure_one()
        if not self.record_ids:
            raise UserError('No hay registros seleccionados.')
        self.record_ids.write({'date': self.nueva_fecha})
        return {'type': 'ir.actions.act_window_close'}
```

## Vista XML del Wizard

```xml
<record id="mi_wizard_view_form" model="ir.ui.view">
    <field name="name">mi.modulo.wizard.view.form</field>
    <field name="model">mi.modulo.wizard</field>
    <field name="arch" type="xml">
        <form string="Aplicar Acción">
            <group>
                <group string="Documento">
                    <field name="record_id" readonly="1"/>
                    <field name="current_state" readonly="1"/>
                </group>
                <group string="Parámetros">
                    <field name="date"/>
                    <field name="amount" widget="monetary"/>
                </group>
            </group>
            <group>
                <field name="reason" placeholder="Ingrese el motivo..."/>
            </group>
            <footer>
                <button name="action_apply" string="Aplicar" type="object" class="btn-primary"/>
                <button name="action_apply_and_print" string="Aplicar e Imprimir" type="object"/>
                <button string="Cancelar" class="btn-secondary" special="cancel"/>
            </footer>
        </form>
    </field>
</record>

<!-- Acción popup -->
<record id="mi_wizard_action" model="ir.actions.act_window">
    <field name="name">Aplicar Acción</field>
    <field name="res_model">mi.modulo.wizard</field>
    <field name="view_mode">form</field>
    <field name="view_id" ref="mi_wizard_view_form"/>
    <field name="target">new</field>  <!-- popup modal -->
</record>
```

## Llamar al wizard

Desde botón en vista XML:
```xml
<button name="%(mi_modulo.mi_wizard_action)d"
        string="Abrir Wizard" type="action"
        invisible="state != 'draft'" class="btn-primary"/>
```

Desde Python (retorna la acción):
```python
def action_abrir_wizard(self):
    self.ensure_one()
    return {
        'name': 'Aplicar Acción',
        'type': 'ir.actions.act_window',
        'res_model': 'mi.modulo.wizard',
        'view_mode': 'form',
        'target': 'new',
        'context': {'active_id': self.id, 'active_model': self._name},
    }
```

## Wizard masivo desde listado

```xml
<record id="mi_wizard_masivo_action" model="ir.actions.act_window">
    <field name="name">Cambiar Fecha</field>
    <field name="res_model">mi.modulo.wizard.masivo</field>
    <field name="view_mode">form</field>
    <field name="target">new</field>
    <field name="binding_model_id" ref="model_mi_modulo_modelo"/>
    <field name="binding_view_types">list</field>
</record>
```

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Vistas XML]]
- [[Desarrollo - Seguridad]] — recordar agregar wizard al ir.model.access.csv
