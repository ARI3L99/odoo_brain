# Diesel

## Stack

| | |
|---|---|
| Odoo | **17.0** |
| Postgres | **15** |
| Enterprise | ❌ |
| Doodba | ✅ (Tecnativa) |
| Imagen | `registry.eynes.com.ar/diesel/diesel:master-latest` |
| Path | `/home/ari3l/eynes/diesel/` |

## Dominio de negocio

Cliente del rubro **distribución/importación**, probablemente distribuidora de productos con operatoria de comercio exterior. El nombre del proyecto y los módulos sugieren una empresa que importa mercadería y la distribuye localmente.

El flujo principal en Odoo combina:
- **Gestión de importaciones** mediante liquidaciones aduaneras (`account_import_clearance`), con seguimiento de anticipos, envíos y gastos de despacho.
- **Ventas y cobranzas** con gestión de comisiones por facturación y cobranzas sobre vendedores.
- **Stock y depósito** integrado con un **WMS externo** via API REST.
- **Percepciones y retenciones** con reporte SIRCAR para la provincia correspondiente.
- **Conciliación bancaria** con widget personalizado para reconciliación de asientos.

Los productos tienen campos de costos de importación y coeficientes de precio de compra/venta calculados, lo que indica márgenes manejados desde el costo CIF.

## Módulos propios

### diesel_customizations

Módulo principal de personalizaciones del cliente. Centraliza extensiones sobre compras, ventas, stock, contabilidad y productos.

- **Descripción**: Custom product import pricing fields and computations. Extiende múltiples modelos base con campos y lógica específica del negocio.
- **Modelos propios**:
  - `unmet.demand` — Registro de demanda espontánea/insatisfecha (pedidos que no pudieron abastecerse)
  - `product.coefficient.purchase` — Coeficientes de precio de compra para cálculo de costos de importación
  - `product.coefficient.sale` — Coeficientes de precio de venta
- **Modelos extendidos**:
  - `sale.order` — extensiones en órdenes de venta
  - `res.partner` — campos adicionales en clientes/proveedores
  - `account.account` — campos en cuentas contables
  - `account.payment.method.line` — extensiones en métodos de pago
  - `account.move.line` — widget de conciliación personalizado (`reconcile_amount_difference`)
  - `stock.lot` — extensiones en lotes/series
  - `account.move` — extensiones en facturas/asientos
  - `product.product` / `product.template` / `product.supplierinfo` / `product.category` — campos de costos e importación
  - `account.payment.order` / `account.payment.order.concept.line` — extensiones en órdenes de pago
  - `stock.scrap` — extensiones en descartes de stock
- **Wizards**:
  - `diesel.commission.facturacion.wizard` — Reporte de comisiones sobre facturación por vendedor
  - `diesel.commission.cobranzas.wizard` — Reporte de comisiones sobre cobranzas
- **Depends principales**: `l10n_ar_eynes`, `l10n_ar_padron_ws_consumer`, `account_import_clearance`, `account_reconcile_oca`, `report_xlsx`, `sale`, `purchase`, `stock`
- **Assets**: JS personalizado `reconcile_move_line_widget.js` para la conciliación

### account_import_clearance

Módulo base de Eynes para gestión de **liquidaciones aduaneras** (despachos de importación).

- **Descripción**: Gestión del ciclo completo de importación — desde la orden de compra hasta la recepción en depósito, con seguimiento de gastos, anticipos y vinculación con facturas de gastos.
- **Modelos propios**:
  - `import.clearance` — Liquidación aduanera (despacho)
  - `import.clearance.probable.shipment` — Envíos probables asociados a la liquidación
  - `import.advancement.type` — Tipos de anticipo de importación
  - `import.advancement.detail` — Detalle de anticipos de importación
  - `import.clearance.incoming.shipment` — Envíos entrantes vinculados a la liquidación
  - `tariff.position` — Posición arancelaria de productos
  - `import.clearance.config` — Configuración del módulo (diario de gastos, etc.)
  - `clearance.expense.template` / `clearance.expense.template.line` — Plantillas de gastos de despacho
  - `retention.move.line` — Líneas de retención en movimientos
- **Modelos extendidos**: `res.partner`, `purchase.order`, `stock.picking`, `account.move.line`, `product.product`
- **Wizards**: `create_clearance_invoice`, `create_from_invoice`, `add_expense_invoice`
- **Depends**: `base`, `sale`, `purchase`, `stock`, `l10n_ar_eynes`

### account_import_clearance_custom

Extensión específica del cliente sobre `account_import_clearance`. Agrega etapas (kanban), integración con batch pickings y personalización de vistas.

- **Modelos propios**:
  - `import.clearance.stage` — Etapas del proceso de liquidación
  - `import.clearance.load.batch.wizard` — Wizard para cargar pickings en batch desde la liquidación
- **Modelos extendidos**: `import.clearance`, `import.clearance.incoming.shipment`, `account.move`, `account.move.line`, `sale.order`, `sale.order.line`, `product.template`, `stock.lot`
- **Depends**: `account_import_clearance`, `sale_stock`, `stock_picking_batch`

### wms_api_access

Integración con un **WMS externo** (Warehouse Management System) via API REST.

- **Descripción**: Expone endpoints REST de Odoo para que el WMS externo pueda consultar y operar datos de productos, ventas y compras. Maneja autenticación y control de acceso por usuario.
- **Modelos extendidos**: `ir.http` (autenticación API), `res.config.settings` (configuración del WMS), `res.users` (usuarios con acceso WMS)
- **Depende de**: `rest_api_odoo` (CybroAddons), `product`, `sale_management`, `purchase_stock`

### l10n_ar_sircar

Reporte de percepciones y retenciones para **SIRCAR** (Sistema de Recaudación de la Caja de Jubilaciones de alguna provincia argentina).

- **Descripción**: Genera archivos de percepciones y retenciones en formato SIRCAR a partir de los impuestos registrados en Odoo.
- **Modelos extendidos**: `account.tax` (código SIRCAR), `res.country.state` (configuración por provincia), `report.files.generator` (generador base de archivos de exportación)
- **Wizards**: `create.sircar.files` (genera los archivos SIRCAR), `sh.message.wizard` (mensaje informativo)
- **Depends**: `base`, `account`, `l10n_ar_eynes`, `base_report_exporter`

### base_report_exporter

Framework base de Eynes para generación de archivos de exportación (percepciones, retenciones, padrones). Utilizado por `l10n_ar_sircar`.

- **Descripción**: Provee una clase base `report.files.generator` y scaffolding para wizards de exportación de reportes en archivos planos.
- **Depends**: `account`

### check_barcode_reader

Lectura de cheques por código de barras (MICR/CMC7).

- **Descripción**: Permite leer cheques escaneando su código de barras para autocompletar banco, número y datos del cheque en `account.check`.
- **Modelos extendidos**: `account.check`, `res.config.settings`
- **Depends**: `l10n_ar_eynes`

### customer_balance_history

Reporte de estado de cuenta y composición de saldo de clientes (origen: Cybrosys).

- **Descripción**: Genera extractos de deuda y reportes de composición de saldo de cliente desde el módulo de contabilidad o directamente desde la ficha del cliente.
- **Wizards**: `customer_balance_history_wizard`
- **Depends**: `account`, `contacts`, `sale`

### month_year_widget

Widget de UI para selección de mes/año en campos de fecha (origen: Alliantum). Utilizado para filtros y periodos en reportes.

- **Depends**: `web`

### popup_messages

Utilidad para crear wizards de mensaje popup personalizado (Eynes). Usado como dependencia de otros módulos para mostrar resultados o alertas al usuario.

## Repos externos usados

### l10n_ar_eynes (Eynes — localización AR)

Localización argentina completa: todos los módulos (`"*"`).
Branch: `17.0-T15022`

### OCA

| Repo | Módulos instalados |
|---|---|
| `OCA/account-financial-reporting` | todos |
| `OCA/bank-statement-import` | todos |
| `OCA/reporting-engine` | todos |
| `OCA/sale-workflow` | todos |
| `OCA/server-ux` | todos |
| `OCA/stock-logistics-workflow` | todos |
| `OCA/web` | todos |
| `OCA/credit-control` | todos |
| `OCA/commission` | todos |
| `OCA/spreadsheet` | todos |
| `OCA/account-reconcile` | `account_reconcile_model_oca`, `account_reconcile_oca`, `account_statement_base` |

### CybroAddons

| Repo | Módulos instalados |
|---|---|
| `cybroaddons` | `rest_api_odoo` |

### Odoomates

Todos los módulos del repo `odooapps` (branch 17.0). Incluye reportes contables PDF, payroll, activos fijos, presupuestos, pagos recurrentes, etc.

### otros (repos Eynes independientes)

| Repo | Descripción |
|---|---|
| `gitlab.eynes.com.ar/diesel/diesel_customizations` | Módulo principal del cliente |
| `gitlab.eynes.com.ar/jenck/account_import_clearance` | Liquidaciones aduaneras (base) |
| `gitlab.eynes.com.ar/otros/account_import_clearance_custom` | Clearance custom (branch `17.0-diesel`) |
| `gitlab.eynes.com.ar/otros/wms_api_access` | Integración WMS via REST |
| `gitlab.eynes.com.ar/rafaela-alimentos/l10n_ar_sircar` | SIRCAR (branch `17.0-stage`) |
| `gitlab.eynes.com.ar/otros/customer_balance_history` | Estado de cuenta clientes |
| `gitlab.eynes.com.ar/otros/month_year_widget` | Widget mes/año |
| `gitlab.eynes.com.ar/otros/popup_messages` | Popup messages |
| `gitlab.eynes.com.ar/otros/check_barcode_reader` | Lector barcode cheques |
| `gitlab.eynes.com.ar/melisam/base_report_exporter` | Base exportadores reportes |

## Características del proyecto

- **Doodba** (Tecnativa): entorno containerizado, imagen en `registry.eynes.com.ar/diesel/diesel:master-latest`
- **Postgres 15** con `postgres-autoconf` de Tecnativa
- **WMS externo** integrado via REST API (`rest_api_odoo` + `wms_api_access`)
- **Comercio exterior**: módulo de liquidaciones aduaneras con seguimiento de anticipos, gastos y despachos. Es uno de los proyectos más complejos en este aspecto.
- **SIRCAR**: reporte de percepciones/retenciones provinciales. El repo proviene de `rafaela-alimentos` en branch `17.0-stage` — módulo compartido con ese proyecto.
- **OCA/commission**: gestión de comisiones con wizards custom para facturación y cobranzas.
- **Coeficientes de precio**: modelos propios `product.coefficient.purchase` y `product.coefficient.sale` para manejo de precios basado en costos de importación.
- **Demanda insatisfecha**: modelo propio `unmet.demand` para registrar pedidos que no pudieron abastecerse.
- **l10n_ar_padron_ws_consumer**: dependencia en `diesel_customizations` — usa padrón de AFIP.
- **`account_import_clearance_custom`** tiene branch propio `17.0-diesel` — personalización profunda del módulo base.

## Ver también

- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]]
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
