# Antes de Desarrollar — Checklist de Módulos Existentes

**Regla**: antes de escribir una sola línea de código, verificar si ya existe algo que cubra el 80% del requerimiento.

El costo de agregar un módulo al `repos.yaml` es casi cero. El costo de mantener código propio es permanente.

---

## Checklist rápido

- [ ] ¿Lo tiene Odoo **nativo** (Community o Enterprise)?
- [ ] ¿Lo tiene **OCA**? → [[Repos Externos/OCA - Repositorios y Módulos|OCA]]
- [ ] ¿Lo tiene **Odoomates**? → [[Repos Externos/Odoomates - OdooApps|Odoomates]]
- [ ] ¿Lo tiene **CybroAddons**? → [[Repos Externos/CybroOdoo - CybroAddons|CybroAddons]]
- [ ] ¿Ya existe en otro **proyecto Eynes**? → [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
- [ ] ¿Está en **l10n_ar_eynes**? → [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]

Solo si todo lo anterior falla → desarrollar.

---

## Por área funcional

### Reportes y exportaciones

| Necesito... | Módulo | Repo |
|---|---|---|
| Exportar a Excel | `report_xlsx` | OCA/reporting-engine |
| Reporte con parámetros dinámicos | `report_qweb_parameter` | OCA/reporting-engine |
| Dashboard BI con SQL | `bi_sql_editor` | OCA/reporting-engine |
| KPIs visuales | `kpi_dashboard` | OCA/reporting-engine |
| Balance / P&L / Mayor | `account_financial_report` | OCA/account-financial-reporting |
| Estado de cuenta por cliente | `partner_statement` | OCA/account-financial-reporting |
| Reportes financieros con fórmulas | `mis_builder` | OCA/mis-builder |
| Balance de impuestos | `account_tax_balance` | OCA/account-financial-reporting |
| Asientos a Excel | `account_move_line_report_xls` | OCA/account-financial-reporting |

### Contabilidad

| Necesito... | Módulo | Repo |
|---|---|---|
| Conciliación bancaria mejorada | `account_reconcile_oca` + `account_statement_base` | OCA/account-reconcile |
| Importar extractos bancarios | `account_statement_import_txt_xlsx` | OCA/bank-statement-import |
| Límite de crédito | `account_financial_risk` | OCA/credit-control |
| Seguimiento de deudores | `account_credit_control` | OCA/credit-control |
| Recordatorio facturas vencidas | `account_invoice_overdue_reminder` | OCA/credit-control |
| Activos fijos mejorados | `account_asset_management` | OCA/account-financial-tools |
| Años fiscales | `account_fiscal_year` | OCA/account-financial-tools |
| Presupuestos contables | `account_budget_oca` | OCA/account-budgeting |
| Presupuestos (alt. Community) | `om_account_budget` | Odoomates |
| Seguimiento deudores (alt.) | `om_account_followup` | Odoomates |
| Aprobación de pagos | `account_payment_approval` | CybroAddons |
| Cheques posfechados (PDC) | `account_pdc` | CybroAddons |
| Percepciones y retenciones AR | ya en `l10n_ar_eynes` | [[Localización Argentina/Percepciones y Retenciones]] |
| Factura electrónica AFIP | ya en `l10n_ar_eynes` | [[Localización Argentina/AFIP - WSAA y WSFE]] |

### Ventas

| Necesito... | Módulo | Repo |
|---|---|---|
| Descuento global en pedido | `sale_discount_total` | OCA/sale-workflow |
| Anticipos en ventas | `sale_advance_payment` | OCA/sale-workflow |
| Control de revisiones de pedidos | `sale_order_revision` | OCA/sale-workflow |
| Fecha de validez en presupuesto | `sale_validity` | OCA/sale-workflow |
| Bloqueo por riesgo financiero | `sale_financial_risk` | OCA/credit-control |
| Comisiones de vendedores | `sale_commission` | OCA/commission |

### Compras

| Necesito... | Módulo | Repo |
|---|---|---|
| Aprobación multinivel de compras | `purchase_tier_validation` | OCA/purchase-workflow |
| Estado "aprobado" en OC | `purchase_order_approved` | OCA/purchase-workflow |
| Órdenes marco de compra | `purchase_blanket_order` | OCA/purchase-workflow |

### Stock y Logística

| Necesito... | Módulo | Repo |
|---|---|---|
| Link albarán ↔ factura | `stock_picking_invoice_link` | OCA/stock-logistics-workflow |
| Estrategia de backorders | `stock_picking_backorder_strategy` | OCA/stock-logistics-workflow |
| Lote solo con stock disponible | `stock_lot_on_hand_only` | OCA/stock-logistics-workflow |
| Escáner de barcodes | `stock_barcodes` | OCA/stock-logistics-barcode |

### Fabricación

| Necesito... | Módulo | Repo |
|---|---|---|
| Control de calidad | `quality_control_oca` | OCA/manufacture |
| Trazabilidad de lotes | `mrp_traceability_matrix` | OCA/manufacture |
| Número de lote automático | `mrp_lot_number_auto` | OCA/manufacture |
| Carga de centros de trabajo | `mrp_workcenter_load` | OCA/manufacture |

### RRHH

| Necesito... | Módulo | Repo |
|---|---|---|
| Feriados públicos | `hr_holidays_public` | OCA/hr-holidays |
| Separar nombre/apellido | `hr_employee_firstname` | OCA/hr |
| Documentos de empleado | `hr_employee_document` | OCA/hr |
| Nómina (sin Enterprise) | `om_hr_payroll` + `om_hr_payroll_account` | Odoomates |
| Nómina AR | módulos de `hr-localization` Eynes | proyectos Eynes |

### Proyectos y Tareas

| Necesito... | Módulo | Repo |
|---|---|---|
| Vista línea de tiempo | `project_timeline` | OCA/project |
| Estados custom en proyectos | `project_status` | OCA/project |
| Roles en proyectos | `project_role` | OCA/project |
| Checklists en tareas | `task_check_list` | Odoomates |
| Timesheets con dominio en tareas | `hr_timesheet_task_domain` | OCA/timesheet |

### UX y Frontend

| Necesito... | Módulo | Repo |
|---|---|---|
| Aprobaciones multinivel | `base_tier_validation` | OCA/server-ux |
| Edición masiva en lista | `mass_editing` | OCA/server-ux |
| Rangos de fecha reutilizables | `date_range` | OCA/server-ux |
| Wizard de múltiples pasos | `multi_step_wizard` | OCA/server-ux |
| Widget tabla/matriz editable | `web_widget_x2many_2d_matrix` | OCA/web |
| Ribbon de entorno | `web_environment_ribbon` | OCA/web |
| Many2one con más opciones | `web_m2x_options` | OCA/web |
| Colorear filas dinámicamente | `web_tree_dynamic_colored_field` | OCA/web |
| Campo de firma digital | `web_widget_digitized_signature` | OCA/web |
| Búsqueda con AND | `web_search_with_and` | OCA/web |
| Layout responsive | `web_responsive` | OCA/web |
| Campo markdown | `web_widget_text_markdown` | OCA/web |

### Herramientas técnicas

| Necesito... | Módulo | Repo |
|---|---|---|
| Auditoría de cambios en campos | `auditlog` | OCA/server-tools |
| Excepciones bloqueantes config. | `base_exception` | OCA/server-tools |
| Serializar recordsets a JSON | `base_jsonify` | OCA/server-tools |
| Búsqueda fuzzy (trigram) | `base_search_fuzzy` | OCA/server-tools |
| Cola de tareas asíncronas | `queue_job` | OCA/queue |
| Backup automático | `auto_backup` | OCA/server-tools |
| Campos personalizados genéricos | `base_custom_info` | OCA/server-tools |
| Permisos de exportación | `base_export_manager` | OCA/server-ux |

### Autenticación e Integraciones

| Necesito... | Módulo | Repo |
|---|---|---|
| REST API para Odoo | `rest_api_odoo` | CybroAddons |
| Autenticación JWT | `auth_jwt` | OCA/server-auth |
| Autenticación por API key | `auth_api_key` | OCA/server-auth |
| Contratos con facturación recurrente | `contract` | OCA/contract |
| Firma electrónica de docs | `sign_oca` | OCA/sign |
| Impresión directa a impresoras | `print_action` | OCA/report-print-send |

### POS

| Necesito... | Módulo | Repo |
|---|---|---|
| Múltiples UoM en POS | `product_multi_uom_pos` | CybroAddons |
| Cargo de servicio en POS | `om_pos_service_charge` | Odoomates |
| Selección de lote en POS | `pos_lot_selection` | OCA/pos |

---

## Árbol de decisión

```
¿Necesito desarrollar algo nuevo?
│
├─ ¿Es lógica de negocio argentina (impuestos, AFIP, IIBB)?
│       └─ Revisar l10n_ar_eynes primero → si no está, extender ese módulo
│
├─ ¿Es un reporte o exportación de datos?
│       └─ OCA/reporting-engine → report_xlsx, bi_sql_editor, kpi_dashboard
│
├─ ¿Es un widget de UI o mejora visual?
│       └─ OCA/web → revisar los 129 módulos disponibles
│
├─ ¿Es lógica de aprobación o validación?
│       └─ OCA/server-ux → base_tier_validation, base_exception
│
├─ ¿Es contabilidad, bancos, conciliación?
│       └─ OCA/account-* → varios repos disponibles
│
├─ ¿Es una integración externa (REST, API)?
│       └─ CybroAddons → rest_api_odoo + auth_api_key/auth_jwt
│
├─ ¿Es funcionalidad Enterprise que el cliente no tiene?
│       └─ Odoomates → presupuestos, nómina, seguimiento deudores
│
└─ No existe en ningún repo → desarrollar en módulo custom del cliente
```

---

## Cómo verificar si un módulo existe en el repo

```bash
# Buscar en repos ya clonados en el proyecto
find odoo/auto/addons -name "__manifest__.py" | xargs grep -l "nombre_funcionalidad"

# Buscar módulo por nombre exacto
find odoo/auto/addons -maxdepth 2 -name "report_xlsx" -type d

# Buscar en OCA/reporting-engine clonado
ls odoo/auto/addons/OCA/reporting-engine/

# Buscar en GitHub (si no está clonado)
# https://github.com/OCA/<repo>/find/<version>
```

---

## Cuándo sí desarrollar desde cero

- La funcionalidad es muy específica del cliente (lógica de negocio propia)
- El módulo externo existe pero requiere demasiada modificación (fork = deuda)
- El módulo externo está desmantenido o roto en la versión objetivo
- La lógica involucra `l10n_ar_eynes` y es mejor extender ese módulo directamente

---

## Ver también

- [[Repos Externos/OCA - Repositorios y Módulos|OCA — catálogo completo]]
- [[Repos Externos/Odoomates - OdooApps|Odoomates]]
- [[Repos Externos/CybroOdoo - CybroAddons|CybroAddons]]
- [[Repos Externos/Otros Repos Externos|Otros Repos]]
- [[Infraestructura/Doodba - Entornos Eynes|Cómo agregar repos al entorno]]
