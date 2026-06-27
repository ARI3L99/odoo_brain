# OCA — Repositorios y Módulos

> Odoo Community Association — https://github.com/OCA
> **Siempre verificar si OCA tiene el módulo antes de desarrollar desde cero.**
> Todos los repos van en `odoo/custom/src/repos.yaml` y los módulos en `addons.yaml`.

---

## Cómo agregar un repo OCA

```yaml
# repos.yaml
./OCA/reporting-engine:
  defaults:
    depth: 1
  remotes:
    origin: https://github.com/OCA/reporting-engine.git
  merges:
    - origin 17.0
  target: origin 17.0
```

```yaml
# addons.yaml
OCA/reporting-engine:
  - report_xlsx        # módulo específico
  # - "*"             # todos (no recomendado en producción)
```

---

## Repos usados en proyectos Eynes

### OCA/reporting-engine ★★★★★ (más usado)

Herramientas de reportes avanzadas. Presente en **todos** los proyectos Eynes.

| Módulo | Qué hace | Proyectos |
|---|---|---|
| `report_xlsx` | Exportar reportes como Excel (.xlsx) | todos |
| `bi_sql_editor` | Editor de SQL para reportes BI | rafaela12, serivet |
| `bi_sql_editor_aggregate` | Agregaciones en reportes SQL | rafaela12 |
| `bi_view_editor` | Editor visual de vistas para BI | rafaela12 |
| `report_async` | Generación de reportes asíncrona (cola) | rafaela12 |
| `report_csv` | Exportar reportes como CSV | rafaela12 |
| `report_qr` | QR codes en reportes QWeb | rafaela12 |
| `report_qweb_parameter` | Parámetros dinámicos en reportes QWeb | rafaela12 |
| `report_qweb_pdf_watermark` | Marca de agua en PDFs | rafaela12 |
| `report_qweb_signer` | Firma digital en PDFs | rafaela12 |
| `report_wkhtmltopdf_param` | Parámetros extra para wkhtmltopdf | rafaela12 |
| `report_xlsx_helper` | Helpers para Excel (columnas, formatos) | rafaela12 |
| `kpi` + `kpi_dashboard` | KPIs y dashboard visual | rafaela12 |
| `report_substitute` | Reemplazar reportes según condición | rafaela12 |
| `report_py3o` | Reportes con plantillas ODT/ODS | rafaela12 |
| `report_label` | Etiquetas para reportes | rafaela12 |
| `sql_export` | Exportar resultados SQL a archivo | - |
| `base_comment_template` | Templates de comentarios en documentos | - |

**Cuándo revisar**: cualquier necesidad de exportar datos a Excel, generar reportes con formatos complejos, dashboards BI.

---

### OCA/server-ux ★★★★★

UX y herramientas de usuario. Presente en **todos** los proyectos Eynes.

| Módulo | Qué hace |
|---|---|
| `base_tier_validation` | Aprobaciones multi-nivel en cualquier modelo |
| `base_tier_validation_formula` | Condiciones con fórmula Python en aprobaciones |
| `base_tier_validation_forward` | Reenvío de aprobaciones |
| `mass_editing` | Edición masiva de registros desde lista |
| `date_range` | Rangos de fecha reutilizables (ej: "Q1 2024") |
| `date_range_account` | Integración date_range con períodos contables |
| `base_export_manager` | Permisos granulares para exportación |
| `multi_step_wizard` | Wizards de múltiples pasos |
| `sequence_reset_period` | Secuencias que se resetean por período |
| `base_revision` | Control de revisiones en documentos |
| `easy_switch_user` | Cambiar de usuario rápidamente (debug) |
| `base_custom_filter` | Filtros personalizados avanzados |
| `announcement` | Anuncios internos a usuarios |
| `base_cancel_confirm` | Confirmación antes de cancelar registros |
| `base_archive_date` | Fecha de archivado automático |
| `document_quick_access` | Acceso rápido a documentos |

**Cuándo revisar**: flujos de aprobación, edición masiva, validaciones complejas de UX.

---

### OCA/server-tools ★★★★

Herramientas técnicas. Presente en eynes15, ivess19, serivet, rafaela12, kasch.

| Módulo | Qué hace |
|---|---|
| `auditlog` | Log de cambios en campos de modelos |
| `base_exception` | Sistema de excepciones bloqueantes configurables |
| `base_jsonify` | Serializar recordsets a JSON fácilmente |
| `base_kanban_stage` | Stages de kanban reutilizables entre modelos |
| `auto_backup` | Backup automático de la base de datos |
| `base_search_fuzzy` | Búsqueda fuzzy (trigram) en campos texto |
| `base_time_parameter` | Parámetros con historial temporal |
| `base_name_search_improved` | Mejora la búsqueda por nombre en Many2one |
| `base_sparse_field_list_support` | Soporte de `sparse_field` en listas |
| `attachment_queue` | Cola de procesamiento de adjuntos |
| `cron_inactivity_period` | Desactivar crons por período de inactividad |
| `base_custom_info` | Campos personalizados genéricos en cualquier modelo |
| `base_multi_image` | Múltiples imágenes en un registro |
| `base_fontawesome` | Font Awesome en vistas Odoo |
| `configuration_helper` | Helpers para configuración de módulos |

**Cuándo revisar**: auditoría, logging, búsquedas avanzadas, campos personalizados sin migración.

---

### OCA/web ★★★★

Widgets y UX frontend. Presente en la mayoría de proyectos.

| Módulo | Qué hace |
|---|---|
| `web_widget_x2many_2d_matrix` | Tabla/matriz editable para One2many (ej: horas por día) |
| `web_environment_ribbon` | Ribbon de entorno (staging/devel/test) |
| `web_responsive` | Layout responsive para móviles |
| `web_notify` | Notificaciones toast configurables |
| `web_dialog_size` | Dialogs redimensionables |
| `web_domain_field` | Campo de dominio visual |
| `web_m2x_options` | Opciones avanzadas para campos Many2one/Many2many |
| `web_refresher` | Botón de refresh en vistas |
| `web_listview_range_select` | Selección por rango en listas |
| `web_disable_export_group` | Controlar quién puede exportar datos |
| `web_favicon` | Favicon personalizado por empresa |
| `web_ir_actions_act_multi` | Acciones sobre múltiples registros |
| `web_remember_tree_column_width` | Recordar ancho de columnas en lista |
| `web_tree_dynamic_colored_field` | Colorear filas de lista dinámicamente |
| `web_timeline` | Vista de línea de tiempo |
| `web_widget_text_markdown` | Campo textarea con markdown |
| `web_widget_digitized_signature` | Campo de firma digital |
| `web_search_with_and` | Búsqueda con operador AND (por defecto es OR) |

**Cuándo revisar**: cualquier widget custom, UX de listas/formularios, antes de crear un campo OWL desde cero.

---

### OCA/account-financial-reporting ★★★★

Reportes financieros. Presente en casi todos los proyectos con contabilidad.

| Módulo | Qué hace |
|---|---|
| `account_financial_report` | Balance, P&L, Mayor, Trial Balance |
| `partner_statement` | Estado de cuenta por partner |
| `account_tax_balance` | Balance de impuestos por período |
| `account_move_line_report_xls` | Asientos contables a Excel |
| `account_export_csv` | Exportar asientos a CSV |
| `mis_builder_cash_flow` | Flujo de caja con MIS Builder |

**Cuándo revisar**: balance, mayor contable, estado de cuenta de proveedores/clientes.

---

### OCA/account-invoicing ★★★ (solo v12 en rafaela12)

Extensiones de facturación. Muy usado en rafaela12 (Odoo 12).

| Módulo relevante | Qué hace |
|---|---|
| `account_invoice_merge` | Fusionar facturas en una sola |
| `account_invoice_pricelist` | Precios en factura según lista de precios |
| `account_invoice_fixed_discount` | Descuento fijo por línea |
| `account_invoice_triple_discount` | Triple descuento |
| `account_invoice_tier_validation` | Aprobación multi-nivel en facturas |
| `account_invoice_refund_link` | Link factura ↔ nota de crédito |
| `account_invoice_mass_sending` | Envío masivo de facturas |
| `account_invoice_date_due` | Fecha de vencimiento editable |
| `account_invoice_force_number` | Forzar número de factura |
| `account_invoice_line_sequence` | Secuencia en líneas de factura |

> En Odoo 17+ mucho de esto ya está en el core. Verificar antes de instalar.

---

### OCA/account-reconcile ★★★

Conciliación bancaria. Usado en aceros21, diesel, francoparma, macro17, rafaela12.

| Módulo | Qué hace |
|---|---|
| `account_reconcile_oca` | Motor de conciliación OCA (reemplaza el nativo) |
| `account_reconcile_model_oca` | Modelos de conciliación OCA |
| `account_statement_base` | Base para extractos bancarios OCA |
| `account_in_payment` | Estado "En pago" visible en facturas |
| `account_mass_reconcile` | Conciliación masiva automatizada |

---

### OCA/bank-statement-import ★★★

Importación de extractos bancarios. Presente en casi todos los proyectos.

| Módulo | Qué hace |
|---|---|
| `account_statement_import` | Motor base de importación |
| `account_statement_import_txt_xlsx` | Importar extractos desde TXT/XLSX |
| `account_statement_import_ofx` | Importar formato OFX (bancos US) |
| `account_statement_import_camt` | Importar formato CAMT (bancos EU) |
| `account_statement_import_online` | Importación online (APIs bancarias) |
| `account_bank_statement_import_move_line` | Importar desde asientos existentes |

---

### OCA/sale-workflow ★★★

Extensiones de ventas. Usado en diesel y rafaela12.

| Módulo relevante | Qué hace |
|---|---|
| `sale_order_line_input_quantity` | Cantidad editable en confirmación |
| `sale_order_price_recalculation` | Recalcular precios en pedidos |
| `sale_quotation_number` | Numeración de presupuestos |
| `sale_advance_payment` | Anticipos en pedidos de venta |
| `sale_discount_total` | Descuento global en pedido |
| `sale_order_revision` | Control de revisiones de pedidos |
| `sale_shipping_info_helper` | Información de envío en pedido |
| `sale_validity` | Fecha de validez en presupuestos |
| `product_supplierinfo_for_customer` | Precios de proveedor visibles en ventas |

---

### OCA/purchase-workflow ★★★ (rafaela12)

| Módulo relevante | Qué hace |
|---|---|
| `purchase_tier_validation` | Aprobación multi-nivel en compras |
| `purchase_order_approved` | Estado "Aprobado" en compras |
| `purchase_order_line_sequence` | Secuencia en líneas de compra |
| `purchase_blanket_order` | Órdenes marco de compra |
| `purchase_order_product_recommendation` | Recomendaciones de productos |

---

### OCA/hr ★★★

RRHH. Usado en ypf17 (solo `hr_employee_firstname`), serivet, rafaela12, eynes15.

| Módulo relevante | Qué hace |
|---|---|
| `hr_employee_firstname` | Separar nombre/apellido en empleados |
| `hr_employee_age` | Calcular edad del empleado |
| `hr_employee_document` | Documentos por empleado |
| `hr_contract_multi_jobs` | Múltiples puestos en un contrato |
| `hr_skill_level` | Niveles de habilidades |
| `hr_attendance_reason` | Motivo de asistencia |
| `hr_department_code` | Código de departamento |

---

### OCA/hr-holidays ★★★ (ypf17, eynes15)

| Módulo | Qué hace |
|---|---|
| `hr_holidays_public` | Feriados públicos para ausencias |
| `hr_leave_type_work_days` | Licencias en días hábiles |
| `hr_leave_accrual_plan` | Acumulación de licencias |

---

### OCA/manufacture ★★★

Fabricación. Usado en francoparma, imoberdof, serivet.

| Módulo relevante | Qué hace |
|---|---|
| `mrp_bom_line_sequence` | Secuencia en líneas de lista de materiales |
| `mrp_production_note` | Notas en órdenes de fabricación |
| `mrp_workcenter_load` | Carga de centros de trabajo |
| `mrp_lot_number_auto` | Número de lote automático |
| `mrp_product_variants` | Variantes en lista de materiales |
| `quality_control_oca` | Control de calidad en fabricación |
| `mrp_traceability_matrix` | Matriz de trazabilidad |

---

### OCA/stock-logistics-workflow ★★★

Operaciones de stock. Usado en diesel, serivet, rafaela12.

| Módulo relevante | Qué hace |
|---|---|
| `stock_picking_invoice_link` | Link albarán ↔ factura |
| `stock_picking_return_lot` | Retorno de lotes específicos |
| `stock_move_line_auto_fill` | Autocompletar líneas de movimiento |
| `stock_lot_on_hand_only` | Mostrar solo lotes con stock |
| `stock_picking_backorder_strategy` | Estrategia de backorders |
| `stock_return_request` | Solicitud de devolución |

---

### OCA/mis-builder ★★ (macro17, rafaela12)

| Módulo | Qué hace |
|---|---|
| `mis_builder` | Motor de reportes financieros con fórmulas |
| `mis_builder_budget` | Presupuestos en MIS Builder |
| `mis_builder_demo` | Demos y ejemplos |

**Cuándo revisar**: antes de crear cualquier reporte financiero de P&L / Balance personalizado.

---

### OCA/credit-control ★★ (diesel)

| Módulo | Qué hace |
|---|---|
| `account_credit_control` | Límite de crédito y seguimiento |
| `account_financial_risk` | Riesgo financiero por partner |
| `account_invoice_overdue_reminder` | Recordatorio de facturas vencidas |
| `sale_financial_risk` | Bloqueo de ventas por riesgo |

---

### OCA/contract ★★ (eynes15)

| Módulo | Qué hace |
|---|---|
| `contract` | Contratos con facturación recurrente automática |
| `contract_sale` | Contratos desde pedido de venta |
| `contract_variable_discount` | Descuentos variables en contratos |

---

### OCA/commission ★★ (diesel, rafaela12)

| Módulo | Qué hace |
|---|---|
| `sale_commission` | Comisiones de ventas para vendedores |
| `sale_commission_formula` | Comisiones con fórmulas Python |

---

### OCA/queue ★★ (rafaela12, serivet)

| Módulo | Qué hace |
|---|---|
| `queue_job` | Cola de tareas asíncronas (similar a Celery) |
| `queue_job_cron` | Crons integrados con queue_job |

**Cuándo revisar**: operaciones pesadas que no pueden bloquear al usuario (importaciones, sincronizaciones).

---

### OCA/spreadsheet ★★ (diesel)

| Módulo | Qué hace |
|---|---|
| `spreadsheet_oca` | Hojas de cálculo integradas en Odoo |
| `spreadsheet_dashboard_oca` | Dashboards con spreadsheets |

---

### OCA/sign ★★ (l10n-v19-testing)

| Módulo | Qué hace |
|---|---|
| `sign_oca` | Firma electrónica de documentos |

---

### OCA/helpdesk ★★ (eynes15)

| Módulo | Qué hace |
|---|---|
| `helpdesk_mgmt` | Sistema de tickets de soporte |
| `helpdesk_type` | Tipos de tickets |
| `helpdesk_team_restrict` | Restricción de equipos |

---

### OCA/timesheet ★★ (eynes15)

| Módulo | Qué hace |
|---|---|
| `hr_timesheet_task_domain` | Dominio en tareas para imputar horas |
| `timesheet_task_second_approver` | Segundo aprobador de timesheets |

---

### OCA/pos ★★ (francoparma)

| Módulo relevante | Qué hace |
|---|---|
| `pos_lot_selection` | Selección de lote en POS |
| `pos_product_category_multi_select` | Múltiples categorías en POS |
| `pos_order_customer_note` | Notas de cliente en POS |
| `pos_product_available` | Stock disponible visible en POS |

---

### OCA/stock-logistics-barcode ★ (imoberdof)

| Módulo | Qué hace |
|---|---|
| `stock_barcodes` | Escáner de códigos de barras en operaciones de stock |
| `stock_barcodes_gs1` | Soporte GS1/EAN-128 |

---

### OCA/report-print-send ★ (rafaela12, imoberdof)

| Módulo | Qué hace |
|---|---|
| `print_action` | Acciones de impresión configurables |
| `printer_endpoint` | Impresión directa a impresoras de red |

---

### OCA/crm ★ (rafaela12)

| Módulo relevante | Qué hace |
|---|---|
| `crm_stage_probability` | Probabilidad por etapa en CRM |
| `crm_lead_firstname` | Nombre/apellido separados en leads |

---

### OCA/social ★ (rafaela12, serivet, eynes15)

| Módulo relevante | Qué hace |
|---|---|
| `mail_tracking` | Tracking de correos enviados |
| `mail_tracking_mailgun` | Tracking via Mailgun API |
| `mass_mailing_list_dynamic` | Listas de mailing dinámicas con dominio |

---

### OCA/account-financial-tools ★ (eynes15, serivet, rafaela12)

| Módulo relevante | Qué hace |
|---|---|
| `account_asset_management` | Activos fijos (más completo que el nativo) |
| `account_fiscal_year` | Años fiscales |
| `account_chart_update` | Actualizar plan de cuentas sin reinstalar |
| `account_cash_basis_group_base_line` | Agrupación de base en cuentas de caja |

---

### OCA/account-budgeting ★ (rafaela12, serivet)

| Módulo | Qué hace |
|---|---|
| `account_budget_oca` | Presupuestos contables (alternativa al nativo) |

---

### OCA/maintenance ★ (rafaela12, serivet)

| Módulo relevante | Qué hace |
|---|---|
| `maintenance_equipment_bom` | Lista de materiales en equipos |
| `maintenance_request_stage_state` | Estados avanzados en solicitudes |

---

### OCA/partner-contact ★ (kasch)

| Módulo relevante | Qué hace |
|---|---|
| `partner_identification` | Tipos de identificación (DNI, CUIT, etc.) |
| `partner_contact_department` | Departamento en contactos |
| `partner_address_street3` | Calle 3 extra en direcciones |

---

### OCA/project ★ (rafaela12, serivet)

| Módulo relevante | Qué hace |
|---|---|
| `project_timeline` | Vista de línea de tiempo en proyectos |
| `project_status` | Estados customizables en proyectos |
| `project_task_default_stage` | Stage por defecto por tipo de tarea |
| `project_role` | Roles en proyectos |

---

### OCA/server-auth ★ (macro17, rafaela12)

| Módulo relevante | Qué hace |
|---|---|
| `auth_jwt` | Autenticación JWT para APIs |
| `auth_api_key` | Autenticación por API key |
| `auth_ldap_group` | Grupos LDAP mapeados a grupos Odoo |
| `auth_oauth_multi_token` | Múltiples tokens OAuth |

---

## Diagrama de uso por proyecto

| Repo OCA | aceros21 | diesel | eynes15 | francoparma | imoberdof | ivess19 | macro17 | rafaela12 | serivet | ypf17 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| reporting-engine | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| server-ux | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | - |
| web | ✓ | ✓ | ✓ | - | ✓ | ✓ | - | ✓ | ✓ | ✓ |
| account-financial-reporting | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ | ✓ | ✓ | - |
| bank-statement-import | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ | ✓ | - | - |
| account-reconcile | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ | ✓ | - | - |
| server-tools | - | - | ✓ | - | - | ✓ | - | ✓ | ✓ | - |
| sale-workflow | - | ✓ | - | - | - | - | - | ✓ | - | - |
| manufacture | - | - | - | ✓ | ✓ | - | - | - | ✓ | - |
| hr | - | - | ✓ | - | - | - | - | ✓ | ✓ | ✓ |
| credit-control | - | ✓ | - | - | - | - | - | - | - | - |

---

## Ver también

- [[Odoomates - OdooApps]] — alternativa a varios módulos OCA
- [[CybroOdoo - CybroAddons]] — módulos de CybroSys
- [[Otros Repos Externos]] — muk-it, adhoc, akretion, etc.
- [[Infraestructura/Doodba - Entornos Eynes]] — cómo agregar repos al entorno
