# Seguridad — Odoo 17/18/19

> Permisos, grupos, record rules. Fuente: skills de [[ypf17]].

## `ir.model.access.csv` — Permisos CRUD

**Obligatorio** para que los usuarios accedan a los modelos del módulo.

```csv
id,name,model_id:id,group_id:id,perm_read,perm_write,perm_create,perm_unlink
access_mi_modelo_user,mi.modulo.modelo user,model_mi_modulo_modelo,mi_modulo.group_mi_modulo_user,1,1,1,0
access_mi_modelo_manager,mi.modulo.modelo manager,model_mi_modulo_modelo,mi_modulo.group_mi_modulo_manager,1,1,1,1
access_mi_modelo_line_user,mi.modulo.modelo.line user,model_mi_modulo_modelo_line,mi_modulo.group_mi_modulo_user,1,1,1,0
access_mi_wizard,mi.modulo.wizard,model_mi_modulo_wizard,base.group_user,1,1,1,1
```

### Columnas clave

| Columna | Descripción |
|---|---|
| `model_id:id` | `model_` + `_name` con puntos→guiones bajos |
| `group_id:id` | Vacío = todos los usuarios internos |
| `perm_unlink` | Eliminar — dar solo a managers |

> Conversión: `mi.modulo.modelo` → `model_mi_modulo_modelo`

## Grupos de seguridad (`security/security_groups.xml`)

```xml
<!-- Categoría (agrupa en UI de Configuración) -->
<record id="module_mi_modulo_category" model="ir.module.category">
    <field name="name">Mi Módulo</field>
    <field name="sequence">200</field>
</record>

<!-- Grupo usuario básico -->
<record id="group_mi_modulo_user" model="res.groups">
    <field name="name">Usuario</field>
    <field name="category_id" ref="module_mi_modulo_category"/>
    <field name="implied_ids" eval="[(4, ref('base.group_user'))]"/>
</record>

<!-- Grupo gerente (hereda al usuario) -->
<record id="group_mi_modulo_manager" model="res.groups">
    <field name="name">Gerente</field>
    <field name="category_id" ref="module_mi_modulo_category"/>
    <field name="implied_ids" eval="[(4, ref('group_mi_modulo_user'))]"/>
    <field name="users" eval="[(4, ref('base.user_root')), (4, ref('base.user_admin'))]"/>
</record>
```

## Record Rules

```xml
<!-- Cada usuario solo ve sus propios registros -->
<record id="rule_mi_modelo_own" model="ir.rule">
    <field name="name">Mi Modelo: solo propios</field>
    <field name="model_id" ref="model_mi_modulo_modelo"/>
    <field name="domain_force">[('user_id', '=', user.id)]</field>
    <field name="groups" eval="[(4, ref('mi_modulo.group_mi_modulo_user'))]"/>
</record>

<!-- Gerentes ven todo -->
<record id="rule_mi_modelo_all" model="ir.rule">
    <field name="name">Mi Modelo: todos</field>
    <field name="model_id" ref="model_mi_modulo_modelo"/>
    <field name="domain_force">[(1, '=', 1)]</field>
    <field name="groups" eval="[(4, ref('mi_modulo.group_mi_modulo_manager'))]"/>
</record>

<!-- Multi-empresa (patrón estándar) -->
<record id="rule_mi_modelo_company" model="ir.rule">
    <field name="name">Mi Modelo: multi-empresa</field>
    <field name="model_id" ref="model_mi_modulo_modelo"/>
    <field name="domain_force">
        ['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]
    </field>
    <field name="groups" eval="[(4, ref('base.group_user'))]"/>
</record>
```

## Grupos en vistas XML

```xml
<!-- Solo visible para gerentes -->
<button name="action_peligrosa" string="Acción peligrosa" type="object"
        groups="mi_modulo.group_mi_modulo_manager"/>

<field name="campo_sensible" groups="mi_modulo.group_mi_modulo_manager"/>

<!-- Negar: ocultar para un grupo -->
<field name="campo" groups="!mi_modulo.group_mi_modulo_user"/>

<!-- Menú solo para gerentes -->
<menuitem id="mi_modulo_menu_admin" name="Configuración"
          parent="mi_modulo_menu_root" action="mi_config_action"
          groups="mi_modulo.group_mi_modulo_manager" sequence="99"/>
```

## Grupos en Python

```python
def action_especial(self):
    if not self.env.user.has_group('mi_modulo.group_mi_modulo_manager'):
        raise UserError('Solo los gerentes pueden ejecutar esta acción.')

# Saltear permisos (con cuidado)
records = self.env['mi.modulo.modelo'].sudo().search([])
```

## Orden de carga en `__manifest__.py`

```python
'data': [
    'security/security_groups.xml',    # 1. Grupos primero
    'security/ir.model.access.csv',    # 2. Permisos
    # ... resto
],
```

> **Nunca** invertir el orden — los permisos referencian los grupos.

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Manifest]]
- [[Odoo 17 - Referencia]]
