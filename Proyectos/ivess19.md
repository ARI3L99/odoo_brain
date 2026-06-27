# Ivess

## Stack

| | |
|---|---|
| Odoo | **19.0** |
| Postgres | **17** |
| Enterprise | ✅ |
| Doodba | Tecnativa (docker-compose v2.4) |
| Imagen | `registry.eynes.com.ar/ivess/ivess19:master-latest` |
| Path | `/home/ari3l/eynes/ivess19/` |

## Dominio de negocio

Ivess es una empresa de distribución de agua y servicio de mantenimiento de equipos (heladeras de agua, dispensers). Opera con una flota de vehículos que realizan rutas de entrega a clientes, con gestión de bidones/contenedores y control de consumo de agua por cliente.

El flujo principal en Odoo combina ventas/logística (rutas de distribución con clientes asignados, pedidos por canal de registro, razones de no compra) con un área de taller para reparación de equipos Frío/Calor (heladeras, dispensers). Los equipos de mantenimiento reciben tickets desde un middleware externo, los reparan a través de un pipeline de etapas secuenciales, y el sistema emite reportes vía webservice hacia ese middleware.

La integración más destacada es el webservice bidireccional con el middleware propio de Ivess: el middleware crea tickets de helpdesk en Odoo via JSON-2 API (con patente del equipo, usuario, ítems), y Odoo notifica al middleware sobre cambios de estado, posiciones fiscales, percepciones y razones de no compra.

## Módulos propios

### Area: Logística y distribución

#### `logistic_custom_ivess`
Núcleo del negocio de distribución. Gestiona rutas de entrega, canales de registro, tipos de cliente, contenedores de agua y visitas.

- **Modelos propios**: `delivery.route`, `delivery.route.number`, `registration.channel`, `replacement.reason`, `water.container`, `water.container.state`, `partner.distribution`, `no.purchase.reason`, `client.type`, `template.delivery.route`, `user.assigned.lines`, `role`, `visit.status`, `res.partner.water.consumption`
- **Modelos extendidos**: `res.partner`, `sale.order`, `sale.order.line`, `account.move`, `product.template`, `purchase.order.line`, `res.company`
- **Depends**: `base`, `account`, `sale`, `fleet`, `mail`, `l10n_ar_eynes`
- **Cron**: verifica estados de partner diariamente a las 2 AM; genera rutas mensuales desde plantillas el 1ro de cada mes

#### `custom_ivess_product`
Extensiones de productos para el contexto de distribución de agua. Agrega configuraciones a categorías de producto (secuencias), personaliza templates de email y parches al composor de mensajes.

- **Modelos propios**: ninguno (solo extiende)
- **Modelos extendidos**: `product.category`, `product.template`, `mail.compose.message`, `mail.template`, `res.users`, `stock.request.order`, `stock.request`, `res.config.settings`
- **Depends**: `base`, `mail`, `product`, `stock`, `sale_stock`, `stock_request`

### Area: Helpdesk y mantenimiento de equipos

#### `helpdesk_maint_custom`
Extiende Helpdesk con tipos de equipo y campos propios para el flujo de taller. Vincula tickets de helpdesk con equipos de mantenimiento, órdenes de reparación y solicitudes de mantenimiento.

- **Modelos propios**: `helpdesk.ticket.item` (ítems de un ticket), `maintenance.request.material` (materiales de una solicitud), `maintenance.equipment.infraction` (infracciones de equipo)
- **Modelos extendidos**: `helpdesk.ticket`, `helpdesk.team`, `maintenance.request`, `maintenance.equipment`, `maintenance.stage`, `ir.attachment`
- **Depends**: `helpdesk`, `hr`, `website_helpdesk`, `maintenance`, `stock`, `helpdesk_repair`, `repair`

#### `repair_portal_ivess`
Portal web para seguimiento de órdenes de reparación de equipos Frío/Calor. Permite a usuarios del portal ver la tabla de órdenes y avanzar/revertir etapas desde la vista web.

- **Modelos propios**: ninguno
- **Depends**: `portal`, `quality_control_custom`

### Area: Control de calidad y reparaciones

#### `quality_control_custom`
Extiende Control de Calidad con creación automática de órdenes de reparación ante fallos, tipificación de productos (Frío/Calor vs otros) y pipeline secuencial de etapas para el taller.

- **Modelos propios**: `repair.order.stage.log` (historial de cambios de etapa)
- **Modelos extendidos**: `repair.order`, `quality.check`, `quality.point`, `product.template`, `res.company`
- **Depends**: `base`, `repair`, `quality_control`, `quality_repair`, `stock`, `barcodes`
- **Wizards**: `repair.order.advance.stage.wizard`, `repair.order.revert.stage.wizard`, `repair.order.wizard.stage` (hereda `quality.check.wizard`)
- **Nota técnica**: define `FRIO_CALOR_STAGES` con pipeline propio (incluye etapa `pintura` opcional según tipo de producto); usa escáner de código de barras custom en el frontend

### Area: Integración middleware

#### `ivess_webservice`
Expone métodos `@api.model` via External JSON-2 API de Odoo para el middleware propio de Ivess. Centraliza la creación de tickets desde el middleware y la notificación de Odoo hacia el middleware.

- **Modelos propios**: `ivess.helpdesk.intake` (creación de tickets desde middleware via patente de equipo), `ivess.fiscal.position.report`, `ivess.perception.report`, `ivess.no.purchase.reason.report`, `ivess.replacement.reason.report`, `ivess.container.loan.report`, `ivess.customer.category`
- **Modelos extendidos**: ninguno
- **Depends**: `base`, `l10n_ar_eynes`, `helpdesk_maint_custom`

### Area: Proveedores y partners

#### `partner_vendor_custom`
Validación de proveedores: CBU/CVU obligatorio, email obligatorio, restricción de posición fiscal.

- **Modelos propios**: ninguno
- **Modelos extendidos**: `res.partner`
- **Depends**: `base`, `account`, `purchase`

#### `validated_partner_custom`
Flujo de validación de partners con estados y restricción de uso en facturas/compras.

- **Modelos propios**: ninguno
- **Modelos extendidos**: `res.partner`, `account.move`, `purchase.order`
- **Depends**: `base`, `account`, `purchase`

### Area: Manufactura

#### `mrp_custom_ivess` *(src/private/)*
Personalización de manufactura: usa `standard_price` en lugar de `cost_share` para el cálculo de costos de subproductos.

- **Modelos propios**: ninguno
- **Modelos extendidos**: `mrp.production`, `product.template`
- **Depends**: `product`, `mrp`, `mrp_account`

## Repos externos usados

### OCA

| Repo | Módulos disponibles (todos activados con `*`) |
|---|---|
| `OCA/reporting-engine` | `base_comment_template`, `bi_sql_editor`, `pdf_xml_attachment`, `report_context`, `report_csv`, `report_partner_address`, `report_py3o`, `report_qweb_element_page_visibility`, `report_qweb_field_option`, `report_qweb_parameter`, `report_wkhtmltopdf_param`, `report_xlsx`, `report_xlsx_helper`, `report_xml` |
| `OCA/server-tools` | `auditlog`, `base_cron_exclusion`, `base_exception`, `base_partition`, `base_technical_user`, `base_time_window`, `base_view_inheritance_extension`, `bus_alt_connection`, `database_cleanup`, `field_vector`, `iap_alternative_provider`, `module_auto_update`, `module_change_auto_install`, `onchange_helper` |
| `OCA/server-ux` | `date_range`, `multi_step_wizard` (fork `fvkugit/server-ux`, rama `19.0-mig-multi_step_wizard`) |
| `OCA/web` | `web_dialog_size`, `web_environment_ribbon`, `web_favicon`, `web_ir_actions_act_window_message`, `web_notify`, `web_refresher`, `web_remember_tree_column_width`, `web_responsive`, `web_search_with_and` (fork `adhoc-dev/web`, rama `19.0-mig-web_notify`) |

### Otros

| Repo | Notas |
|---|---|
| `odooapps` (Odoo Mates) | `accounting_pdf_reports`, `om_account_accountant`, `om_account_asset`, `om_account_budget`, `om_account_daily_reports`, `om_account_followup`, `om_data_remove`, `om_fiscal_year`, `om_hr_payroll`, `om_hr_payroll_account`, `om_recurring_payments` |
| `otros/month_year_widget` | Widget de selección mes/año (repo interno Eynes) |
| `otros/popup_messages` | Mensajes popup configurables (repo interno Eynes) |

### Dentro del repo `modules` (eynes/ivess — GitHub + GitLab mirror)

Además de los módulos propios Eynes, el repo incluye módulos copiados/portados:
- `auth_admin_passkey` (OCA/server-auth — permite al admin autenticarse como cualquier usuario)
- `bi_crm_claim` (Odoo Mates — gestión de reclamos CRM)
- `stock_analytic` (OCA/account-analytic — distribución analítica en movimientos de stock)
- `stock_request` (OCA/stock-logistics-request — solicitudes internas de stock)
- `stock_request_analytic` (OCA/stock-logistics-warehouse — analítica en solicitudes de stock)

## Características del proyecto

- **Primer entorno productivo Eynes en Odoo 19** — junto a `rym19`; `l10n-v19-testing` es el entorno de pruebas compartido
- **Integración middleware bidireccional**: Odoo expone endpoints JSON-2 para que el middleware propio de Ivess cree tickets y consulte reportes (posiciones fiscales, percepciones, contenedores, razones de no compra)
- **Pipeline Frío/Calor**: flujo de etapas secuenciales con barcode scanner, wizards de avance/retroceso y portal web para seguimiento externo de reparaciones
- **Forks de OCA**: `server-ux` y `web` usan forks (no ramas oficiales OCA) en proceso de migración a 19.0
- **Módulos OCA embebidos en el repo `modules`**: `stock_request`, `stock_analytic`, `stock_request_analytic` y `auth_admin_passkey` están copiados directamente en el repo del cliente, no tomados via `repos.yaml`
- **Odooapps (Odoo Mates)**: suite de módulos de contabilidad y RRHH, activados todos (`*`)
- **l10n_ar_eynes**: localización argentina completa (rama 19.0)
- **Imagen**: `registry.eynes.com.ar/ivess/ivess19:master-latest`
- **DB prod**: `ivess19-19-master-prod-prod`

## Ver también

- [[Odoo/Odoo 19 - Referencia|Odoo 19 — Referencia]]
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/rym19|rym19]] — otro proyecto en Odoo 19.0
- [[Proyectos/l10n-v19-testing|l10n-v19-testing]] — entorno de pruebas para ivess19 y rym19
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
