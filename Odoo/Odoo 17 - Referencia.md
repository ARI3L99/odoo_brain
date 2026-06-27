# Odoo 17 — Referencia

> Versión principal en producción. Cinco entornos: [[aceros21]], [[diesel]], [[francoparma]], [[macro17]], [[ypf17]].

## Datos técnicos

| | |
|---|---|
| Release | Noviembre 2023 |
| EOL | Noviembre 2025 |
| Python | 3.10+ |
| Postgres recomendado | 14 / 15 / 16 |
| Postgres en producción (Eynes) | **15** |

## Cambios principales respecto a v15

### ORM

- `BaseModel._check_company()` mejorado
- `Fields.Monetary` sin `currency_field` obligatorio si hay uno solo
- `search_count(domain, limit=)` acepta `limit` para optimización
- `_sql_constraints` con `raise_exception=False` disponible

### Frontend: Owl 2

El cambio más grande de v17 es la migración completa a **Owl 2**.

```js
// v17 Owl 2 — Component
import { Component, useState } from "@odoo/owl";

export class MyWidget extends Component {
    static template = "my_module.MyWidget";
    
    setup() {
        this.state = useState({ value: 0 });
    }
}
```

- **No más** `AbstractField` de v15
- Widgets heredan de `Component` directamente
- `useRef`, `useState`, `useService` hooks estilo React
- `onWillStart`, `onMounted`, `onWillUnmount` lifecycle hooks

### Vistas

- `<notebook>` con `invisible` condicional mejorado
- `attrs` deprecado → usar `invisible`, `readonly`, `required` directo
- `groups` en campos vistas funciona distinto

```xml
<!-- v17: attrs deprecado -->
<!-- Antes: -->
<field name="x" attrs="{'invisible': [('state', '=', 'draft')]}"/>
<!-- Ahora: -->
<field name="x" invisible="state == 'draft'"/>
```

### Contabilidad

Igual que v15/v16: todo `account.move`. Sin cambios de modelo.

### Acciones

- `ir.actions.act_window` con `binding_view_types` para mostrar en vistas específicas
- `res_model` puede ser falsy para acciones server sin modelo

## Localización Argentina en v17

[[l10n_ar_eynes]] completamente maduro. Incluye:
- WSFE (facturación electrónica AFIP)
- Percepciones y retenciones
- Padrón AFIP
- POS con WSFE
- Remito R

## Patrones frecuentes en código Eynes v17

### Módulo que extiende un modelo

```python
from odoo import fields, models

class AccountMove(models.Model):
    _inherit = 'account.move'
    
    custom_field = fields.Char(string='Campo Custom')
    
    def action_post(self):
        # ponytail: llamar super siempre primero en overrides de workflow
        res = super().action_post()
        self._do_custom_stuff()
        return res
```

### Vista heredada

```xml
<record id="view_move_form_custom" model="ir.ui.view">
    <field name="name">account.move.form.custom</field>
    <field name="model">account.move</field>
    <field name="inherit_id" ref="account.view_move_form"/>
    <field name="arch" type="xml">
        <field name="partner_id" position="after">
            <field name="custom_field"/>
        </field>
    </field>
</record>
```

## Upgrade desde v15

1. Migrar widgets JS de AbstractField a Owl 2 Component
2. Reemplazar `attrs=` por expresiones inline
3. Revisar `search_panel` (cambios en v16)
4. Actualizar OCA repos a rama `17.0`

## Entornos Eynes en esta versión

| Entorno | Enterprise | Especialidad |
|---|---|---|
| [[aceros21]] | ✅ | Comercio exterior |
| [[diesel]] | ❌ | WMS, SIRCAR, API REST |
| [[francoparma]] | ✅ | Hotelería, POS |
| [[macro17]] | ❌ | Distribución, crédito |
| [[ypf17]] | ❌ | RRHH básico |

## Ver también

- [[Odoo 19 - Referencia]] — próxima versión adoptada
- [[Odoo 18 - Desarrollo]] — desarrollo general (ya existente en vault)
- [[Índice de Proyectos]]
