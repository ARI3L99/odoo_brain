# l10n v19 Testing

Entorno de pruebas de la localización Argentina de Eynes para Odoo 19. No es un proyecto de cliente: su propósito es iterar sobre [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] y los módulos satélite antes de que los cambios lleguen a producción en [[Proyectos/ivess19|ivess19]] y [[Proyectos/rym19|rym19]].

## Stack

| | |
|---|---|
| Odoo | **19.0** |
| Postgres | **17** |
| Enterprise | ❌ |
| Doodba | v6.1.5 |
| Imagen | `registry.eynes.com.ar/localization/l10n-v19-testing:master-latest` |
| Path | `/home/ari3l/eynes/l10n-v19-testing/` |
| Backup S3 | ❌ (backup_dst vacío) |

## Dominio de negocio

No es un entorno de cliente productivo. Su función es servir como sandbox de desarrollo y QA para la localización argentina en Odoo 19. Los desarrolladores de Eynes instalan aquí versiones `preStable` de `l10n_ar_eynes` (rama `19.0-preStable`) para validar:

- Facturación electrónica AFIP vía WSFE (facturas de venta y compra).
- Punto de Venta electrónico con emisión WSFE desde PdV.
- Percepciones, retenciones y padrones provinciales (ARBA, ARCIBA, SICORE, SIFERE).
- Cierre de ejercicio fiscal y libro IVA.
- DDJJ de IIBB e IVA.
- Remito R (documento de traslado).

El entorno corre en dos perfiles: `test` (con `LIST_DB=true` para múltiples bases) y `prod` (base única `l10n-v19-testing-19-master-prod-prod`). Existe además un perfil `test_evaluaciones` que reutiliza la misma infraestructura para otra base de datos de evaluación.

## Módulos propios (localización Eynes)

Los módulos propios residen en `odoo/custom/src/l10n_ar_eynes/`. No hay módulos de cliente en `private/`.

### l10n_ar_eynes

Módulo principal. Localización contable argentina completa: facturación electrónica AFIP (WSFE, WSFEX, WSFECRED), percepciones y retenciones, cheques, órdenes de pago, libro IVA, IIBB, cierre de ejercicio fiscal, padrón AFIP, exportadores ARBA/ARCIBA/SICORE/SIFERE.

**Modelos propios (nuevos):**

| Modelo | Descripción |
|---|---|
| `wsaa.config` | Configuración del servicio WSAA (certificados AFIP) |
| `afipws.service` | Servicios web AFIP habilitados |
| `wsaa.ta` | Ticket de acceso WSAA |
| `ws.padron.config` | Configuración del WS de padrón AFIP |
| `account.payment.order` | Orden de pago (clientes/proveedores) |
| `account.payment.order.line` | Línea de factura en orden de pago |
| `account.payment.order.issued.check.line` | Línea de cheque emitido en OP |
| `account.payment.order.retention.line` | Línea de retención en OP |
| `account.payment.mode.line` | Modo de pago en OP |
| `account.check` | Cheque (propio/tercero) |
| `account.check.config` | Configuración de chequera |
| `account.fiscal.position` | Posición fiscal AR extendida |
| `account.mapping.fiscal.year.closing` | Mapeo de cuentas para cierre de ejercicio |
| `fiscal.year.closing` | Cierre de ejercicio fiscal |
| `gross.income` | Ingreso bruto (configuración IIBB) |
| `iibb.situation` | Situación de IIBB por jurisdicción |
| `inflation.index` | Índice de inflación (ajuste por inflación) |
| `internal.tax.line` | Línea de impuesto interno |
| `perception_id` / `retention_id` / `retention.move.line` | Percepciones y retenciones |
| `arba.generated.files` | Archivos generados para ARBA |
| `arciba.generated.files` | Archivos generados para ARCIBA |
| `libroiva.generated.files` | Archivos generados para Libro IVA |
| `report.default.jurisdiction.configuration` | Config de jurisdicción para reportes |
| `report.exporter` | Exportador base de reportes |
| `res.document.type` | Tipos de documento AFIP (DNI, CUIT, etc.) |
| `res.voucher.type` | Tipos de comprobante AFIP |
| `afip.big.company` | Configuración de grandes contribuyentes AFIP |

**Modelos extendidos principales:** `account.move`, `account.move.line`, `account.tax`, `account.tax.group`, `account.journal`, `account.chart.template`, `res.partner`, `res.company`, `res.config.settings`, `res.currency`, `res.currency.rate`, `res.city`, `res.country.state`, `res.partner.bank`, `purchase.order`, `sale.order`, `product.template`, `product.product`, `delivery.carrier`, `ir.actions.report`, `ir.attachment`, `ir.ui.menu`

**Wizards destacados:** orden de pago, cambio de moneda, subdiario de impuestos, sincronización AFIP, exportadores ARBA/ARCIBA/SICORE/SIFERE, libro IVA, creación de chequera, acreditación/débito/depósito/rechazo de cheques, cierre de ejercicio, DDJJ IVA e IIBB, libro diario, cancelación de pickings, validación masiva de asientos.

---

### l10n_ar_padron_ws_consumer

Consumidor del WS de padrón AFIP (A5 y A13). Actualiza automáticamente datos fiscales de contactos (CUIT, razón social, domicilio, condición IVA) consultando el padrón de AFIP vía webservice. Incluye cron para actualización periódica y configuración de percepciones/retenciones por defecto según padrón.

**Modelos propios:** ninguno (extiende `res.partner`)  
**Depends:** `l10n_ar_eynes`, `contacts`

---

### l10n_ar_pos_wsfe

Integración del Punto de Venta de Odoo con la facturación electrónica AFIP (WSFE). Permite emitir tickets fiscales y facturas electrónicas directamente desde el PdV con numeración AFIP.

**Modelos extendidos:** `pos.order`, `pos.session`, `pos.config`, `pos.payment`, `account.move`, `account.journal`, `res.partner`, `res.company`  
**Depends:** `l10n_ar_eynes`, `point_of_sale`

---

### l10n_ar_remito_r

Remito de traslado tipo R (documento fiscal argentino para traslado de mercadería). Agrega el reporte del remito sobre los pickings de stock con datos fiscales de la empresa emisora.

**Modelos extendidos:** `stock.picking`, `res.company`  
**Depends:** `l10n_ar_eynes`, `stock`, `contacts`

---

### l10n_ar_taxes_report

DDJJ de Impuestos: genera los reportes de Declaración Jurada de IVA e IIBB (Ingresos Brutos) por jurisdicción.

**Modelos propios:**

| Modelo | Descripción |
|---|---|
| `iibb.ddjj.config` | Configuración de DDJJ IIBB |
| `iibb.ddjj.config.jurisdiction.line` | Línea de jurisdicción en config DDJJ |
| `iva.ddjj.config` | Configuración de DDJJ IVA |

**Wizards:** `iibb.ddjj` (generador reporte IIBB), `iva.ddjj` (generador reporte IVA)  
**Depends:** `l10n_ar_eynes`

---

## Repos externos usados

| Repo | Módulos disponibles |
|---|---|
| `l10n_ar_eynes` (GitLab Eynes, rama `19.0-preStable`) | `l10n_ar_eynes`, `l10n_ar_padron_ws_consumer`, `l10n_ar_pos_wsfe`, `l10n_ar_remito_r`, `l10n_ar_taxes_report` — todos (`*`) |
| `odoomates/odooapps` (19.0) | `accounting_pdf_reports`, `om_account_accountant`, `om_account_asset`, `om_account_budget`, `om_account_daily_reports`, `om_account_followup`, `om_data_remove`, `om_fiscal_year`, `om_hr_payroll`, `om_hr_payroll_account`, `om_recurring_payments` — todos (`*`) |
| `OCA/reporting-engine` (19.0) | `bi_sql_editor`, `report_qweb_element_page_visibility`, `report_xlsx`, `report_xlsx_helper`, `report_xml`, `sql_request_abstract` — todos (`*`) |
| `OCA/server-ux` (19.0 + merge `19.0-mig-multi_step_wizard`) | `base_cancel_confirm`, `base_substate`, `base_technical_features`, `date_range`, `multi_step_wizard` — todos (`*`) |
| `OCA/web` (19.0 + PR #3377) | `web_dialog_size`, `web_environment_ribbon`, `web_favicon`, `web_ir_actions_act_window_message`, `web_notify`, `web_refresher`, `web_remember_tree_column_width`, `web_responsive`, `web_search_with_and` — todos (`*`) |
| `OCA/sign` (**18.0** — pendiente migración) | `sign_oca`, `project_task_sign_oca` — todos (`*`) |
| `otros/month_year_widget` (GitLab Eynes, 19.0) | `month_year_widget` |
| `otros/popup_messages` (GitLab Eynes, 19.0) | `popup_messages` |

## Características del proyecto

- **Propósito exclusivo de testing/desarrollo**: no es un entorno de cliente, no tiene módulos private de negocio.
- **l10n_ar_eynes rama preStable**: usa la rama `19.0-preStable` del repo de localización — los cambios se validan aquí antes de pasar a `ivess19` y `rym19`.
- **OCA/sign en 18.0**: el repo `OCA/sign` está anclado a la rama 18.0 porque la migración a 19.0 aún está pendiente.
- **OCA/server-ux con merge experimental**: se aplica el branch `19.0-mig-multi_step_wizard` de un fork externo (`fvkugit/server-ux`) por encima del origen OCA — migración pendiente upstream.
- **OCA/web con PR en merge**: se incluye el PR #3377 directamente desde `refs/pull/3377/head`, pendiente de merge oficial.
- **Sin backup S3**: `backup_dst` está vacío — no hay backup remoto configurado.
- **Sin módulos de cliente**: el directorio `private/` existe pero está vacío.
- **Doodba v6.1.5** con proxy `other` (sin Traefik nativo, usa proxy inverso externo `inverseproxy_shared`).
- **Whitelist AFIP**: el `devel.yaml` incluye whitelist para `awshomo.afip.gov.ar` (homologación AFIP) — confirma que se prueban los WS de facturación electrónica en entorno homologación.
- **odoomates**: se incluyen módulos de Odoomates (payroll, assets, budget) pero son de apoyo, no el foco principal del entorno.

## Ver también

- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — módulo principal que se itera en este entorno
- [[Proyectos/ivess19|ivess19]] — primer cliente productivo en Odoo 19 con l10n_ar_eynes
- [[Proyectos/rym19|rym19]] — segundo cliente productivo en Odoo 19
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]] — detalles de los WS de facturación electrónica
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]] — padrones y retenciones AR
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Odoo/Odoo 19 - Referencia|Odoo 19 — Referencia]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
