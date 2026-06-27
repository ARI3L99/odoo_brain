# Franco Parma

## Stack

| | |
|---|---|
| Odoo | **17.0** |
| Postgres | **15** |
| Enterprise | ✅ |
| Doodba | `ghcr.io/tecnativa/doodba:17.0-onbuild` |
| Path | `/home/ari3l/eynes/francoparma/` |

## Dominio de negocio

Franco Parma es un negocio gastronómico y hotelero que opera bajo la marca **Tradición Inza**. El core del negocio en Odoo gira en torno al **Punto de Venta con impresora fiscal** (restaurante con gestión de mesas via `pos_restaurant`) y la gestión de habitaciones (`hotel_management_odoo`).

El flujo principal combina POS para ventas en salón/mostrador con emisión fiscal directa (integración con impresora fiscal vía `pos_fiscal_utilities`), Libro IVA Digital para AFIP, y control de inventario ciego (`blind_control`). La operatoria de manufactura está presente a través de `mrp_production` heredado en `tradicion_inza_custom`, lo que sugiere producción propia (alimentos/bebidas bajo la marca).

Una funcionalidad destacada es el **QR de pre-cuenta**: desde la pantalla de POS se imprime un código QR con los productos del pedido, que otro terminal POS puede escanear para levantar la orden. Esto facilita el traspaso de mesas entre mozos o puntos de atención.

Los códigos de barras EAN-13 se generan automáticamente a partir del `default_code` del producto y su UOM (prefijo `20` para unidades, `21` para kg), integrando pesaje en el flujo de venta POS.

## Módulos propios

### `francoparma_custom` (repo: `francoparma_addons/francoparma_custom`)

Módulo central del cliente, desarrollado por Eynes. Integra POS con impresora fiscal y extiende funcionalidades de sesión, reporte y productos.

- **Modelos propios:**
  - `pos.order.qr.token` — Registro de tokens QR generados en pre-cuentas de mesa (token, payload JSON, fecha de uso, POS donde se usó, usuario)
  - `report.francoparma_custom.pos_session_summary` (AbstractModel) — Motor del reporte resumen de sesiones POS (ventas brutas, notas de crédito, retiros de caja)

- **Modelos extendidos:**
  - `pos.config` — Agrega campo `iface_print_order_qr` (activar QR en pre-cuenta)
  - `pos.session` — Validación que impide cerrar sesión con facturas no posteadas
  - `product.template` — Generación automática de barcode EAN-13 desde `default_code` + UOM al crear/editar productos POS
  - `res.config.settings` — Expone `iface_print_order_qr` en configuración
  - `libro.iva.exporter.wizard` — Filtrado de facturas internas con monto cero para Libro IVA Digital

- **Wizards:**
  - `pos.session.summary.wizard` — Selección de configuración y sesiones POS para generar reporte resumen

- **Otros:**
  - Patch de git aplicado a `stock.warehouse.orderpoint`: hace `company_id` no requerido (`required=False`, `default=False`) para permitir reglas de reabastecimiento sin compañía asignada
  - Monkey-patch a `BaseModel._check_company` para excluir `stock.warehouse.orderpoint` de la validación multi-compañía
  - Assets POS incluyen `zxing-library.js` para lectura de QR en el frontend

- **Depends:** `point_of_sale`, `pos_restaurant`, `l10n_ar_eynes`, `l10n_ar_pos_wsfe`, `stock`

---

### `tradicion_inza_custom` (repo: `otros/tradicion_inza_custom`)

Personalizaciones para la marca Tradición Inza. Enfocado en reportes de remito y factura, y en el manejo de lotes/quants en producción.

- **Modelos extendidos:**
  - `sale.order` y `sale.order.line` — Campos/lógica adicional para ventas
  - `stock.move` y `stock.move.line` — Ajustes en movimientos de stock
  - `mrp.production` — Integración con producción (fabricación propia)
  - `stock.production.lot` — Personalización de lotes
  - `stock.quant` — Ajustes en quants
  - `account.move` y `account.move.line` — Columna UOM en líneas de factura

- **Reportes custom:** remito, stock picking, factura (con lógica de denominación tipo `E`), reporte de ventas

- **Depends:** `sale`, `stock`, `account`, `l10n_ar_eynes`

---

### `pos_fiscal_utilities` (repo: `otros/pos_fiscal_utilities`)

Módulo Eynes para integración con impresora fiscal en POS. Desarrollado por `ssaid`.

- **Modelos propios:**
  - `last.pos.ticket.number` — Último número de ticket fiscal emitido

- **Modelos extendidos:**
  - `pos.config` — Nombre de impresora fiscal (`iface_fiscal_name`), nombre de punto de venta fiscal
  - `pos.order` — Campo `fiscal_pos_name`
  - `pos.session` — Cierre Z desde Odoo
  - `res.partner` — Datos fiscales para POS

- **Funcionalidades JS:** envío de orden como JSON a impresora fiscal, botón de cierre X, fix de precio con impuestos a qty 0, validación de monto en líneas de pago

- **Depends:** `point_of_sale`, `l10n_ar_eynes`, `francoparma_custom`

---

### `blind_control` (repo: `otros/blind_control`)

Control ciego de stock desarrollado por Eynes. Permite crear recepciones/envíos sin ver las cantidades esperadas para evitar sesgo en el conteo.

- **Modelos propios:**
  - `blind.control` — Documento de control ciego (vinculado a pickings)
  - `blind.control.line` — Línea de conteo ciego
  - `blind.control.uneven.line` — Líneas con diferencias detectadas

- **Modelos extendidos:**
  - `stock.picking` — Integración con documentos blind control
  - `stock.move` — Campos adicionales para conteo
  - `stock.picking.type` — Configuración por tipo de operación
  - `res.users` — Permisos de usuario
  - `res.config.settings` — Configuración global

---

### `blind_control_scanning` (repo: `otros/blind_control_scanning`)

Extensión de `blind_control` con soporte de escaneo (pistola/cámara). Extiende `blind.control` y `blind.control.line` con lógica de scanning.

---

### `hotel_management_odoo` (repo: `otros/hotel_management_odoo`)

Gestión hotelera (módulo de terceros adaptado por Eynes, rama `master`). Manejo de habitaciones, reservas, amenities, eventos, limpieza y mantenimiento.

- **Modelos propios:**
  - `hotel.room` — Habitación (con mail.thread)
  - `hotel.floor` — Piso del hotel
  - `hotel.amenity` — Amenities disponibles
  - `hotel.service` — Servicios del hotel
  - `room.booking` — Reserva de habitación
  - `room.booking.line` — Línea de reserva
  - `fleet.booking.line` — Reserva de vehículo flotilla
  - `food.booking.line` — Reserva de comida
  - `event.booking.line` — Reserva de evento
  - `service.booking.line` — Línea de servicio
  - `cleaning.team` — Equipo de limpieza
  - `cleaning.request` — Solicitud de limpieza
  - `maintenance.request` — Solicitud de mantenimiento
  - `maintenance.team` — Equipo de mantenimiento

- **Modelos extendidos:** `account.move`, `account.move.line`, `fleet.vehicle.model`

- **Wizards:** `sale.order.detail`, `room.booking.detail`

- **Depends:** `account`, `event`, `fleet`, `lunch`

---

### `subscription_package` (repo: `otros/subscription_package`)

Gestión de suscripciones y membresías (Cybrosys, adaptado para 17.0 Community). Permite vender productos como suscripción con períodos de recurrencia.

- **Modelos propios:**
  - `subscription.package` — Suscripción (con mail.thread y activity.mixin)
  - `subscription.package.product.line` — Líneas de producto en suscripción
  - `subscription.package.stage` — Etapas de suscripción
  - `subscription.package.plan` — Plan de suscripción
  - `subscription.package.stop` — Motivo de baja
  - `recurrence.period` — Períodos de recurrencia
  - `subscription.report` — Reporte de suscripciones
  - `subscription.close` (wizard) — Cierre de suscripción

- **Modelos extendidos:** `res.partner`, `account.move`, `sale.order`, `sale.order.line`, `product.template`

---

### Módulos utilitarios (`otros/`)

| Módulo | Función |
|---|---|
| `bi_pos_default_customer` | Cliente por defecto en sesión POS |
| `hide_menu_user` | Ocultar ítems de menú por usuario |
| `month_year_widget` | Widget de campo fecha mes/año |
| `popup_messages` | Mensajes popup configurables |
| `pos_cash_transfer_in_out` | Transferencias de caja entre sucursales POS |

## Repos externos usados

| Repo | Módulos instalados |
|---|---|
| `l10n_ar_eynes` | `*` (localización completa) |
| `mmakenn/web` (fork OCA/web) | `*` (todos: web_responsive, web_notify, web_favicon, web_field_tooltip, etc.) |
| `CybroOdoo/CybroAddons` | `product_multi_uom_pos` |
| `OCA/stock-logistics-request` | `stock_request` |
| `OCA/stock-logistics-warehouse` | `stock_inventory` |
| `odoomates/odooapps` | `*` (accounting_pdf_reports, om_account_*, etc.) |
| `OCA/account-financial-reporting` | `*` |
| `OCA/account-reconcile` | `*` |
| `OCA/bank-statement-import` | `*` |
| `OCA/manufacture` | `*` |
| `OCA/reporting-engine` | `*` |
| `OCA/server-ux` | `*` |
| `OCA/pos` | `*` |
| `enterprise` (ssaid fork) | `*` |

## Características del proyecto

- **Gastronomía + Hotelería**: combinación de POS restaurante, gestión hotelera y producción propia bajo la marca Tradición Inza
- **Impresora fiscal integrada**: `pos_fiscal_utilities` maneja cierre X/Z y envío de órdenes como JSON al dispositivo fiscal
- **QR de pre-cuenta**: funcionalidad custom que permite transferir órdenes entre terminales POS escaneando un QR impreso en la pre-cuenta de mesa
- **EAN-13 automático**: generación automática de códigos de barras para productos POS según `default_code` y UOM (prefijo 20/21)
- **Patch Odoo core**: `stock_orderpoint.patch` hace `company_id` opcional en reglas de reabastecimiento (multi-sucursal sin compañía definida)
- **Monkey-patch `_check_company`**: en `models.py` parcheado directamente en `BaseModel` para excluir `stock.warehouse.orderpoint`
- **Libro IVA Digital personalizado**: filtro de facturas internas con monto cero para evitar ruido en exportación AFIP
- **Sin Backup S3** detectado en la configuración Docker actual
- **Postgres con `work_mem = 512MB`** y `shm_size: 4gb` — configuración agresiva para consultas pesadas
- **Workers POS**: 6 workers Odoo en producción, `--max-cron-threads=1`
- **Doodba**: imagen `ghcr.io/tecnativa/doodba:17.0-onbuild` (Tecnativa)

## Ver también

- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]]
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
