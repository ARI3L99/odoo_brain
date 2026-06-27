# Rafaela Ventas

> Rama de ventas y logística de [[Proyectos/rafaela12|rafaela12]]. Comparte la base de módulos del grupo Rafaela Alimentos pero corre en un entorno separado con imagen y backup propios.

## Stack

| Campo | Valor |
|---|---|
| Odoo | **12.0** |
| Postgres | **13** (imagen `ghcr.io/tecnativa/postgres-autoconf:13-alpine`) |
| Enterprise | ❌ |
| Doodba | template **v4.1.0** |
| Imagen Docker | `eynes/rafaela12:ventas-latest` |
| Path | `/home/ari3l/eynes/rafaela-ventas/rafaela12-ventas/` |
| Backup S3 | ✅ (`e2-production/rafaela12.ventas/`) |
| Pentaho | ✅ (servicio `pentaho` en Docker Compose) |
| Testing E2E | Playwright v1.58.2 |

## Dominio de negocio

Rafaela Alimentos — industria frigorífica / procesamiento y distribución de carnes. Este entorno concentra la operación comercial y logística: gestión de ventas con listas de precios, zonas comerciales y representantes, liquidación logística de rutas de reparto, certificados sanitarios SENASA (WSIGCER), emisión de comprobantes electrónicos (WSFE/CAEA AFIP), notas de crédito con flujo de calidad, segunda unidad de medida para productos cárnicos, e integración con el sistema legado Mariela.

## Módulos propios

### Ventas y precios

#### `rafalim_sale_custom`
Núcleo del módulo de ventas. Gestiona listas de precios con aprobación, descuentos por producto/rubro/tipo, pedidos con estados extendidos (pausas, revisiones), facturación masiva desde remitos, comisiones, informes en XLSX.

- **Modelos propios**: `credit.credit`, `credit.lines`, `product.heading`, `product.brands`, `product.discounts`, `product.global.discounts.line`, `product.type.discounts.line`, `product.product.discounts.line`, `product.heading.discounts.line`, `sale.order.pause.reason`, `res.partner.account.type.config`, `limit.amount`, `sale.matrix.costs`, `ir.config.sales`, `ir.config.tolerance.period`, `official.facilities`, `pos.ar`
- **Modelos extendidos**: `product.pricelist`, `account.invoice`, `account.invoice.line`, `sale.order`, `stock.move.line`, `customer.purchase.order`, `resource.calendar.leaves`
- **Depends clave**: `logistic_transport`, `rafalim_commercial_zones`, `rafalim_pricelist`, `rafalim_trade_agreement_prevision`, `rafalim_agreement_no_returns`, `rafalim_stock_custom`, `l10n_ar_wsfe`, `sale_commission`, `queue_job`
- **Wizards**: `update.price.list`, `matrix.warning.wizard`, `send.invoice.mails.wizard`, cambio de estado de pedido, corte de productos, importación de lista de precios, informes de equipos de ventas, etc.

#### `rafalim_commercial_zones`
Define zonas comerciales y representantes zonales para la gestión de equipos de venta.

- **Modelos propios**: `commercial.zones`, `representative.zones`
- **Depends**: `sale_team_config`

#### `rafalim_second_uom`
Segunda unidad de medida en productos (típicamente kg + unidad para carnes). Extiende inventario, movimientos de stock, facturas y notas de crédito.

- **Modelos propios**: `rafa.stock.quant`, override de `stock.inventory`
- **Modelos extendidos**: `product.template`, `product.product`, `stock.picking`, `stock.picking.type`, `stock.rule`, `credit.note.order.line`, `stock.return.picking`, `cancel.picking.done`
- **Depends**: `rafalim_sale_custom`, `l10n_ar_delivery_cot`, `rafalim_credit_custom`, `rafalim_twins_server`, `rafalim_stock_custom`

### Créditos y notas de crédito

#### `rafalim_credit_custom`
Flujo completo de notas de crédito por devoluciones, calidad y conceptos varios. Incluye gestión de percepciones propias y flujo de aprobación.

- **Modelos propios**: `credit.note.order`, `credit.note.order.line`, `credit.note.order.line.mixin`, `credit.note.order.concept.line`, `credit.note.order.tax.line`, `credit.note.concept`, `credit.note.concept.group`, `credit.note.warning.wizard`, `credit.note.order.tax.view`, `credit.note.order.discount.view`, `quality.perceived.problem`, `perception.tax.line`, `perception.perception`
- **Modelos extendidos**: `res.partner`, `account.invoice`, `account.invoice.line`, `account.invoice.refund`, `stock.warehouse`, `stock.move`
- **Depends**: `logistic_transport`, `rafalim_commercial_zones`, `l10n_ar_wsfe`, `l10n_ar_perceptions_basic`
- **Wizards**: `add.invoice.lines`, `add.invoice.lines.line`

#### `rafalim_credit_order_stock`
Gestiona el movimiento de stock generado por órdenes de nota de crédito (devoluciones físicas).

- **Modelos extendidos**: `sale.order`, `sale.order.line`, `credit.note.order`, `credit.note.order.line`
- **Wizards**: `transfer.return.report.wizard`, `generate.discard.wizard`, `load.return.report.wizard`

### Logística y transporte

#### `logistic_transport`
Módulo central de logística. Gestiona rutas de reparto, liquidaciones logísticas, micrologísticas, flota de camiones y remolques, tarifas por kg/zona, sellos de seguridad, planificación de entregas, balanza de camiones.

- **Modelos propios (principales)**:
  - Rutas: `delivery.route`, `delivery.route.line`, `delivery.route.download.point`, `delivery.route.extra.amount`, `delivery.egress.tolerance`, `delivery.description`, `delivery.weight.line`
  - Conductores: `delivery.driver`, `delivery.driver.insurance`, `delivery.driver.insurance.line`
  - Sellos: `logistic.seal`, `security.logistic.seal`
  - Liquidaciones: `logistic.settlement`, `logistic.settlement.line`, `logistic.settlement.patch.line`, `logistic.settlement.picking.line`, `logistic.settlement.route.line`, `micrologistic.settlement`, `micrologistic.settlement.line`
  - Micrologística: `micrologistic.group`, `micrologistic.rate.line`, `micrologistic.credit.lines`, `micrologistic.exception.line`, `micrologistic.aforo.partner`
  - Flota: `truck.truck`, `truck.trailer`, `truck.scale.entry`, `hired.trucks`, `planned.trucks`
  - Zonas: `geographic.zone`, `logistic.zone`, `sub.region`, `res.city.rate.kg`, `exception.zone`
  - Socios: `partner.logistic.exception`, `partner.micrologistic.exception`, `res.partner.rate.kg`, `res.partner.kg.city`
  - Otros: `rate.chart`, `rate.chart.line`, `logistic.plan`, `warehouse.combination`, `logistic.config.settings`
- **Modelos extendidos**: `stock.picking`, `ir.sequence`, `ir.actions.actions`, `cancel.picking.done`
- **Depends**: `external_commerce_ar`, `product_rafalim`, `rafalim_groups_management`, `rafalim_migration_misc`, `l10n_ar_stock_picking_number`, `sale`, `stock`, `snailmail`, `report_xlsx`

#### `logistic_transport_package`
Extensión de logística para manejo de bultos y packaging en rutas de entrega.

- **Depends**: `logistic_transport`, `product_packaging_type`, `rafalim_groups_management`

#### `logistic_tree_picking`
Visualización en árbol de remitos dentro del flujo logístico.

#### `logistic_sanitary_certificate`
Certificados sanitarios SENASA para movimientos de productos cárnicos. Integra con el WS SIGCER.

- **Modelos propios**: `official.estrablishment`, `cert.sanitary.exception`
- **Modelos extendidos**: `product.template`, `stock.warehouse`, `security.logistic.seal`, `delivery.route.line`, `delivery.route` (con mixins `wssigcer.mixin`, `concurrency.check.mixin`, `record.lock.mixin`), `res.city`
- **Depends**: `logistic_transport`, `l10n_ar_wssigcer`, `rafalim_odoo_pick`, `rafalim_twins_server`, `concurrency_check`
- **Wizards**: `register.move.control.wizard`

### Facturación y reportes

#### `rafalim_invoice_qweb`
Migración de reportes Jasper a QWeb. Incluye remito cárnico, informe de stock disponible, informe gerencial de solicitado vs. facturado (XLSX via queue job).

- **Modelos extendidos**: `account.invoice`, `sale.order`
- **Depends**: `l10n_ar_stock_picking_meat`, `logistic_transport`, `l10n_ar_point_of_sale`
- **Wizards**: `available.stock.wizard`, `management.stock.wizard`
- **Reports**: remito cárnico (QWeb), stock disponible, gerencial XLSX

#### `rafalim_stock_balance_report`
Informe de saldo de stock a fecha, por ubicación y tipo de producto. Disponible en QWeb y XLSX.

- **Modelos propios**: `stock.balance.report`, `stock.balance.report.wizard`, `stock.balance.date.report.wizard`
- **Depends**: `stock`

#### `rafalim_stock_custom`
Personalización de stock: tarjeta de stock, importación de PPP, recálculo de PPP, informe de líneas de movimiento, ajustes contables de períodos, EPP.

- **Modelos extendidos**: `account.move`, `account.move.line`, `account.account`, `hr.job`, `stock.immediate.transfer`, `stock.card.report.wizard`, `stock.backorder.confirmation`
- **Depends**: `stock`, `account`, `purchase_approval`, `rafaela_rrhh_custom`, `stock_card_report`, `stock_inventory_valuation_report`, `stock_picking_report_summary`, `base_period`
- **Wizards**: `remake.ppp.wiz`, `import.ppp`, `stock.move.line.report.wizard`

### Integración Mariela

#### `rafalim_mariela_integration`
Integración con el sistema legado Mariela (ERP propio del cliente). Replica socios, facturas y eventos. Gestiona cancelaciones originadas en Mariela.

- **Modelos propios**: `mariela.mixin`, `ags.events`, `mariela.cancellations`, `mariela.cancellation.types`
- **Modelos extendidos**: `res.partner` (con `mariela.mixin`), `account.invoice` (con `mariela.mixin`)
- **Depends**: `rafalim_commercial_bonus`, `l10n_ar_wsfe_caea`, `rafalim_credit_custom`, `rafalim_credit_order_stock`
- **Wizards**: `mariela.cancellation.wizard`, `mariela.confirm.cancel.wizard`
- **Hook**: `post_init_hook` para crear relaciones iniciales

### Localización Argentina (ramas específicas ventas)

#### `l10n_ar_wssigcer` (rama `12.0-ventas`)
Mixin base para comunicación con SENASA vía WS SIGCER (certificados sanitarios de tránsito de hacienda).

- **Modelos propios**: `wssigcer.mixin`
- **Modelos extendidos**: `res.config.settings`
- **Depends**: `stock`

## Repos externos usados

| Repo | Módulos instalados |
|---|---|
| `localization/l10n-argentina` (rama `12.0-rafaela-production`) | `*` — localización AR Eynes completa |
| `aconcagua/l10n_ar_stock_picking_meat` (rama `12.0-ventas`) | `l10n_ar_stock_picking_meat` |
| `aconcagua/l10n_ar_stock_picking_meat_report` | `l10n_ar_stock_picking_meat_report` |
| `aconcagua/l10n_ar_invoice_currency` | `l10n_ar_invoice_currency` |
| `aconcagua/l10n_ar_libro_iva_digital` | `l10n_ar_libro_iva_digital` |
| `aconcagua/hr_payroll_base_config` (rama `12.0-rafaela`) | `hr_payroll_base_config` |
| `l10n_ar/l10n_ar_wssigcer` (rama `12.0-ventas`) | `l10n_ar_wssigcer` |
| `rafaela-alimentos/*` | `*` — todos los módulos del cliente |
| `rafaela-alimentos/generics` | `*` |
| `external-commerce/external_commerce_ar` | `external_commerce_ar` |
| `gbertolani/l10n_ar_delivery_cot` (rama `T11596`) | `l10n_ar_delivery_cot` |
| `argensun/partner_crud` | `partner_crud` |
| `hr/hr_base_custom` (rama `12.0-rafaela`) | `hr_base_custom` |
| `hr/hr_holidays_extend` | `hr_holidays_extend` |
| `hr/hr_holidays_holidays` | `hr_holidays_holidays` |
| `hr/hr_payslip_improvements` (rama `12.0-rafaela`) | `hr_payslip_improvements` |
| `muk-it/muk_base` | `muk_fields_file` |
| `muk-it/muk_dms` | `muk_dms_actions`, `muk_dms_access`, `muk_dms_file` |
| `muk-it/muk_web` | `muk_web_client`, `muk_web_preview`, `muk_web_client_refresh` |
| `akretion/odoo-usability` | `sale_purchase_no_product_template_menu`, `pos_no_product_template_menu` |
| `OCA/account-invoicing` | 50+ módulos (billing, triple discount, tier validation, stock picking invoicing…) |
| `OCA/account-financial-reporting` | `*` |
| `OCA/account-financial-tools` | `*` |
| `OCA/account-budgeting` | `*` |
| `OCA/commission` | `*` |
| `OCA/connector` | `*` |
| `OCA/crm` | `*` |
| `OCA/hr` | `*` |
| `OCA/maintenance` | `*` |
| `OCA/product-attribute` | `*` |
| `OCA/project` + `OCA/project-reporting` | `*` |
| `OCA/purchase-workflow` + `OCA/purchase-reporting` | `*` |
| `OCA/queue` | `*` — queue jobs |
| `OCA/reporting-engine` | `bi_sql_editor`, `kpi_dashboard`, `report_py3o`, `report_xlsx`, `report_csv`, etc. |
| `OCA/report-print-send` | `*` |
| `OCA/server-tools` + `OCA/server-ux` + `OCA/server-auth` | `*` |
| `OCA/social` | `*` |
| `OCA/stock-logistics-reporting` + `OCA/stock-logistics-warehouse` + `OCA/stock-logistics-workflow` | `*` |
| `OCA/web` | `*` |
| `OCA/manufacture` | `quality_control`, `quality_control_stock` |
| `otros/pentaho_reports` | `pentaho_reports` |
| `otros/import_export_base` + `otros/inventory_import` | `*` |
| `otros/l10n_ar_lsd` (rama `12.0-rafaela`) | `l10n_ar_lsd` |
| `otros/l10n_ar_wsfe_caea` | `l10n_ar_wsfe_caea` |
| `otros/customer_purchase_order` | `customer_purchase_order` |
| `otros/concurrency_check` | `concurrency_check` |
| `sapel/rafalim_work_acceptance_extension` | `rafalim_work_acceptance_extension` |
| `sapel/activity_unique_document` + `sapel/display_import_button` | `*` |
| `web/web_dot_by_comma` + `web/web_notebook_state` + `web/web_tree_keyboard_move` + `web/web_tree_multi_select` | `*` |

## Características del proyecto

- **Entorno separado de rafaela12**: misma codebase de módulos pero imagen Docker y base de datos independientes (`eynes/rafaela12:ventas-latest`). Los repos de módulos específicos de este entorno usan rama `12.0-ventas`.
- **Doodba v4.1.0**: scaffolding Tecnativa, CI en `gitlab.e-mips.com.ar/rafaela-alimentos/rafaela12`.
- **Backup S3**: duplicity hacia `e2-production/rafaela12.ventas/`.
- **Pentaho Reports**: servicio adicional para reportes BI pesados ejecutados fuera de Odoo.
- **Playwright E2E**: suite de tests automatizados de interfaz en TypeScript (`tests/playwright.config.ts`), perfil opcional en Docker Compose.
- **Integración Mariela**: sincronización con sistema legado del cliente vía `rafalim_mariela_integration` + `mariela_custom`. Incluye manejo de cancelaciones originadas en Mariela.
- **WSFE / CAEA AFIP**: factura electrónica incluida la modalidad CAEA para contingencias de caída del WS.
- **WSIGCER SENASA**: certificados sanitarios de tránsito para productos cárnicos, integrado en el flujo de rutas logísticas (`logistic_sanitary_certificate`).
- **Segunda UoM**: tratamiento de productos con doble unidad de medida (unidad + kg) en toda la cadena venta → stock → factura → nota de crédito (`rafalim_second_uom`).
- **Queue Jobs (OCA)**: procesamiento asíncrono para facturación masiva, informes gerenciales XLSX y envío de mails.
- **Puerto producción**: `0.0.0.0:9069:8069` (Odoo) y `9072:8072` (longpolling), 2 workers, 1 cron thread.

## Ver también

- [[Proyectos/rafaela12|rafaela12]] — entorno principal (misma base de módulos)
- [[Proyectos/serivet|serivet]] — otro proyecto del grupo Rafaela Alimentos
- [[Proyectos/macro17|macro17]] — comparte módulos del repo `rafaela-alimentos`
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — localización AR base usada
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Odoo/Odoo 12 - Referencia|Odoo 12 — Referencia]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
