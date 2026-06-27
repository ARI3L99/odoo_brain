# Serivet

## Stack

| | |
|---|---|
| Odoo | **12.0** |
| Postgres | **13** |
| Enterprise | ❌ |
| Doodba | imagen `ghcr.io/tecnativa/doodba:${ODOO_VERSION}-onbuild` |
| Backup S3 | ✅ (`e2-production/serivet/`) — duplicity-postgres-s3 |
| Path | `/home/ari3l/eynes/serivet/` |
| URL prod | `serivet.eynes.com.ar` |
| DB | `serivet-12-prod-prod` |

## Dominio de negocio

Serivet es un laboratorio veterinario del grupo Rafaela Alimentos. Su flujo principal en Odoo es la gestión de análisis clínicos para animales (bovinos, ovinos): recepción de muestras, ejecución de pruebas diagnósticas (brucelosis, tricomonosis, parasitosis, IBR, DVB, espermograma, etc.), emisión de órdenes de trabajo, control de calidad de resultados, facturación por versiones de pedido de venta y envío de informes de análisis por email. Convive con módulos logísticos del grupo Rafaela Alimentos (transporte, liquidaciones, rutas de reparto).

## Módulos propios

### Área: Gestión de análisis veterinarios

#### `serivet_so_ver` (repo: serivet)

Módulo central del cliente. Implementa el flujo completo desde la orden de venta hasta el análisis y la facturación.

**Modelos propios:**

| Modelo | Descripción |
|---|---|
| `serivet.work.order` | Orden de trabajo del laboratorio (con chatter/portal) |
| `serivet.work.order.supplies.line` | Línea de insumos de la OT |
| `serivet.work.order.tests.line` | Línea de análisis/pruebas de la OT |
| `serivet.work.order.samples.line` | Línea de muestras de la OT |
| `serivet.animal.species` | Especie animal |
| `serivet.animal.categories` | Categoría animal |
| `serivet.animal.races` | Raza animal |
| `serivet.submitted.material` | Material enviado para análisis |
| `serivet.test.supplies` | Insumos de prueba |
| `serivet.test.supplies.line` | Línea de insumos de prueba |
| `serivet.test.motives` | Motivos de la prueba |
| `serivet.depths` | Profundidades (parámetro) |
| `serivet.lots` | Lotes propios |
| `product.template.test.line` | Línea de prueba asociada a producto |
| `test.comment` | Comentarios de resultado de prueba |
| `message.wizard` | Wizard de mensajes transitorios |

**Modelos extendidos:**

`sale.order`, `sale.order.line`, `res.partner`, `account.invoice`, `account.payment.order`, `qc.inspection`, `qc.inspection.line`, `qc.test.question`, `qc.test.question.value`, `stock.picking`, `stock.production.lot`, `stock.return.picking`, `stock.quant`, `product.template`

**Depends relevantes:** `l10n_ar_senasa`, `quality_control`, `report_xlsx`, `web_ir_actions_act_multi`, `sale`

**Wizards:**

| Wizard | Función |
|---|---|
| `so.version.wizard` / `so.child` | Crear versiones de pedido de venta |
| `wo.wizard` / `wo.wizard.line` | Crear orden de trabajo desde SO |
| `wo.version.wizard` / `wo.child` | Crear versiones de OT |
| `wo.classification.wizard` | Clasificar muestras de OT |
| `wo.test.samples.wizard` | Asignar muestras a pruebas |
| `wo.update.test.samples.wizard` | Actualizar muestras de pruebas |
| `wo.import.samples.wizard` | Importar muestras desde XLSX (openpyxl) |
| `wo.invoice.version.wizard` | Facturar versiones de OT |
| `qc.set.results.wizard` | Cargar resultados de QC masivamente |
| `sample.derivation.wizard` | Derivar muestras a otro laboratorio |
| `serivet.mail.send` | Enviar reportes de análisis por email |
| `serivet.mail.receipt.send` | Enviar recibo por email |
| `libro.mayor.mail.send` | Enviar libro mayor por email |

**Reportes propios (QWeb):** brucelosis, tricomonosis, parasitosis, anemia, neosporosis, DVB-AC, DVB-AG, IBR, brucelosis ovina, paratuberculosis, digestión péptica, agua, coccidiosis, fasciolosis, carbunclo, sarna, dictiocaulosis, festucosis, espermograma, campylobacteriosis, orden de pago, recibo, análisis vegetal, pedido de venta, derivación de muestras.

---

#### `combo_product` (repo: serivet)

Productos combo para ventas: permite agrupar servicios/análisis en un combo seleccionable desde la OT o la SO.

**Modelo propio:** `combo.product.line`

**Modelos extendidos:** `product.template`, `sale.order`, `sale.order.line`, `serivet.work.order`

**Depends:** `product`, `sale`, `sale_order_price_recalculation`, `serivet_so_ver`

**Wizard:** `select_combo_wizard` — selecciona y expande combo en SO o en OT.

---

#### `fix_refund_invoice` (repo: serivet)

Corrige el campo `qty_invoiced` en líneas de SO al crear una nota de crédito en Odoo 12 (bug nativo no corregido hasta v15). Solo compatible con la opción "crear nota de crédito y reconciliar".

**Modelos extendidos:** `account.invoice` (herencia implícita vía `sale_management`)

**Depends:** `base`, `sale_management`, `account`

---

#### `disable_quick_create` (repo: serivet)

Deshabilita la opción "crear rápido" en campos Many2one para modelos configurados. Tomado de Savoir-faire Linux (v11, adaptado).

**Depends:** `web`

---

### Área: Localización y reportes fiscales

#### `l10n_ar_senasa` (repo: reports — rama `serivet`)

Genera reportes SENASA (Servicio Nacional de Sanidad y Calidad Agroalimentaria) en formato XLSX.

**Modelos propios:** `senasa.report.wizard`, `report.l10n_ar_senasa.senasa_report`

**Depends:** `base`, `report_xlsx`

---

### Área: Logística y distribución (compartido grupo Rafaela Alimentos)

#### `logistic_transport` (repo: rafaela-alimentos)

Gestión integral de rutas de reparto, liquidaciones logísticas y micrologísticas, camiones, choferes y puntos de descarga.

**Modelos propios (selección):**

`delivery.route.download.point`, `delivery.route.extra.amount`, `delivery.driver`, `delivery.driver.insurance`, `delivery.driver.insurance.line`, `logistic.seal`, `security.logistic.seal`, `truck.truck`, `truck.trailer`, `truck.scale.entry`, `hired.trucks`, `planned.trucks`, `logistic.settlement.line`, `logistic.settlement.route.line`, `logistic.settlement.picking.line`, `geographic.zone`, `logistic.zone`, `sub.region`, `micrologistic.group`, `daily.micro.settlement`, `micrologistic.settlement.patch`, `partner.logistic.exception`, `partner.micrologistic.exception`, `logistic.config.settings`

**Modelos extendidos:** `res.city`, `res.config.settings`, `ir.actions.actions`

**Depends:** `sale`, `sale_stock`, `hr`, `base_address_city`, `base_geolocalize`, `product_rafalim`, `rafalim_migration_misc`, `snailmail`

---

#### `product_rafalim` (repo: rafaela-alimentos)

Agrega una tercera unidad de medida al producto y gestión de marcas. Personalización de vistas de venta y stock para el grupo.

**Modelo propio:** `product.brand`

**Modelos extendidos:** `product.template`, `product.product`, `product.packaging`, `uom.category`, `account.invoice`, `sale.order`, `stock.picking`, `res.users`

**Depends:** `uom`, `sale_stock`, `sale_purchase_no_product_template_menu`

---

#### `rafalim_document_custom` (repo: rafaela-alimentos)

Gestión documental personalizada sobre MuK DMS con versionado, flujo de aprobación y revisión anual automática (cron).

**Modelos extendidos:** `muk_dms.file` (campos de revisores, aprobadores, estados de revisión)

**Depends:** `muk_dms`, `muk_dms_version`, `muk_fields_lobject`, `mail`

**Wizards:** `to_correct_wizard`, `annual_review`

---

#### `muk_dms_version` (repo: rafaela-alimentos)

Soporte de versionado de documentos para MuK DMS (licencia propietaria MuK IT).

**Depends:** `muk_fields_lobject`, `muk_dms`

---

#### `rafalim_migration_misc` (repo: rafaela-alimentos)

Campos misceláneos en `res.partner` para compatibilidad con el sistema legado del grupo Rafaela Alimentos.

**Modelos extendidos:** `res.partner` (campos de migración)

**Depends:** `account`

---

### Área: Contabilidad y pagos

#### `account_echeck` (repo: dpisa)

Integración de cheques electrónicos (E-Check): importación/exportación de archivos, tipos común/posfechado/electrónico.

**Modelos extendidos:** `wizard.create.check` (agrega campo `type` con selección common/postdated/electronic)

**Depends:** `account`, `l10n_ar_account_check`, `l10n_ar_account_payment_order`, `l10n_ar_bank_statement`

Nota: marcado `active: False` en manifest, no se instala por defecto.

---

### Área: Usabilidad y RRHH

#### `hr_base_custom` (repo: hr)

Customizaciones base de RRHH para el grupo (vistas de empleado).

**Depends:** `hr`

#### `project_visibility_default` (repo: project)

Establece visibilidad por defecto para proyectos nuevos.

**Depends:** `project`

---

### Área: Localización argentina (aconcagua)

#### `l10n_ar_invoice_currency` (repo: aconcagua — rama `12.0-stage`)

Conversión de moneda en facturas: wizard para cambio de moneda, vistas de tipo de cambio personalizadas.

**Depends:** `base`, `sale`, `purchase`, `account`

#### `l10n_ar_libro_iva_digital` (repo: aconcagua)

Generación de archivos Libro IVA Digital (AFIP).

**Depends:** `l10n_ar_wsfe`, `l10n_ar_point_of_sale`, `l10n_ar_perceptions_basic`, `base_vat_ar`, `base_period`

---

### Área: Integraciones externas (otros)

#### `odoo_whatsapp_integration` (repo: otros — rama `12.0-serivet`)

Integración de WhatsApp para envío de mensajes desde Odoo.

#### `om_account_followup` (repo: otros)

Seguimiento de deudores/pagos pendientes.

#### `sh_onemate_theme` / `sh_snippet_adv` / `theme_common` (repo: otros)

Temas y snippets de interfaz web.

---

## Repos externos usados

| Repo | Módulos relevantes instalados |
|---|---|
| `OCA/manufacture` | Módulos de manufactura OCA |
| `OCA/hr` | Módulos de RRHH OCA |
| `OCA/web` | Widgets y mejoras web OCA |
| `OCA/stock-logistics-workflow` | Flujos de stock OCA |
| `OCA/social` | Módulos de comunicación/social OCA |
| `OCA/project` | Módulos de proyecto OCA |
| `OCA/queue` | Cola de trabajos asíncronos |
| `OCA/server-tools` | Herramientas de servidor OCA |
| `OCA/account-financial-tools` | Herramientas financieras OCA |
| `OCA/reporting-engine` | Motor de reportes OCA (incluye `report_xlsx`) |
| `OCA/server-ux` | Mejoras UX de servidor OCA |
| `OCA/maintenance` | Mantenimiento OCA |
| `OCA/account-financial-reporting` | Reportes financieros (libro mayor) |
| `OCA/project-reporting` | Reportes de proyecto OCA |
| `OCA/connector` | Framework de conectores OCA |
| `OCA/account-budgeting` | Presupuestos contables OCA |
| `muk-it/muk_web` | Componentes web MuK |
| `muk-it/muk_base` | Base MuK |
| `muk-it/muk_dms` | Document Management System MuK |
| `ingadhoc/product` | Extensiones de producto Adhoc |
| `jzanardi/sale-workflow` | Fork interno de OCA/sale-workflow (incluye `sale_order_price_recalculation`) |
| `akretion/odoo-usability` | Mejoras de usabilidad Akretion |
| `Cabaleiro/inputmask-widget` | Widget de máscara de input |
| `jasper/jasperreports_odoo` | Integración JasperReports (rama `12.0-serivet`) |
| `localization/l10n-argentina` | Localización AR Eynes (rama `12.0-DPI-ND`) |
| `aconcagua/l10n_ar_invoice_currency` | Conversión de moneda en facturas |
| `aconcagua/l10n_ar_libro_iva_digital` | Libro IVA Digital |
| `hr/hr_base_custom` | RRHH base custom |
| `project/project_visibility_default` | Visibilidad de proyectos |

## Características del proyecto

- Proyecto **legado** en Odoo 12 Community, sin planes de migración documentados al momento del relevamiento.
- Doodba basado en `ghcr.io/tecnativa/doodba:${ODOO_VERSION}-onbuild`; base de datos Postgres en `ghcr.io/tecnativa/postgres-autoconf:13-alpine`.
- Backup automático con `docker-duplicity-postgres-s3` hacia bucket S3 `e2-production/serivet/` (solo DBs que matcheen `^prod`).
- Dominio de producción: `serivet.eynes.com.ar` (proxy inverso `inverseproxy_shared`), 2 workers + 1 cron thread.
- Integración con JasperReports para reportes complejos (rama `12.0-serivet` del repo interno).
- Módulo `odoo_whatsapp_integration` con rama específica `12.0-serivet` (customización propia).
- Localización AR usa `localization/l10n-argentina` (rama `12.0-DPI-ND`), **no** la localización [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] moderna.
- Dependencia Python `openpyxl` para importación de muestras vía XLSX en `serivet_so_ver`.
- `account_echeck` está marcado `active: False` en su manifest (presente en repo pero no instalado por defecto).
- Comparte módulos de `rafaela-alimentos` (logistic_transport, product_rafalim, rafalim_document_custom, rafalim_migration_misc, muk_dms_version) con [[Proyectos/rafaela12|rafaela12]] y [[Proyectos/rafaela-ventas|rafaela-ventas]].
- Reportes SENASA (`l10n_ar_senasa`) en rama dedicada `serivet` del repo `reports/`.

## Ver también

- [[Proyectos/rafaela12|rafaela12]] — entorno hermano del grupo Rafaela Alimentos
- [[Proyectos/rafaela-ventas|rafaela-ventas]] — rama de ventas, comparte módulos rafaela-alimentos
- [[Proyectos/macro17|macro17]] — versión v17 del grupo (comparte base rafaela-alimentos en nueva versión)
- [[Odoo/Odoo 12 - Referencia|Odoo 12 — Referencia]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
