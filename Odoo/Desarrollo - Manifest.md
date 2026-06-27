# `__manifest__.py` y `__init__.py` — Odoo 17/18/19

> Fuente: skills de [[ypf17]].

## `__manifest__.py` completo

```python
{
    'name': 'Mi Módulo',
    'version': '17.0.1.0.0',     # <odoo_version>.<mayor>.<menor>.<parche>.<fix>
    'summary': 'Resumen corto',
    'author': 'Eynes',
    'license': 'LGPL-3',         # LGPL-3 | OPL-1 | AGPL-3
    'category': 'Accounting/Accounting',

    'depends': [
        'base',     # mínimo siempre
        'mail',     # para chatter
        'account',  # facturación
        'sale',     # ventas
        'stock',    # inventario
        # solo lo estrictamente necesario
    ],

    'data': [
        # Orden importa: se cargan en secuencia
        'security/security_groups.xml',    # 1. Grupos
        'security/ir.model.access.csv',    # 2. Permisos
        'data/secuencias.xml',             # 3. Datos iniciales
        'views/mi_modelo_views.xml',       # 4. Vistas
        'views/menu_items.xml',            # 5. Menús al final de vistas
        'report/mi_reporte.xml',           # 6. Acciones de reporte
        'report/mi_reporte_template.xml',  # 7. Templates QWeb
    ],

    'demo': ['demo/demo_data.xml'],

    'assets': {
        'web.assets_backend': [
            'mi_modulo/static/src/components/mi_componente/mi_componente.js',
            'mi_modulo/static/src/components/mi_componente/mi_componente.xml',
            'mi_modulo/static/src/components/mi_componente/mi_componente.scss',
        ],
        'web.report_assets_common': [
            'mi_modulo/static/src/scss/mi_reporte.scss',
        ],
    },

    'application': True,     # True si tiene menú propio
    'auto_install': False,
    'installable': True,
}
```

### Convención de versiones

```
17.0 . 1 . 0 . 0
  │     │   │   └── fix de bug
  │     │   └────── parche menor
  │     └────────── versión mayor del módulo
  └──────────────── versión de Odoo
```

## `__init__.py` raíz

```python
from . import models
from . import wizard
from . import report    # solo si hay clases Python en report/
# NO importar views, security, data — son XML/CSV, no Python
```

## `models/__init__.py`

```python
from . import mi_modelo
from . import mi_modelo_line
from . import res_partner    # extensiones de modelos nativos
```

## Secuencias (`data/secuencias.xml`)

```xml
<odoo>
    <data noupdate="1">  <!-- noupdate="1": no se sobreescribe al actualizar -->
        <record id="sequence_mi_modulo" model="ir.sequence">
            <field name="name">Mi Módulo - Secuencia</field>
            <field name="code">mi.modulo.modelo</field>
            <field name="prefix">MM/%(year)s/</field>
            <field name="padding">5</field>   <!-- MM/2024/00001 -->
            <field name="company_id" eval="False"/>  <!-- False = todas las empresas -->
        </record>
    </data>
</odoo>
```

```python
@api.model_create_multi
def create(self, vals_list):
    for vals in vals_list:
        if vals.get('name', 'Nuevo') == 'Nuevo':
            vals['name'] = self.env['ir.sequence'].next_by_code('mi.modulo.modelo')
    return super().create(vals_list)
```

## Checklist módulo nuevo

- [ ] `__manifest__.py` con `depends` correctos y `data` en orden
- [ ] `__init__.py` raíz importa `models`, `wizard`, `report`
- [ ] Cada subcarpeta tiene su propio `__init__.py`
- [ ] `security_groups.xml` antes de `ir.model.access.csv`
- [ ] Cada modelo (incluido wizard) en `ir.model.access.csv`
- [ ] Reporte: acción antes que template en `data`
- [ ] `'installable': True`

## Estructura completa de módulo

```
mi_modulo/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── mi_modelo.py
├── wizard/
│   ├── __init__.py
│   └── mi_wizard.py
├── views/
│   ├── mi_modelo_views.xml
│   └── mi_wizard_views.xml
├── report/
│   ├── mi_reporte.xml
│   └── mi_reporte_template.xml
├── security/
│   ├── security_groups.xml
│   └── ir.model.access.csv
├── data/
│   └── secuencias.xml
└── static/
    └── src/
        └── components/
```

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Seguridad]]
- [[Desarrollo - Reportes QWeb]]
- [[OWL - Frontend Odoo]] — para la sección `assets`
