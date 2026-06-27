# Vistas XML — Odoo 17/18/19

> Referencia técnica. Fuente: skills de [[ypf17]].

## Form View

```xml
<record id="mi_modelo_view_form" model="ir.ui.view">
    <field name="name">mi.modulo.modelo.view.form</field>
    <field name="model">mi.modulo.modelo</field>
    <field name="arch" type="xml">
        <form string="Mi Modelo">
            <header>
                <button name="action_confirm" string="Confirmar" type="object"
                        class="btn-primary" invisible="state != 'draft'"/>
                <button name="action_cancel" string="Cancelar" type="object"
                        invisible="state in ('done', 'cancel')"/>
                <field name="state" widget="statusbar" statusbar_visible="draft,confirmed,done"/>
            </header>
            <sheet>
                <!-- Smart buttons -->
                <div class="oe_button_box" name="button_box">
                    <button type="object" name="action_ver_facturas"
                            class="oe_stat_button" icon="fa-pencil-square-o"
                            invisible="invoice_count == 0">
                        <field name="invoice_count" widget="statinfo" string="Facturas"/>
                    </button>
                </div>

                <div class="oe_title">
                    <h1><field name="name" placeholder="Nombre..."/></h1>
                </div>

                <group>
                    <group>
                        <field name="partner_id"/>
                        <field name="date"/>
                    </group>
                    <group>
                        <field name="company_id" groups="base.group_multi_company"/>
                        <field name="currency_id" invisible="1"/>
                        <field name="amount_total" widget="monetary"/>
                    </group>
                </group>

                <notebook>
                    <page string="Líneas" name="lines">
                        <field name="line_ids">
                            <tree editable="bottom">
                                <field name="sequence" widget="handle"/>
                                <field name="product_id"/>
                                <field name="quantity"/>
                                <field name="price_unit"/>
                                <field name="price_subtotal" sum="Total"/>
                            </tree>
                        </field>
                    </page>
                    <page string="Info adicional" name="extra_info">
                        <group>
                            <field name="notes" widget="html"/>
                        </group>
                    </page>
                </notebook>
            </sheet>

            <!-- Chatter (requiere mail.thread en el modelo) -->
            <div class="oe_chatter">
                <field name="message_follower_ids"/>
                <field name="activity_ids"/>
                <field name="message_ids"/>
            </div>
        </form>
    </field>
</record>
```

## Tree / List View

```xml
<record id="mi_modelo_view_tree" model="ir.ui.view">
    <field name="name">mi.modulo.modelo.view.tree</field>
    <field name="model">mi.modulo.modelo</field>
    <field name="arch" type="xml">
        <tree decoration-danger="state == 'cancel'"
              decoration-success="state == 'done'"
              decoration-muted="active == False">
            <field name="name"/>
            <field name="partner_id"/>
            <field name="date"/>
            <field name="amount_total" sum="Total" widget="monetary"/>
            <field name="currency_id" invisible="1"/>
            <field name="state" widget="badge"
                   decoration-success="state == 'done'"
                   decoration-warning="state == 'confirmed'"
                   decoration-danger="state == 'cancel'"/>
            <field name="active" invisible="1"/>  <!-- necesario para filtro Archivados -->
        </tree>
    </field>
</record>
```

## Search View

```xml
<record id="mi_modelo_view_search" model="ir.ui.view">
    <field name="name">mi.modulo.modelo.view.search</field>
    <field name="model">mi.modulo.modelo</field>
    <field name="arch" type="xml">
        <search string="Buscar">
            <field name="name" filter_domain="[('name', 'ilike', self)]"/>
            <field name="partner_id"/>

            <filter name="draft"     string="Borrador"   domain="[('state','=','draft')]"/>
            <filter name="confirmed" string="Confirmado" domain="[('state','=','confirmed')]"/>
            <separator/>
            <filter name="my_records" string="Mis registros" domain="[('user_id', '=', uid)]"/>
            <separator/>
            <filter name="active_test" string="Archivados" domain="[('active','=',False)]"/>

            <group expand="0" string="Agrupar por">
                <filter name="group_partner" string="Cliente"  context="{'group_by': 'partner_id'}"/>
                <filter name="group_state"   string="Estado"   context="{'group_by': 'state'}"/>
                <filter name="group_date"    string="Fecha"    context="{'group_by': 'date:month'}"/>
            </group>
        </search>
    </field>
</record>
```

## Window Action y Menú

```xml
<record id="mi_modelo_action" model="ir.actions.act_window">
    <field name="name">Mi Modelo</field>
    <field name="res_model">mi.modulo.modelo</field>
    <field name="view_mode">tree,form,kanban</field>
    <field name="search_view_id" ref="mi_modelo_view_search"/>
</record>

<menuitem id="mi_modulo_menu_root" name="Mi Módulo" sequence="90"/>
<menuitem id="mi_modulo_menu_main" name="Mi Modelo"
          parent="mi_modulo_menu_root" action="mi_modelo_action" sequence="10"/>
```

## Herencia de vistas (xpath)

```xml
<record id="mi_view_inherit" model="ir.ui.view">
    <field name="model">sale.order</field>
    <field name="inherit_id" ref="sale.view_order_form"/>
    <field name="arch" type="xml">

        <!-- Después de un campo -->
        <xpath expr="//field[@name='partner_id']" position="after">
            <field name="campo_extra"/>
        </xpath>

        <!-- Antes de un campo -->
        <xpath expr="//field[@name='date_order']" position="before">
            <field name="mi_campo"/>
        </xpath>

        <!-- Reemplazar -->
        <xpath expr="//field[@name='note']" position="replace">
            <field name="note" widget="html"/>
        </xpath>

        <!-- Modificar atributos -->
        <xpath expr="//field[@name='user_id']" position="attributes">
            <attribute name="invisible">1</attribute>
        </xpath>

        <!-- Nueva pestaña en notebook -->
        <xpath expr="//notebook" position="inside">
            <page string="Mi pestaña" name="mi_pagina">
                <group>
                    <field name="campo_1"/>
                </group>
            </page>
        </xpath>

    </field>
</record>
```

## Visibilidad condicional — Odoo 17+ (sin `attrs`)

```xml
<!-- Odoo 17+: expresión Python directa, attrs obsoleto -->
<field name="campo" invisible="state != 'draft'"/>
<field name="campo" readonly="state == 'done'"/>
<field name="campo" required="es_requerido == True"/>

<button name="action_confirm" string="Confirmar" type="object"
        invisible="state != 'draft'"/>
```

> **Atención**: `attrs=` es obsoleto en v17. Siempre usar `invisible=`, `readonly=`, `required=` directamente.

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Wizards]]
- [[OWL - Frontend Odoo]]
- [[Odoo 17 - Referencia]]
