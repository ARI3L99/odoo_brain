# Rafaela Alimentos — rafaela12

> Proyecto legacy complejo. Grupo empresario Rafaela Alimentos (rubro alimentos/distribución/frigorífico). Gran volumen de módulos custom propios organizados bajo el grupo `rafaela-alimentos`. Gestión integral: ventas, logística, ganadería, pagos, RRHH y localización AR.

## Stack

| | |
|---|---|
| Odoo | **12.0** |
| Postgres | **13** |
| Enterprise | ❌ |
| Doodba | v4.1.0 |
| Path | `/home/ari3l/eynes/rafaela12/` |
| Backup S3 | `boto3+s3://e2-production/doodba/rafaela12/` (comentado en prod.yaml) |
| Gitlab | `https://gitlab.e-mips.com.ar/rafaela-alimentos/rafaela12` |
| Memory | SOFT 4GB / HARD 4GB |

## Dominio de negocio

Rafaela Alimentos es un grupo empresario del rubro **alimentos — frigorífico / distribución de carnes**. El flujo principal en Odoo cubre:

- Ventas con listas de precios, descuentos, zonas comerciales y acuerdos comerciales
- Logística de distribución propia (rutas, choferes, puntos de descarga, remitos cárnicos)
- Gestión de hacienda (feedlot/campo, romaneos, liquidaciones WSLSP)
- Pagos y cobros con sistema propio integrado a localización AR (cheques, órdenes de pago, CAEA)
- RRHH con payroll local (LSD, liquidaciones)
- Integración con sistema legado propio ("Twins") y con sistema externo "Mariela" (AGS)
- Comercio exterior AR (`external_commerce_ar`)
- Integración con Pentaho Reports Server para reportes complejos

## Módulos propios

### Productos y precios

**`product_rafalim`** — Base de productos Rafaela. Define marcas (`product.brand`), tipos de producto (`product.type`) y depósitos por usuario (`res.users.deposit`). Agrega campos de marca y tipo en toda la ficha de producto. Depende de `product_packaging_type`.

**`rafalim_pricelist`** — Listas de precios custom. Modelos: `res.partner.pricelist.line`. Extiende `res.partner` con líneas de precio personalizadas por cliente.

**`rafalim_second_uom`** — Segunda unidad de medida (ej. kg vs unidades en productos cárnicos). Modelos propios: `rafa.stock.quant`. Extiende `stock.inventory`. Integra con COT y picking number.

### Ventas y CRM

**`rafalim_sale_custom`** — Módulo central de ventas. Volumen muy alto de modelos propios:
- `commercial.zones`, `pos.ar`, `product.cutout` / `product.cutout.line` / `product.cutout.list`, `product.discounts`, `product.heading`, `product.pricelist.line`, `sale.order.matrix` / `sale.order.matrix.line`, `sale.order.pause.reason`, `sale.order.state`, `order.board`, `credit.credit` / `credit.lines`, `ir.config.sales`, `ir.config.tolerance.period`, `limit.amount`, `official.facilities`
- Wizards: `confirmed.to.sale.wizard`, `consolidated.saleorder.wizard`, `create.invoices.from.pickings.wizard`, `discount.report.wizard`, `paused.to.cancel.wizard`, `paused.to.confirmed.wizard`, `requested.invoiced.wizard`, `show.cutout.wizard`, `voucher.list.wizard`, `send.invoice.mails.wizard` y más
- Reportes xlsx: descuentos aplicados, listas de precios, equipos de venta, cortes

**`rafalim_crm_lead`** — CRM ampliado. Modelos: `rp.crm.lead`, `rp.crm.lead.perception`, `crm.customer.accounts`, `crm.customer.classification`, `crm.customer.group`, `commercial.references`, `res.associate`, `sub.crm.team`. Integra con WSAPOC para alta de cuentas (PDF de alta de cuenta), zonas, comisiones.

**`rafalim_commercial_zones`** — Zonas comerciales. Modelos: `commercial.zones`, `representative.zones`.

**`rafalim_commercial_bonus`** — Bonificaciones comerciales. Modelos: `commercial.bonus.percentage`. Extiende `account.invoice.line`, `account.invoice.tax`, `res.partner`.

**`rafalim_crm_sale_custom`** — Customizaciones CRM/Ventas adicionales. Modelos: `res.partner.company.type`.

**`sale_team_config`** — Configuración de equipos de venta. Modelos: `sub.managements`. Depende de `rafalim_groups_management`.

**`rafalim_groups_management`** — Gestión de grupos de usuarios y puntos de venta. Extiende `res.users`. Integra con WSFE y WSFE-CAEA.

**`product_discount_reports`** — Reportes de descuentos por producto. Depende de `rafalim_sale_custom`, `web_pivot_computed_measure`.

**`rafalim_massive_invoice`** — Facturación masiva desde pickings. Modelo: `massive.invoicing.queue.job`. Usa `queue_job`.

### Logística

**`logistic_transport`** — Módulo core de logística de distribución. El más complejo del proyecto. Modelos propios destacados:
- Rutas: `delivery.route`, `delivery.route.line`, `delivery.route.download.point`, `delivery.route.extra.amount`, `delivery.route.grouped.kilos.line`
- Choferes: `delivery.driver`, `delivery.driver.insurance`, `delivery.driver.insurance.line`
- Zonas/tarifas: `geographic.zone`, `logistic.zone`, `rate.chart`, `rate.chart.line`, `res.city.rate.kg`, `res.partner.kg.city`, `res.partner.rate.kg`
- Micro-logística: `micrologistic.settlement`, `micrologistic.aforo`, `micrologistic.rate.line`, `micrologistic.group` y líneas asociadas
- Liquidaciones: `logistic.settlement`, `logistic.settlement.line`, `logistic.settlement.route.line`
- Otros: `truck.truck`, `truck.trailer`, `hired.trucks`, `planned.trucks`, `logistic.plan`, `logistic.seal`, `logistic.config.settings`, `warehouse.combination`, `official.establishment`, `sub.region`
- Wizards: `add.pickings.to.delivery.route`, `wizard.settle.route`, `wizard.change.download.point`, `wizard.change.micrologistic`, `wizard.send.route`, `wizard.set.returned.pallets` y más
- Reportes PDF/XLSX: remito, ruta, pickings, tags ZPL

**`logistic_transport_package`** — Paquetes en rutas. Modelo: `delivery.route.package`. Integra con `product_packaging_type`.

**`logistic_tree_picking`** — Vista árbol de pickings para logística.

**`logistic_sanitary_certificate`** — Certificados sanitarios (SIGCER/SENASA). Genera ZIPs para presentación. Modelos: `cert.sanitary.*` (exception, general.rule, group, type.rule, move.aux).

**`rafalim_twins_server`** — Servidor "Twins" (sistema legado). Modelos: `twins.server`, `twins.server.tag`, `product.twins.code`, `stock.move.twins.data`. Mapeo de códigos de producto entre sistemas.

**`rafalim_interplant_transfer`** — Transferencias entre plantas. Modelo: `interplant.transfer`. Ajusta inventario y contabilidad entre plantas. (2024)

**`rafalim_odoo_pick`** — App mobile picking. Modelo: `odoo.pick.app`.

### Acuerdos comerciales y crédito

**`rafalim_trade_agreement_prevision`** — Acuerdos comerciales con previsiones (notas de crédito diferidas). Modelos: `trade.agreement`, `trade.agreement.concept`, `trade.agreement.heading`, `trade.agreement.product`, `trade.agreement.product.scale`, `trade.agreement.product.weight.scale`, `trade.agreement.scale`, `trade.agreement.type`, `trade.agreement.config`, `prevision`, `prevision.movement`.

**`rafalim_agreement_no_returns`** — Flag "sin devoluciones" en acuerdos. Depende de `rafalim_trade_agreement_prevision`.

**`rafalim_credit_custom`** — Crédito de cliente customizado. Modelos: `credit.note.order`, `credit.note.order.line`, `credit.note.order.concept.line`, `credit.note.order.tax.line`, `credit.note.concept`, `credit.note.concept.group`, `credit.note.order.refund`, `perception.perception`, `quality.perceived.problem`. Extiende `res.partner`, `stock.move`, `stock.warehouse`.

**`rafalim_credit_order_stock`** — Gestión de devoluciones con stock. Modelos: `customer.return.report`, `load.return.report.line`, `load.return.report.wizard`, `generate.discard.wizard`, `transfer.return.report.wizard`.

**`rafalim_commission_custom`** — Comisiones de ventas custom. Usa `OCA/commission`. Modelos: agentes de descuento por liquidación.

**`rafalim_ranch_commission`** — Comisiones de hacienda. Modelos: `ranch.commission.settlement`, `ranch.commision.list.report.wizard`, `ranch.settlement.wizard`.

### Cobros y pagos

**`rafalim_payment_system`** — Sistema central de pagos y cobros. Modelos: `payment.system`, `payment.system.term`, `invoice.payment.system.term`, `purchase.payment.system.term`, `advance.payment.line`, `account.advance.payment`, `advance.payment.system.term`, `partner.payment.system`, `partner.payment.method`, `payment.limit.dates`, `payment.proposal`, `payment.proposal.line`, `payment.proposal.payment.method`, `payment.proposal.supplier.move.line.rel`, `bank.branch.office`, `payment.order.validation`, `payment.term.dates`.

**`rafalim_receipt_custom`** — Recibos y cobros ampliados. Modelos: `collection.notice`, `billing.notice`, `counterfoil`, `counterfoil.line`, `account.deposit.slip.check`, `account.payment.order.ir0`, `account.third.check` (extendido), `early.payment.line`, `expense.accounting`, `expense.concept`, `expense.expense`, `internal.claim`, `internal.claim.group`, `internal.claim.type`, `negotiation.taken`, `negotiation.accounting`, `receipt.summary`, `sale.refunds`, y líneas de summary (bank, cash, check, deposit, retention).

**`rafalim_payment_custom`** — Extensiones de pago. Modelos: `budget.lines.analytic.tag`, `crossovered.budget.currency.rate`, `payment.method.order`, `payment.method.order.from.invoice`.

**`rafalim_payment_proposal`** — Propuestas de pago a proveedores. Modelos: `payment.proposal` (extendido), `payment.proposal.edited.line`, `payment.proposal.invoice.line`, `payment.proposal.move.line.transfer.amount.rel`, `supplier.cycle.line`, `supplier.proposal.wiz`, `remove.supplier.from.proposal.wiz`, `report.invoices.wiz`.

**`rafalim_payment_file`** — Archivos de pago bancarios. Modelos: `account.payment.files`, `account.payment.files.line`, `echeq.import`.

**`account_awaiting_bank_transfer`** — Transferencias bancarias en espera. Modelos: `account.awaiting.bank.transfer`, `awaiting.transfer.validation`.

### Hacienda (Cattle Ranch)

**`rafalim_cattle_ranch`** — Gestión de hacienda / feedlot. Modelos destacados: `ranch.purchase.data`, `ranch.purchase.romaneo`, `ranch.purchase.romaneo.line`, `ranch.purchase.romaneo.line.portion`, `ranch.purchase.planification`, `ranch.purchase.planification.line`, `ranch.classification`, `ranch.typification`, `ranch.breed`, `ranch.species`, `ranch.expenses.type`, `ranch.expenses.line`, `ranch.destination`, `ranch.grouping.code`, `ranch.supplier.legacy`, `cattle.chore.storage`, `slaughtering.establishment`, `res.partner.renspa`, `summary.line.code.rule`. Reportes Pentaho y XLSX.

**`rafalim_cattle_account`** — Facturación de hacienda. Integra con WSFE y WSLSP. Wizards: `ranch.cn.dn.invoice.wizard` para notas de crédito/débito de hacienda.

**`l10n_ar_wslsp`** — Web Service LSP (Liquidación de Servicios y Productos) AFIP. Modelos de configuración y códigos WSLSP: breed, category, cut, expenses, liquidation_type, motive, operation, participant_character, province, tax, voucher_type.

**`rafalim_load_romaneo`** — Carga de romaneos desde archivo. Modelos: `romaneo.csv.importer.header`, `romaneo.csv.importer.detail`, `romaneo.csv.importer.wizard`, `load.pork.romaneo`, `load.romaneo.from.twins`, `match.states.table`, `romaneo.twins.id`.

**`rafalim_payment_system_cattle_ranch`** — Sistema de pagos específico para hacienda. Modelos: `ranch.payment.system.term`, `ranch.purchase.data.invoice.wizard`. Extiende `ranch.purchase.data` y `account.invoice`.

**`rafalim_ranch_commission`** — Comisiones de hacienda. Ver sección Acuerdos.

### Stock e inventario

**`rafalim_stock_custom`** — Stock customizado. Extiende picking, inventarios y movimientos. Integra con `stock_card_report`, `stock_inventory_valuation_report` y otros OCA de stock.

**`rafalim_stock_adjustment`** — Ajuste de stock. Modelos: `stock.adjustment.sheet`, `stock.adjustment.line`.

**`rafalim_stock_balance_report`** — Reporte de balance de stock. Modelos: `stock.balance.report`, `stock.balance.report.wizard`, `stock.balance.date.report.wizard`. Reportes PDF y XLSX.

**`rafalim_balance_sheet_import`** — Importación de balance de stock. Depende de `rafalim_stock_custom`.

**`logistic_tree_picking`** — Vista árbol de pickings. Ver sección Logística.

### RRHH y Payroll

**`rafaela_rrhh_custom`** — RRHH custom Rafaela. Modelos: `hr.industrial`, `hr.payslip.group`, `hr.rule.class`, `hr.rule.ep`, `hr.salary.rule.account`, `account.export.txt.config`, `account.line.export`, `account.txt.wizard` (para exportación de liquidaciones).

**`purchase_approval`** — Aprobación de compras con niveles jerárquicos. Extiende `purchase.order`, `res.partner`. Integra con RR.HH., logística y puntos de reorden OCA.

### Presupuesto y contabilidad

**`rafalim_budget_custom`** — Presupuesto custom. Modelos: `budget.lines.analytic.tag`, `crossovered.budget.currency.rate`, `payment.method.order`. Depende de `account_budget_oca`.

**`rafalim_invoice_qweb`** — Reportes QWeb de factura. Modelos: `available.stock.wizard`, `management.stock.wizard`, `management.stock.queue.job`. Reportes: remito cárnico, stock disponible, gerencial XLSX.

**`rafalim_miscellaneous`** — Pequeñas customizaciones contables. Extiende `account_financial_report`.

**`crm_claim_extended`** — Reclamos CRM extendidos. Modelo: `claim.relation.various`. Vincula reclamos con facturas, pedidos y cheques.

### Integración con sistemas externos

**`rafalim_legacy_connector`** — Conector con sistema legado Rafaela (via `OCA/connector`). Sincroniza pedidos (`legacy.pedidosh`), remitos (`legacy.remitosh`), líneas de pedido masivo. Usa backend adapter + record importer pattern.

**`rafalim_mariela_integration`** — Integración con sistema externo "Mariela" (AGS). Replica datos desde rafaela-prod hacia Mariela. Modelos: `ags.events`, `mariela.mixin`, `mariela.cancellations`, `mariela.cancellation.types`.

**`rafalim_partner_crud`** — Alta/modificación de clientes y proveedores con workflow de aprobación. Modelos: `partner.conf`, `partner.field.change.reason.wizard`, `base.patch`, `rpc.supplier.geographic.location`, `rpc.supplier.nature`, `rpc.supplier.type`, `suss.condition`, `create.supplier.wizard`.

**`external_commerce_ar`** — Comercio exterior AR. Modelos: `currency.settlement`, `export.tracking`, `prefinancing`, `bank.notification`, `external.sale.vapor`, `wizard.ext.comm.notify.payment`.

**`rafalim_twins_server`** — Integración con servidor Twins (legado). Ver sección Logística.

### Documentos

**`rafalim_document_custom`** — Gestión documental con MUK DMS. Modelos: `muk_dms.file` (extendido), `annual.review.wizard`, `to.correct.wizard`.

**`muk_dms_version`** — Versionado de archivos DMS.

### Localización AR específica

**`l10n_ar_sircar`** — Reporte SIRCAR (retenciones). Modelo: `create.sircar.files` (wizard). Depende de `l10n_ar_perceptions_basic`, `l10n_ar_perceptions`.

**`l10n_ar_iibb_tucuman_report`** — Reporte IIBB Tucumán.

**`l10n_ar_wslsp`** — Web Service WSLSP AFIP. Ver sección Hacienda.

**`l10n_ar_wsfe_caea`** (repo `otros`) — CAEA (Código de Autorización Electrónico Anticipado) AFIP.

**`l10n_ar_lsd`** (repo `otros`) — LSD (Libro Sueldo Digital) para liquidaciones de RRHH.

**`l10n_ar_wsapoc`** (repo `otros`) — WSAPOC AFIP (consulta de padrón).

**`l10n_ar_wssigcer`** (repo `l10n_ar`) — Web Service SIGCER SENASA para certificados sanitarios.

**`l10n_ar_delivery_cot`** (repo `gbertolani`) — COT (Código de Operación de Traslado) para pickings de distribución.

**`l10n_ar_stock_picking_meat`** / **`l10n_ar_stock_picking_meat_report`** (repo `aconcagua`) — Picking y reportes cárnicos (romaneo cárnico en remito).

### Módulos de soporte y UX

**`rafalim_migration_misc`** — Campos misceláneos para migración desde sistema anterior. Extiende `account`, `product`, `res.partner`.

**`mariela_custom`** — Configuración genérica de vistas para el entorno Mariela.

**`rafa_test`** — Módulo de pruebas.

**`rafalim_miscellaneous`** — Pequeñas correcciones contables.

## Repos externos usados

| Grupo / Repo | Módulos instalados |
|---|---|
| `aconcagua` | `hr_payroll_base_config`, `l10n_ar_invoice_currency`, `l10n_ar_libro_iva_digital`, `l10n_ar_stock_picking_meat`, `l10n_ar_stock_picking_meat_report` |
| `argensun/partner_crud` | todos |
| `akretion/odoo-usability` | `sale_purchase_no_product_template_menu`, `pos_no_product_template_menu` |
| `external-commerce/external_commerce_ar` | todos |
| `gbertolani/l10n_ar_delivery_cot` | todos |
| `hr` | `hr_base_custom`, `hr_holidays_extend`, `hr_holidays_holidays`, `hr_payslip_improvements` |
| `l10n_ar/l10n_ar_wssigcer` | todos |
| `localization/l10n-argentina` | todos (rama `12.0-rafaela-production`) — localización AR pre-v15 |
| `muk-it/muk_base` | `muk_fields_file` |
| `muk-it/muk_dms` | `muk_dms_actions`, `muk_dms_access`, `muk_dms_file` |
| `muk-it/muk_web` | `muk_web_client`, `muk_web_preview`, `muk_web_client_refresh` |
| `OCA/account-budgeting` | todos |
| `OCA/account-financial-reporting` | todos |
| `OCA/account-financial-tools` | todos |
| `OCA/account-invoicing` | listado extenso (~60 módulos): `account_billing`, `account_debitnote`, `account_global_discount`, `account_invoice_merge`, `account_invoice_triple_discount`, `account_invoice_tier_validation`, `stock_picking_invoicing`, `sale_order_invoicing_grouping_criteria`, etc. |
| `OCA/commission` | todos |
| `OCA/connector` | todos |
| `OCA/crm` | todos |
| `OCA/hr` | todos |
| `OCA/maintenance` | todos |
| `OCA/product-attribute` | todos |
| `OCA/project` + `OCA/project-reporting` | todos |
| `OCA/purchase-reporting` + `OCA/purchase-workflow` | todos |
| `OCA/queue` | todos |
| `OCA/reporting-engine` | `bi_sql_editor`, `bi_view_editor`, `kpi`, `kpi_dashboard`, `report_async`, `report_py3o`, `report_xlsx`, `report_xlsx_helper`, `report_xml`, etc. |
| `OCA/report-print-send` | todos |
| `OCA/server-auth` + `OCA/server-tools` + `OCA/server-ux` | todos |
| `OCA/social` | todos |
| `OCA/stock-logistics-reporting` + `OCA/stock-logistics-warehouse` + `OCA/stock-logistics-workflow` | todos |
| `OCA/web` | todos |
| `otros` | `account_financial_report_date_range`, `concurrency_check`, `customer_purchase_order`, `import_export_base`, `inventory_import`, `l10n_ar_lsd`, `l10n_ar_wsapoc`, `l10n_ar_wsfe_caea`, `pentaho_reports`, `purchase_payment_enable_receptions`, `set_read_only_user`, `web_pivot_computed_measure_custom`, `web_project_gantt_view` |
| `project/project_visibility_default` | todos |
| `sapel` | `activity_unique_document`, `display_import_button`, `rafalim_work_acceptance_extension`, `sticky_header_tree_and_form_view` |
| `web` | `web_dot_by_comma`, `web_notebook_state`, `web_tree_keyboard_move`, `web_tree_multi_select` |
| `rafaela-alimentos/generics` | `muk_autovacuum`, `muk_dms`, `muk_fields_lobject`, `muk_security`, `muk_utils`, `muk_web_searchpanel`, `muk_web_utils` |

## Características del proyecto

- Proyecto legacy complejo: Odoo 12 con rama `12.0-rafaela-production` de la localización y ramas dedicadas `12.0-rafaela` en varios repos Eynes
- El repo `rafaela-alimentos` agrupa más de 55 módulos custom organizados por dominio funcional
- Integración con sistema legado propio ("Twins Server") via `OCA/connector` — sincroniza pedidos y remitos bidireccional
- Integración con sistema externo "Mariela" (AGS) — replicación de datos de clientes y cancelaciones
- Pentaho Reports Server integrado (`/pentaho/` en la raíz del proyecto) para reportes complejos de hacienda y negocio
- AFIP: WSFE, WSFE-CAEA, WSLSP (hacienda), WSAPOC (padrón), SIGCER (SENASA), LSD (payroll), COT (transporte)
- Sistema logístico completo con micro-logística, liquidaciones a terceros y tarifas por zona/kg
- Backup S3 configurado pero comentado en `prod.yaml` (DST: `boto3+s3://e2-production/doodba/rafaela12/`)
- Patch sobre `odoo_base.xml` aplicado via `shell_command_after` en repos.yaml
- `OCA/account-invoicing` fijado en commit específico (evita f-string de Python 3.6)
- `OCA/stock-logistics-workflow` fijado en commit específico
- `muk-it/muk_dms` fijado en commit específico

## Ver también

- [[Proyectos/rafaela-ventas|rafaela-ventas]] — rama de ventas de este mismo entorno (misma base de módulos `rafaela-alimentos`)
- [[Proyectos/serivet|serivet]] — entorno hermano Odoo 12, mismo grupo Rafaela Alimentos
- [[Proyectos/macro17|macro17]] — Odoo 17 que comparte módulos del grupo `rafaela-alimentos`
- [[Odoo/Odoo 12 - Referencia|Odoo 12 — Referencia]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
