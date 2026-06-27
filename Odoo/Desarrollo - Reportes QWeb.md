# Reportes QWeb (PDF) — Odoo 17/18/19

> Generados con Wkhtmltopdf. Fuente: skills de [[ypf17]].

## Estructura de archivos

```
report/
├── mi_reporte.xml            ← ir.actions.report + paper format
└── mi_reporte_template.xml   ← template QWeb (el HTML del PDF)
```

Ambos en `'data'` del `__manifest__.py`. Ver [[Desarrollo - Manifest]].

## Acción de reporte (`mi_reporte.xml`)

```xml
<!-- Paper format personalizado (opcional) -->
<record id="paperformat_mi_reporte" model="report.paperformat">
    <field name="name">Mi Reporte A4</field>
    <field name="format">A4</field>
    <field name="orientation">Portrait</field>   <!-- Portrait | Landscape -->
    <field name="margin_top">20</field>
    <field name="margin_bottom">15</field>
    <field name="margin_left">10</field>
    <field name="margin_right">10</field>
    <field name="dpi">90</field>
</record>

<!-- Acción de reporte -->
<record id="action_report_mi_reporte" model="ir.actions.report">
    <field name="name">Mi Reporte</field>
    <field name="model">mi.modulo.modelo</field>
    <field name="report_type">qweb-pdf</field>
    <field name="report_name">mi_modulo.report_mi_reporte_document</field>
    <field name="paperformat_id" ref="paperformat_mi_reporte"/>
    <!-- Hace que aparezca en el menú "Imprimir" del modelo -->
    <field name="binding_model_id" ref="model_mi_modulo_modelo"/>
    <field name="binding_type">report</field>
</record>
```

> Conversión de `_name` a `binding_model_id`: `mi.modulo.modelo` → `model_mi_modulo_modelo`

## Template QWeb (`mi_reporte_template.xml`)

```xml
<template id="report_mi_reporte_document">
    <t t-call="web.html_container">
        <t t-foreach="docs" t-as="doc">
            <t t-call="web.external_layout">
                <div class="page">
                    <!-- Encabezado -->
                    <div class="row mb-4">
                        <div class="col-6">
                            <h2><span t-field="doc.name"/></h2>
                        </div>
                        <div class="col-6 text-right">
                            <span t-field="doc.date" t-options='{"widget": "date"}'/>
                        </div>
                    </div>

                    <!-- Tabla de líneas -->
                    <table class="table table-sm table-bordered">
                        <thead>
                            <tr>
                                <th>Producto</th>
                                <th class="text-right">Cantidad</th>
                                <th class="text-right">Precio</th>
                                <th class="text-right">Subtotal</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr t-foreach="doc.line_ids" t-as="line">
                                <td><span t-field="line.product_id.name"/></td>
                                <td class="text-right"><span t-field="line.quantity"/></td>
                                <td class="text-right">
                                    <span t-field="line.price_unit"
                                          t-options='{"widget": "monetary", "display_currency": doc.currency_id}'/>
                                </td>
                                <td class="text-right">
                                    <span t-field="line.price_subtotal"
                                          t-options='{"widget": "monetary", "display_currency": doc.currency_id}'/>
                                </td>
                            </tr>
                        </tbody>
                        <tfoot>
                            <tr>
                                <td colspan="3" class="text-right"><strong>Total:</strong></td>
                                <td class="text-right">
                                    <strong>
                                        <span t-field="doc.amount_total"
                                              t-options='{"widget": "monetary", "display_currency": doc.currency_id}'/>
                                    </strong>
                                </td>
                            </tr>
                        </tfoot>
                    </table>

                    <!-- Notas condicionales -->
                    <div t-if="doc.notes" class="mt-3">
                        <p t-field="doc.notes"/>
                    </div>
                </div>
            </t>
        </t>
    </t>
</template>
```

## Custom parser (lógica extra en el reporte)

```python
# report/mi_reporte.py
from odoo import models

class ReportMiReporte(models.AbstractModel):
    _name = 'report.mi_modulo.report_mi_reporte_document'
    _description = 'Reporte Mi Documento'

    def _get_report_values(self, docids, data=None):
        docs = self.env['mi.modulo.modelo'].browse(docids)
        return {
            'doc_ids': docids,
            'doc_model': 'mi.modulo.modelo',
            'docs': docs,
            'data': data,
            'resumen': self._calcular_resumen(docs),  # variable extra al template
        }

    def _calcular_resumen(self, docs):
        return {
            'total_general': sum(docs.mapped('amount_total')),
            'cantidad_docs': len(docs),
        }
```

En el template: `<span t-esc="resumen['total_general']"/>`

## Llamar al reporte desde Python

```python
def action_imprimir(self):
    return self.env.ref('mi_modulo.action_report_mi_reporte').report_action(self)

def action_imprimir_con_data(self):
    data = {'fecha_corte': fields.Date.today()}
    return self.env.ref('mi_modulo.action_report_mi_reporte').report_action(self, data=data)
```

## Widgets QWeb más usados

```xml
<span t-field="doc.date"       t-options='{"widget": "date"}'/>
<span t-field="doc.date_time"  t-options='{"widget": "datetime"}'/>
<span t-field="doc.amount"     t-options='{"widget": "monetary", "display_currency": doc.currency_id}'/>
<span t-field="line.quantity"  t-options='{"widget": "float", "precision": 4}'/>
<div  t-field="doc.notes"      t-options='{"widget": "html"}'/>
<img  t-if="doc.partner_id.image_128"
      t-att-src="image_data_uri(doc.partner_id.image_128)" style="max-height:80px;"/>
```

## Condicionales y bucles QWeb

```xml
<div t-if="doc.amount_total > 0">Hay monto</div>
<t t-else="">Monto cero o negativo</t>

<tr t-foreach="doc.line_ids" t-as="line">
    <td t-if="line_first">Primera línea</td>
    <td><span t-field="line.name"/></td>
</tr>

<!-- Llamar a sub-template -->
<t t-call="mi_modulo.sub_template">
    <t t-set="variable_extra" t-value="'valor'"/>
</t>
```

## Ver también

- [[Desarrollo - ORM y Modelos]]
- [[Desarrollo - Manifest]]
- [[OWL - Frontend Odoo]] — reportes desde el frontend
