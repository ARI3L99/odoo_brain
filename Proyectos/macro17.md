# Macro 17

## Stack

| | |
|---|---|
| Odoo | **17.0** |
| Postgres | **15** |
| Enterprise | ❌ |
| Doodba | v5.3.0 |
| Backup S3 | ✅ |
| Imagen | `registry.eynes.com.ar/macro/macro17:master-latest` |
| Path | `/home/ari3l/eynes/macro17/` |

## Dominio de negocio

Macro es una empresa de **distribución y retail alimenticio** vinculada al grupo Rafaela Alimentos. Opera con ventas mayoristas y un punto de venta (POS) integrado, con un flujo que cubre compras a proveedores, gestión de stock, ventas con listas de precios por cliente y facturación electrónica AFIP.

El uso del POS es central en la operación: se extiende con funcionalidades de control ciego de stock, creación de órdenes de venta desde la pantalla de caja, validación de productos y cierre de sesión personalizado. El módulo `macro_custom` es el núcleo del proyecto y centraliza la mayoría de las customizaciones.

Tiene control de crédito de clientes (advertencia y bloqueo de SO según deuda vencida), doble descuento en ventas, restricciones de productos por vendedor, y un sistema extendido de gestión de información de proveedores con importación desde planilla.

## Módulos propios

### Núcleo del proyecto (`src/macro/`)

#### `macro_custom`
Módulo principal de Macro. Integra y centraliza las customizaciones de la empresa.

- **Descripción**: Personalización global de ventas, compras, stock, POS, facturación y logística.
- **Modelos propios**: `delivery.carrier.address` (direcciones de entrega para transportistas)
- **Modelos extendidos**: `account.move`, `account.move.line`, `sale.order`, `sale.order.line`, `purchase.order`, `purchase.order.line`, `stock.picking`, `stock.move`, `stock.move.line`, `stock.quant`, `stock.location`, `stock.warehouse`, `stock.warehouse.orderpoint`, `stock.valuation.layer`, `stock.picking.type`, `pos.config`, `pos.order`, `pos.session`, `product.template`, `product.product`, `res.partner`, `res.users`, `res.company`, `res.currency`, `res.country`, `mrp.bom`, `delivery.carrier`
- **Depends**: `l10n_ar_eynes`, `product_macro_custom`, `supplierinfo_extension`, `wt_create_so_from_pos`, `account_financial_report`, `mrp`, `point_of_sale`, `delivery`
- **Wizards**: `open_items_wizard` (ítems abiertos), `sales_by_product_wizard` (ventas por producto), `stock_by_location_wizard` (stock por ubicación), `account_move_reversal`, `account_move_send`
- **Reports**: facturas, remitos, albaranes, ventas por producto, stock, control ciego, open items

#### `product_macro_custom`
Customizaciones específicas de productos para Macro.

- **Descripción**: Extiende el producto y el POS con validaciones de precio, campos adicionales de proveedor y funcionalidades de pantalla POS.
- **Modelos extendidos**: `product.product`, `product.template`, `product.supplierinfo`, `account.move`, `account.invoice.report`, `pos.config`, `pos.session`, `pos.order`
- **Depends**: `l10n_ar_eynes`, `blind_control`, `pos_magnify_image`, `account`, `stock`, `point_of_sale`
- **Assets POS**: validación de productos, pantalla de pago personalizada, línea de pedido extendida, cards de producto

#### `supplierinfo_extension`
Extensión e importación de información de proveedores.

- **Descripción**: Permite importar precios de proveedores desde una planilla de cálculo. Agrega campos adicionales a la info de proveedor.
- **Modelos propios**: `supplier.product.price` (precio de producto por proveedor con importación masiva)
- **Modelos extendidos**: `product.template`
- **Depends**: `product`, `purchase_stock`, `sale`, `stock`, `purchase`, `report_xlsx`
- **Wizards**: `wizard_import_supplier_product_price` (importación de precios desde Excel)

#### `macro_pricelists_for_clients`
Listas de precios en formato cliente.

- **Descripción**: Genera reporte Excel con listas de precios en el formato específico requerido por los clientes de Macro.
- **Modelos propios**: `client.pricelist.wizard`, `report.macro_pricelists_for_clients.cpl_report_xlsx`
- **Depends**: `report_xlsx`, `product_macro_custom`
- **Wizards**: `client_pricelist_wizard`

#### `sale_double_discount`
Doble descuento en ventas.

- **Descripción**: Permite aplicar dos descuentos encadenados en las líneas de orden de venta y facturas. Configurable por partner.
- **Modelos extendidos**: `sale.order` (implícito via líneas), `res.partner`, `account.move`, `account.tax`
- **Depends**: `sale`, `account`, `point_of_sale`

#### `salesman_product_limitations`
Restricciones de producto para vendedores con permisos bajos.

- **Descripción**: Oculta el costo estándar (`standard_price`), los menús de compras y la información de proveedor para vendedores sin permisos elevados. Gestiona grupos de seguridad específicos.
- **Depends**: `product`, `purchase`

#### `change_check_state`
Cambio de estado de cheques.

- **Descripción**: Permite modificar manualmente el estado de cheques (integrado con `l10n_ar_eynes`).
- **Modelos extendidos**: cheques de la localización argentina
- **Depends**: `l10n_ar_eynes`

#### `web_chatter_position_cr`
Posición del chatter configurable por usuario.

- **Descripción**: Módulo de terceros (Candidroot Solutions) que permite a cada usuario configurar la posición del chatter: lateral, abajo o responsive.
- **Depends**: `web`, `mail`

### Módulos compartidos (`src/rafaela-alimentos/`)

#### `sale_price_info`
Información de precios históricos en líneas de venta.

- **Descripción**: Muestra en la línea de orden de venta el historial de precios de ese producto para ese cliente (módulo compartido con el grupo Rafaela Alimentos).
- **Modelos extendidos**: `sale.order.line`
- **Depends**: `sale`

### Módulos reutilizables (`src/otros/`)

#### `blind_control`
Control ciego de stock (inventario ciego).

- **Descripción**: Sistema de control ciego para inventarios y recepciones: el operario escanea y cuenta sin ver las cantidades esperadas del sistema.
- **Modelos propios**: `blind.control`, `blind.control.line`, `blind.control.uneven.line`
- **Modelos extendidos**: `stock.picking`, `stock.move`, `stock.picking.type`, `res.users`, `res.config.settings`
- **Depends**: `sale_stock`, `purchase`, `stock`, `account`, `point_of_sale`

#### `blind_control_scanning`
Escaneo para control ciego.

- **Descripción**: Complemento de `blind_control` que agrega funcionalidad de escaneo de códigos de barras en el flujo de control ciego.
- **Depends**: `blind_control`

#### `ob_customer_credit_limit`
Límite de crédito por cliente.

- **Descripción**: Configura límite de crédito por cliente. Si el monto vencido supera el límite configurado, advierte o bloquea la confirmación de órdenes de venta.
- **Modelos extendidos**: `res.partner`, `sale.order`
- **Wizards**: `warning.wizard` (popup de advertencia de crédito)
- **Depends**: `sale_management`

#### `ob_credit_limit_extended`
Extensión del límite de crédito.

- **Descripción**: Extiende `ob_customer_credit_limit` con soporte multi-moneda y campos adicionales en el partner.
- **Modelos extendidos**: `res.partner`, `sale.order`, `res.currency`

#### `gross_profit_report`
Reporte de margen bruto.

- **Descripción**: Reporte de análisis de margen bruto y rentabilidad por producto/venta. Incluye análisis de compras.
- **Modelos propios**: `gross.profit.report` (reporte SQL), `gross.profit.report.wizard`, `purchase.analysis.wizard`
- **Modelos extendidos**: `account.move`, `account.move.line`, `product.template`, `res.config.settings`

#### `partner_sale_price_info`
Info de precio de venta en el partner.

- **Descripción**: Muestra en el formulario del cliente un resumen de los precios de venta aplicados a ese partner. Extiende el wizard `price.info` del módulo `sale_price_info`.
- **Modelos extendidos**: `price.info` (de `sale_price_info`)

#### `export_stockinfo_xls`
Exportación de información de stock a Excel.

- **Descripción**: Exporta reportes de stock (cantidades, ubicaciones, valorización) a formato XLS. Módulo de Cybrosys adaptado.
- **Depends**: `stock`

#### `similar_products`
Productos similares en órdenes de venta y POS.

- **Descripción**: Permite al usuario agregar productos similares a los ya incluidos en la orden de venta.
- **Modelos extendidos**: `product.template`
- **Depends**: `sale`, `point_of_sale`

#### `purchase_order_lines_discount`
Descuento en líneas de orden de compra.

- **Descripción**: Agrega campos de descuento (fijo y porcentaje) en las líneas de OC. Calcula automáticamente el equivalente entre ambas modalidades.
- **Depends**: `purchase`

#### `sale_order_qty_change_no_recompute`
Sin recomputación al cambiar cantidad en SO.

- **Descripción**: Evita que al modificar solo la cantidad en una línea de SO se dispare un recompute completo de precios. Módulo OCA/Tecnativa portado al entorno.
- **Depends**: `sale`

#### `payment_pay_way`
Formas de pago.

- **Descripción**: Gestión de formas de pago customizadas para la localización argentina (medios de pago, cheques, etc.).
- **Depends**: `l10n_ar_eynes`

#### `wt_create_so_from_pos`
Crear orden de venta desde el POS.

- **Descripción**: Agrega un botón en la pantalla del POS para generar una orden de venta. Permite ver las órdenes creadas desde el POS.
- **Depends**: `point_of_sale`, `sale_management`, `pos_sale`

#### `pos_magnify_image`
Zoom de imágenes de producto en POS.

- **Descripción**: Permite ampliar la imagen del producto en la pantalla del POS haciendo click en ella. Módulo de Cybrosys.
- **Depends**: `point_of_sale`

#### `popup_messages`
Mensajes popup configurables.

- **Descripción**: Permite crear mensajes de alerta/aviso personalizados mediante wizards.
- **Modelos propios**: wizard de mensaje
- **Depends**: ninguno

#### `product_media_backup`
Backup de imágenes y adjuntos de productos.

- **Descripción**: Permite a un usuario específico descargar todas las imágenes y adjuntos de los productos. Incluye cron de backup automático.
- **Depends**: `base`, `product`

#### `month_year_widget`
Widget de fecha mes/año.

- **Descripción**: Widget de campo de fecha que muestra solo mes y año (sin día). Módulo de Alliantum.
- **Depends**: `web`

## Repos externos usados

| Repo | Módulos relevantes |
|------|-------------------|
| `OCA/reporting-engine` | `report_xlsx`, `bi_sql_editor`, `report_csv` (entre otros) |
| `OCA/account-financial-reporting` | `account_financial_report`, `account_tax_balance`, `partner_statement` |
| `OCA/account-reconcile` | Herramientas de conciliación bancaria |
| `OCA/bank-statement-import` | Importación de extractos bancarios |
| `OCA/server-ux` | `base_cancel_confirm`, `base_export_manager`, `base_import_security_group` (entre otros) |
| `OCA/server-auth` | Autenticación extendida |
| `OCA/mis-builder` | `mis_builder`, `mis_builder_budget` — reportes financieros tipo MIS |
| `mmakenn/web` | `web_responsive`, `web_environment_ribbon`, `web_tree_dynamic_colored_field`, `web_dialog_size`, `web_notify`, `web_favicon` (fork de OCA/web) |
| `odoomates` | `om_account_asset`, `om_account_budget`, `om_fiscal_year`, `om_account_followup`, `accounting_pdf_reports` |
| `l10n_ar_eynes` | Localización argentina completa (AFIP, facturas, cheques, percepciones, retenciones) |

## Características del proyecto

- **Rubro**: Distribución y retail alimenticio — vinculado al grupo Rafaela Alimentos
- **POS altamente customizado**: múltiples módulos extienden la pantalla de punto de venta (validación de productos, creación de SO desde caja, cierre personalizado, zoom de imágenes, doble descuento, control ciego)
- **Control de crédito**: advertencia y bloqueo de SO por límite de crédito, con extensión multi-moneda
- **Control ciego de stock** (`blind_control` + `blind_control_scanning`): inventario y recepción sin ver cantidades del sistema
- **Integración AFIP completa** via `l10n_ar_eynes`: facturación electrónica, cheques, medios de pago argentinos
- **Backup S3** configurado en producción
- **Imagen Docker**: `registry.eynes.com.ar/macro/macro17:master-latest`
- **Doodba v5.3.0** con Postgres 15
- **Importación de precios de proveedor desde Excel** (`supplierinfo_extension`)
- **MIS Builder** de OCA instalado para reportes financieros avanzados
- **MRP habilitado** (manufactura ligera, `mrp.bom` extendido en `macro_custom`)
- `salesman_product_limitations` restringe la visibilidad de costos y menús de compras a vendedores con perfil bajo
- Módulo `web_chatter_position_cr` de terceros (Candidroot) para configuración de chatter por usuario

## Ver también

- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]]
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — localización usada
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]]
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- rafaela12, rafaela-ventas, serivet — comparten módulos del repo `rafaela-alimentos` (`sale_price_info`)
