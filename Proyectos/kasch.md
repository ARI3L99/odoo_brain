# Kasch

> Proyecto legacy. Odoo 11.0, Postgres 10 (EOL). No actualizar sin análisis previo.

## Stack

| Campo | Valor |
|---|---|
| Odoo | **11.0** |
| Postgres | **10** (EOL) |
| Enterprise | ❌ |
| Doodba | v5.1.2 |
| Path | `/home/ari3l/eynes/kasch/` |
| GitLab | `gitlab.eynes.com.ar/kasch/kasch` |

## Dominio de negocio

Kasch es un cliente con operación en **punto de venta (POS)** como eje central del negocio. El flujo principal gira en torno a órdenes de trabajo (`work.order`) generadas desde el POS, que luego se convierten en pedidos de venta e invoices. El modelo de negocio implica servicios con entrega asociada (órdenes de trabajo con delivery) y sistema de créditos/bonos para clientes.

El proyecto tiene la particularidad de operar con **doble localización fiscal**: Argentina (WSAA/WSFE, percepciones, retenciones) y Colombia (facturación electrónica DIAN). Esto sugiere que el cliente tiene operaciones en ambos países o que el sistema fue adaptado para un caso de uso multi-país.

La personalización del POS es extensa: modificadores de productos, redondeo, pagos parciales, conciliación de devoluciones, gestión de sesión/balance, y un sistema propio de créditos/bonos/cupones integrado a las work orders.

## Módulos propios

### Grupo: Work Orders (core del negocio)

#### `work_order`
- **Descripcion**: Motor central del negocio. Gestiona órdenes de trabajo generadas desde POS.
- **Modelos propios**: `work.order`, `work.order.line`, `pos.invoice.payment.method`
- **Modelos extendidos**: `sale.order.line`, `res.company`
- **Depends**: `point_of_sale`, `sale`, `account`, `pos_invoice_pay`

#### `pos_localization`
- **Descripcion**: Localización y configuración extendida del POS. Agrega vistas de sesión, órdenes, configuración y reportes POS. Incluye reglas de seguridad por usuario.
- **Modelos extendidos**: `pos.config`
- **Depends**: `point_of_sale`, `work_order`

#### `pos_delivery_work_order`
- **Descripcion**: Gestión de entregas dentro del flujo de work orders en POS. Genera reportes de entrega (template XML+PDF).
- **Modelos extendidos**: ninguno propio (extiende en JS/QWeb)
- **Depends**: `work_order`

#### `kasch_partial_payments`
- **Descripcion**: Pagos parciales aplicados a work orders desde POS. Implementación JS/QWeb.
- **Modelos extendidos**: `pos.order`, `work.order`
- **Depends**: `work_order`

### Grupo: POS Personalizado

#### `kasch_custom`
- **Descripcion**: Personalización central del cliente. Agrega compras de partners, configuración de sesión POS, vistas de sale order. Depende de localización Colombia y de los módulos POS propios.
- **Modelos extendidos**: `res.partner`, `pos.config`, `pos.session`, `account.invoice`, `pos.order`, `work.order`
- **Depends**: `point_of_sale`, `pos_product_modifiers`, `pos_partner_firstname`, `l10n_co_city`

#### `kasch_rounding`
- **Descripcion**: Redondeo de totales en POS y work orders. Afecta sale order line, sale order, account.invoice y work.order.
- **Modelos extendidos**: `sale.order.line`, `sale.order`, `account.invoice`, `work.order`
- **Depends**: `point_of_sale`, `pos_product_modifiers`

#### `pos_reconcile_returns`
- **Descripcion**: Conciliación de devoluciones en POS. Extiende configuración y órdenes POS.
- **Modelos extendidos**: `pos.config`, `pos.order`
- **Depends**: `point_of_sale`

### Grupo: Localización Colombia

#### `l10n_co_city`
- **Descripcion**: Catálogo de ciudades de Colombia. Extiende `res.city` con datos colombianos. Se apoya en `base_address_city` de Odoo.
- **Modelos extendidos**: `res.city`
- **Depends**: `account`, `base_address_city`

#### `l10n_co_electronic_invoice_connector`
- **Descripcion**: Conector de facturación electrónica para Colombia (DIAN). Envía facturas via URL configurable, maneja medios de pago DIAN, QR codes, secuencias propias. Incluye crons de envío y validación de facturas. Tiene wizard para notas de crédito.
- **Modelos propios**: `endpoint.request.line`, `dian.payment.means`
- **Modelos extendidos**: `account.journal`, `sale.order.line`, `account.invoice`, `res.country.state`, `res.config.settings`
- **Wizards**: `account.invoice.refund` (extendido para DIAN)
- **Depends**: `account`, `sale`, `point_of_sale`, `partner_firstname`, `kasch_custom`, `kasch_rounding`

### Grupo: Exportaciones y Reportes

#### `custom_kasch_exports` (`src/otros/`)
- **Descripcion**: Exportaciones XLSX de facturas, notas de credito y work orders. Multiples wizards para diferentes vistas de reporte.
- **Modelos propios (wizards)**: `export.inv.nc`, `wo.today.report`, `export.report.wizard`, `wo.inprogress.report`, `report.custom_kasch_exports.report_export_inv_nc_xlsx`
- **Modelos extendidos**: `account.account`, `work.order`
- **Wizards**: exportacion facturas/NC XLSX, WO del dia XLSX, WO en progreso XLSX
- **Depends**: `report_xlsx`, `account`, `point_of_sale`, `work_order`, `pos_delivery_work_order`

### Grupo: Productos y Modificadores

#### `product_modifiers` (`src/otros/`)
- **Descripcion**: Sistema de atributos multiples por producto: marcas, colores, descriptores, modificadores. Base para el sistema de POS personalizado.
- **Modelos propios**: `product.modifier`, `product.brand`, `product.color`
- **Modelos extendidos**: `product.product`
- **Depends**: `product`

### Grupo: Creditos y Control POS

#### `pos_work_order_credits` (`src/pos/`)
- **Descripcion**: Sistema de bonos, cupones y creditos integrado a work orders en POS. Incluye configuracion de creditos y cron de mantenimiento.
- **Modelos propios**: `pos.work.order.credit`, `pos.credit.config`
- **Modelos extendidos**: `res.partner`, `pos.config`, `sale.order`, `account.invoice`, `product.template`, `work.order`
- **Depends**: `pos_product_modifiers`

#### `control_pos_session_balance` (`src/otros/`)
- **Descripcion**: Control de balance de sesión POS por journal. Extiende account.journal y bank.statement.
- **Modelos extendidos**: `account.journal`, `account.bank.statement`
- **Depends**: `point_of_sale`, `account`

#### `pos_product_modifiers` (`src/pos/`)
- **Descripcion**: Implementación POS de los modificadores de producto. Agrega colores, descriptores, marcas y notas a lineas de orden POS y sale order. Integra con work orders y currencies.
- **Modelos propios**: `pos.order.line` (extendido), `sale.order.line` (extendido)
- **Modelos extendidos**: `pos.config`, `pos.order.line`, `sale.order.line`, `product.template`, `sale.order`, `pos.order`, `account.invoice`, `pos.session`, `res.currency`, `work.order`
- **Depends**: `work_order`, `point_of_sale`, `product_modifiers`, `pos_sales_orders`, `pos_invoice_pay`

#### `pos_increase` (`src/pos/`)
- **Descripcion**: Incrementos porcentuales rapidos en POS (descuentos/recargos al cliente).
- **Depends**: `point_of_sale`

#### `pos_product_template` (`src/pos/`)
- **Descripcion**: Renderizado de plantillas de producto en POS.
- **Depends**: `point_of_sale`

### Otros

#### `import_scripts` (`src/kasch/`)
- **Descripcion**: Scripts de importacion de datos (uso puntual, no es modulo de produccion continua).

#### `pos_partner_firstname` (`src/otros/`)
- **Descripcion**: Soporte de nombre/apellido separado en POS. Puerto de OCA a la version del proyecto (rama `12.0-kasch`).
- **Depends**: `point_of_sale`, `partner_firstname`

## Repos externos usados

| Repo | Modulos instalados |
|---|---|
| `OCA/reporting-engine` | `report_xlsx` |
| `OCA/web` | todos (`*`) |
| `OCA/partner-contact` | todos (`*`) |
| `OCA/server-tools` | todos (`*`) |
| `ARI3L99/pos-addons-itprojectsllc` | todos (`*`) — pos_debt_notebook, pos_invoice_pay, pos_sale_order, pos_orders_history, pos_qr_payments y muchos mas |
| `ARI3L99/CybroAddons` | todos (`*`) |
| `ARI3L99/misc-addons` | seleccion extensa: `ir_attachment_s3`, `odoo_backup_sh`, `odoo_backup_sh_dropbox`, `odoo_backup_sh_google_disk`, `currency_rate_update`, `booking_calendar`, `pitch_booking`, `project_*`, `reminder_*`, `hr_public_holidays_ics_import`, `web_debranding`, `theme_kit`, y ~50 mas |
| `JayVora-SerpentCS/Jasperreports_odoo` | todos (`*`) |
| `straga/odoo_vik_main` | todos (`*`) |
| `localization/l10n-argentina` | todos (`*`) — localización AR legacy (rama `11.0-kasch`, commit pinneado) |

## Características del proyecto

- **Doble localización fiscal**: Argentina (l10n-argentina legacy con WSAA/WSFE, percepciones, retenciones, cheques) + Colombia (DIAN, factura electronica, ciudades CO). Caso único en el portfolio Eynes.
- **No usa** [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — el proyecto es anterior a ese desarrollo; usa el repo `localization/l10n-argentina` en commit pinneado.
- **POS extensamente personalizado**: modificadores de producto, bonos/creditos, work orders, delivery, pagos parciales, redondeo, balance de sesion, incrementos porcentuales.
- **Work Orders como eje central**: modelo `work.order` propio que integra POS → Sale Order → Invoice en un flujo unificado.
- **JasperReports**: integrado via `JayVora-SerpentCS/Jasperreports_odoo` para reportes externos.
- **Backup configurado**: `ir_attachment_s3`, `odoo_backup_sh`, `odoo_backup_sh_dropbox`, `odoo_backup_sh_google_disk` todos instalados (multiple destinos de backup).
- **Doodba v5.1.2**, Postgres 10 (EOL). Riesgo de seguridad por version de Postgres sin soporte.
- `pos_partner_firstname` en rama `12.0-kasch` instalado en Odoo 11 — mezcla de versiones, posible punto de fragilidad.
- `ARI3L99/*` son forks propios de repos de terceros (itprojectsllc, misc-addons, CybroAddons) mantenidos en la cuenta ARI3L99 de GitHub.
- Modulo `straga/odoo_vik_main` incluido (repo de tercero para POS/hardware).

## Ver también

- [[Odoo/Odoo 11 - Referencia|Odoo 11 — Referencia]]
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]]
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
