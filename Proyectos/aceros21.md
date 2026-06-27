# Aceros 21

## Stack

| | |
|---|---|
| Odoo | **17.0** |
| Postgres | **15** |
| Enterprise | ✅ |
| Doodba | Sí (Tecnativa) |
| Imagen DB | `ghcr.io/tecnativa/postgres-autoconf:15-alpine` |
| Path | `/home/ari3l/eynes/aceros21/` |
| Backup S3 | No configurado |

## Dominio de negocio

Aceros 21 es una empresa distribuidora de aceros e insumos siderúrgicos. El flujo principal en Odoo abarca la gestión completa del ciclo de compra-venta con énfasis en operaciones de comercio exterior (COMEX): seguimiento de contenedores, puertos de origen y destino, modos de envío y centros de costo.

El equipo de ventas genera pedidos con estados y numeración propios (oferta / confirmado), mientras que compras maneja solicitudes de cotización con secuencias independientes y vinculación directa a oportunidades de CRM. La integración entre ambas áreas es clave: existen módulos dedicados a convertir pedidos de venta en órdenes de compra y viceversa.

La localización argentina completa (`l10n_ar_eynes`) y el módulo de desaduanización (`account_import_clearance`) reflejan que opera con importaciones regulares de acero, incluyendo gestión de anticipos aduaneros, posiciones arancelarias y shipments.

## Módulos propios

### Área base y apariencia

#### `aceros21_base`
- **Función**: Template y estilos base para reportes PDF del cliente.
- **Modelos propios**: ninguno
- **Modelos extendidos**: ninguno (solo assets y vistas de reporte)
- **Depends**: `web`

### Área de productos

#### `aceros21_product`
- **Función**: Opciones y clasificaciones técnicas de productos siderúrgicos: tipo de acero, proceso, tratamiento y producto asociado.
- **Modelos propios**:
  - `product.option.process` — proceso de fabricación
  - `product.option.product` — opción de producto
  - `product.option.steeltype` — tipo de acero
  - `product.option.treatment` — tratamiento del material
- **Modelos extendidos**: `product.template`
- **Depends**: `product`, `stock`

### Área de ventas

#### `aceros21_sale`
- **Función**: Personalización del flujo de ventas con estados propios (oferta/confirmado), doble secuencia de numeración, centros de costo, puertos de destino, modos de envío y estados de venta personalizados.
- **Modelos propios**:
  - `sale.order.cost.center`
  - `sale.order.destination.port`
  - `sale.order.sale.status`
  - `sale.order.shipping.mode`
  - `sale.order.state`
- **Modelos extendidos**: `sale.order`, `sale.order.line`, `res.company`, `res.config.settings`
- **Depends**: `sale`, `purchase`, `account`, `aceros21_base`, `bi_convert_purchase_from_sales`

### Área de compras

#### `aceros21_purchase`
- **Función**: Personalización del flujo de compras con estados propios, numeración de solicitudes, vinculación a oportunidades CRM, centros de costo, puertos y modos de envío.
- **Modelos propios**:
  - `purchase.order.cost.center`
  - `purchase.order.destination.port`
  - `purchase.order.loading.port`
  - `purchase.order.shipping.mode`
  - `purchase.order.status`
- **Modelos extendidos**: `purchase.order`, `purchase.order.line`
- **Depends**: `sale`, `purchase`, `account`, `crm`

### Área de comercio exterior

#### `aceros21_comex`
- **Función**: Módulo central de seguimiento de contenedores y operaciones COMEX. Gestiona el ciclo de vida de cada contenedor (etapas, etiquetas, kanban), con mapa de ubicación y vinculación directa a pedidos de venta y compra.
- **Modelos propios**:
  - `comex.container` — contenedor con seguimiento de etapas y chatter
  - `comex.container.stage` — etapas del flujo de contenedor
  - `comex.container.tag` — etiquetas de contenedor
- **Modelos extendidos**: `sale.order`, `purchase.order`
- **Depends**: `base`, `mail`, `sale`, `purchase`, `account`, `web_map`, `aceros21_sale`, `aceros21_purchase`

### Área contable

#### `aceros21_account`
- **Función**: Personalización del módulo contable para Aceros 21, incluyendo vistas de facturas y reportes de movimientos contables adaptados al layout del cliente.
- **Modelos propios**: ninguno
- **Modelos extendidos**: `account.move`, `account.move.line`
- **Depends**: `account`, `aceros21_base`, `l10n_ar_eynes`

### Área de inventario

#### `aceros21_stock`
- **Función**: Personalización de stock con reporte de remito (delivery slip) con el layout de Aceros 21.
- **Modelos propios**: ninguno
- **Modelos extendidos**: `stock.move`
- **Depends**: `stock`, `aceros21_base`

### Módulos de terceros incluidos en el proyecto

#### `bi_convert_purchase_from_sales` (BrowseInfo, OPL-1)
- **Función**: Wizard para generar una orden de compra directamente desde un pedido de venta.
- **Wizards**: `create.purchaseorder`, `getsale.orderdata`
- **Depends**: `base`, `sale_management`, `purchase`, `stock`

#### `bi_convert_sales_from_purchase` (BrowseInfo, OPL-1)
- **Función**: Wizard para generar un pedido de venta directamente desde una orden de compra.
- **Wizards**: `create.saleorder`, `getpurchase.orderdata`
- **Depends**: `base`, `product`, `sale_management`, `purchase`, `stock`

#### `tk_purchase_advance_payment` (TechKhedut)
- **Función**: Gestión de pagos anticipados en órdenes de compra (equivalente al pago adelantado de ventas pero para compras).
- **Wizards**: `purchase.advance.payment.inv`
- **Depends**: `purchase`

## Módulos `otros/` (compartidos con otros proyectos)

| Módulo | Función |
|---|---|
| `account_import_clearance` | Gestión de desaduanización de importaciones: clearances, anticipos, posiciones arancelarias, shipments, facturas de gastos. Modelos propios: `import.clearance`, `import.clearance.incoming.shipment`, `import.clearance.probable.shipment`, `import.clearance.config`, `clearance.expense.template`, `import.advancement.type`, `tariff.position`, entre otros. |
| `month_year_widget` | Widget de selector mes/año para campos de fecha en vistas. |
| `popup_messages` | Mensajes popup configurables para alertas al usuario. |

## Repos externos usados

| Repo | Módulos instalados |
|---|---|
| `l10n_ar_eynes` | Todos (`*`) — localización argentina Eynes completa |
| `odoomates` | Todos (`*`) — incluye `accounting_pdf_reports`, `om_account_asset`, `om_account_budget`, `om_hr_payroll`, `om_recurring_payments`, etc. |
| `OCA/account-financial-reporting` | Todos (`*`) |
| `OCA/bank-statement-import` | Todos (`*`) |
| `OCA/reporting-engine` | Todos (`*`) |
| `OCA/server-ux` | Todos (`*`) |
| `OCA/web` | Todos (`*`) |
| `enterprise` | Todos (`*`) — fork privado de ssaid |

## Características del proyecto

- Rubro **distribución de aceros e insumos siderúrgicos** con fuerte componente de importaciones.
- Módulo COMEX propio (`aceros21_comex`) con tracking de contenedores en kanban + mapa (`web_map`), etapas configurables y etiquetas.
- Desaduanización avanzada via `account_import_clearance` (módulo Eynes compartido): maneja posiciones arancelarias, anticipos aduaneros, shipments probables y confirmados.
- Bidireccionalidad venta-compra: módulos BrowseInfo para convertir SO→PO y PO→SO en un clic.
- Pagos anticipados en compras via `tk_purchase_advance_payment`.
- Localización argentina completa con `l10n_ar_eynes` (AFIP, percepciones, retenciones).
- Numeración diferenciada: oferta vs. pedido confirmado en ventas; solicitud de cotización con secuencia propia en compras.
- Suite Odoomates completa instalada (payroll, assets, budget, reportes PDF contables).
- Rama de desarrollo en stage: `17.0-stage` (todos los módulos `aceros21/*` apuntan a esa rama).
- Sin backup S3 configurado en `common.yaml`.
- No usa imagen Docker publicada de Odoo — se construye desde el contexto `./odoo` con build args.

## Ver también

- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]]
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
