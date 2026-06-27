# YPF 17

## Stack

| | |
|---|---|
| Odoo | **17.0** |
| Postgres | **15** |
| Enterprise | ❌ |
| Doodba | **v7.0.0** (el más actualizado en v17) |
| Path | `/home/ari3l/eynes/ypf17/` |

## Dominio de negocio

Sistema integral de **gestión de horas y facturación de servicios RRHH a YPF**. El flujo central:

```
Plan Anual (dotación presupuestada por posición/UTE/período)
    ↓
Empleados registran horas mensuales por período
    ↓
Supervisores/delegados aprueban
    ↓
Horas aprobadas → facturación a YPF
    ↓
Reportes consolidados por UTE / posición / categoría
```

Conceptos clave:
- **UTE** (Unión Transitoria de Empresas): estructura de negocio de YPF. Todo está organizado por UTEs.
- **Unidad Organizativa** (`organizational.unit`): centro de costo mapeado a SIGEO (SAP de YPF).
- **Posición** (`hr.position`): rol dentro de la UTE (ej. "Técnico Especialista").
- **Período** (`date.period`): mes contable. El sistema bloquea modificaciones en períodos cerrados.
- **SIGEO**: sistema SAP externo de YPF que sincroniza UOs y empleados vía WS.

---

## Módulos propios (`src/YPF/`)

Organizados por capa funcional. Las dependencias van de arriba hacia abajo.

---

### Capa 1 — Infraestructura base

#### `base_period`
Añade el concepto de **período mensual contable** al stack Odoo. Sin esto, nada más funciona.

- **Modelos**: `date.period` (año/mes, state: open/closed), `account.fiscal.year`
- Extiende: `account.move`, `stock.inventory`
- Permite bloquear un período para evitar asientos contables/imputaciones retroactivas

#### `base_period_ypf`
Extensión YPF sobre `base_period`. Agrega configuración por roles y lógica de cierre YPF-específica.

- **Modelos**: extensiones de `date.period`, `account.fiscal.year`, `res.config.settings`
- Depende de: `base_period`, `base_users_role`, `basic_auditlog`, `hr_extended`

#### `base_users_role`
Sistema de **roles de usuario** configurables. En YPF los permisos se manejan por roles, no por grupos de Odoo directamente.

- **Modelos**: `res.users.role`, extiende `res.groups`, `res.users`
- Descripción: "Base module to config roles"

#### `basic_auditlog`
Auditoría básica de cambios en registros. Registra quién cambió qué y cuándo.

- **Modelos**: `basic.auditlog`, `basic.auditlog.type`, `basic.log.crud`, extensión genérica de modelos

---

### Capa 2 — Autenticación

#### `auth_sso`
Single Sign-On para los usuarios YPF (integración con el sistema de autenticación corporativo).

- **Modelos**: `sso.config`, extiende `res.users`
- Depende de: `base`, `base_setup`

---

### Capa 3 — RRHH extendido

#### `hr_extended`
Extensión core de RRHH. Define los conceptos YPF que todos los otros módulos usan.

- **Modelos propios**:
  - `organizational.unit` — unidad organizativa (OU / centro de costo)
  - `allowed.organizational.unit` — OUs habilitadas por usuario
  - `hr.position` — posición dentro de la UTE (rol funcional)
  - `hr.category` — categoría de empleado (Profesional, Técnico, etc.)
  - `account.sector` — sector contable
  - `rejected.position` — posiciones rechazadas en flujos de aprobación
- Extiende: `hr.employee`, `analytic.account`, `res.users`
- Wizards: `import.ceco.wizard`, `reviewed.wizard`

#### `hr_extended_ypf`
Personalización YPF sobre `hr_extended`. Campos y lógica específica del cliente.

- Extiende: `hr.employee`, `hr.leave`, `res.users`
- Depende de: `hr_extended`, `user_control`

#### `hr_holidays_custom`
Licencias/ausencias personalizadas con aprobación por roles YPF.

- **Modelos**: extiende `hr.leave`, `resource`; agrega `not.allowed.leaves`
- Wizard: `hr.leave.import.wizard` (carga masiva de ausencias)
- Depende de: `hr`, `hr_extended`, `hr_holidays`, `hr_holidays_public`, `base_users_role`

#### `hr_timesheet_control`
Control del estado de los timesheets por período. Maneja el historial de empleados y bloqueos.

- **Modelos**: `hr.employee.history`, extiende `date.period` (con estado por empleado), extiende `hr.employee`
- Descripción: "Control of Timesheets"
- Depende de: `base_period_ypf`, `hr_holidays_public`, `base_users_role`

---

### Capa 4 — Organigrama

#### `org_chart_employee`
Modelo base para el organigrama de empleados YPF.

- **Modelos**: `org.chart.employee`
- Depende de: `hr`

#### `org_chart_extended`
Extiende el organigrama con datos de horas y roles YPF.

- Extiende: `hr.employee`, `hr.employee.hours`, `org.chart.employee`, `res.users.role`
- Depende de: `base`, `hr_employee_hours`, `org_chart_employee`

---

### Capa 5 — Posiciones en UTEs

#### `ute_position_rules`
Reglas que determinan cómo se computan los detalles de las posiciones dentro de cada UTE por período.

- **Modelos propios**: `ute.position.rule`, `ute.position.rule.line`
- Extiende: `date.period`, `hr.employee.history`, `hr.employee`, `organizational.unit`
- Descripción: "Rules to compute details of ute positions"
- Depende de: `hr_extended_ypf`, `base_period`, `hr_timesheet_control`

---

### Capa 6 — Horas de Empleados (módulo central)

#### `hr_employee_hours`
**El módulo más importante del proyecto.** Gestiona el registro, aprobación y consolidación de horas trabajadas por empleado por período.

- **Modelos propios**:
  - `hr.employee.hour` — registro mensual de horas de un empleado (1 por empleado × período)
  - `hr.employee.hour.line` — línea de detalle (tipo de hora, cantidad)
  - `hr.employee.period.hour` — horas consolidadas por período
  - `hr.employee.hour.line.pivot` — vista pivot de horas
  - `annual.plan.line` — líneas del plan anual
  - Extiende: `annual.plan`, `date.period`, `hr.employee`, `resource`, `res.partner`
- **Wizards** (11):
  - `annual.plan.wizard` — carga/edición del plan anual
  - `approve.hours.wizard` — aprobación masiva
  - `copy.timesheet.wizard` — copia de timesheets entre períodos
  - `date.period.wizard` — gestión de períodos
  - `dismiss.timesheet.wizard` — rechazar timesheets
  - `import.hours.wizard` — importación masiva de horas
  - `rejection.hours.wizard` — gestión de rechazos
  - `report.consolidated.utes.wizard` — reporte consolidado por UTEs
  - `report.dossier.wizard` — legajo de empleado
  - `report.equivalent.person.wizard` — reporte de personas equivalentes
  - `to.draft.wizard` — revertir a borrador
- Depende de: `web`, `hr_extended`, `base_period_ypf`, `basic_auditlog`, `base_users_role`, `web_widget_x2many_2d_matrix`, `controller_report_xls`, `report_qweb_custom_renderer`, `report_qweb_weasyprint_renderer`, `hr_timesheet_control`, `ute_position_rules`, `hr_holidays_custom`

#### `hr_timesheet_adjustments`
Ajustes sobre los timesheets aprobados (correcciones, rectificativas).

- Extiende: `hr.employee.hours`
- Wizards: `copy.timesheet.wizard`, `timesheet.adjustment.wizard`
- Depende de: `hr_employee_hours`, `org_chart_extended`

#### `delegate_timesheet`
Permite a un empleado delegar la carga de sus horas a otro (ej. jefe carga por su equipo).

- Extiende: `hr.employee.hour`
- Wizard: `modify.delegates.wizard`
- Depende de: `base`, `hr`, `hr_extended`, `hr_employee_hours`, `org_chart_extended`

---

### Capa 7 — Plan Anual

#### `annual_plan`
El módulo más complejo del proyecto. Gestiona la **planificación anual de dotación**: cuántos empleados por categoría/posición/UTE se presupuestan para el año.

- **Modelos propios** (13):
  - `plan.annual` — cabecera del plan anual
  - `plan.ute` — plan por UTE
  - `timesheet.pa` — timesheet del plan anual
  - `timesheet.pa.delta` — diferencias entre plan y ejecución real
  - `timesheet.pa.snapshot` — snapshot del estado del plan en un momento
  - `plan.annual.category.rate` — tasas por categoría
  - `plan.annual.charger.delegate` — delegados de carga del plan
  - `plan.annual.employee.data` — datos de empleados en el plan
  - `plan.annual.exchange.rate` — tipos de cambio del plan
  - `plan.annual.holiday` — feriados considerados en el plan
  - `plan.annual.leave.hours` — horas de licencia planificadas
  - `plan.annual.ute` — UTEs incluidas en el plan
  - `annual.plan.team.line` — líneas de equipo
- **Wizards** (18): gestión completa de importación, aprobación, snapshots, delta, etc.
- Depende de: `hr_employee_hours`, `report_xlsx`

---

### Capa 8 — Facturación de horas

#### `hr_hours_to_invoice`
Transforma las horas aprobadas en **líneas de factura** para emitir a YPF. El puente entre RRHH y contabilidad.

- **Modelos propios**:
  - `hr.hours.to.invoice` — lote de horas a facturar
  - `hr.hours.to.invoice.line` — línea individual
  - `partner.ute.position.group` — agrupación partner/UTE/posición para facturación
- Extiende: `account.account`, `account.sector`, `hr.employee.hour`, `hr.employee`, `res.config.settings`, `res.partner`, `res.users`
- Wizards: `create.hours.to.invoice.wizard`, `report.before.invoice.wizard`, `report.invoice.wizard`
- Descripción: "Employees Extended"
- Depende de: `ute_position_rules`, `hr_timesheet_adjustments`

#### `hr_generic_report`
Reportes genéricos de RRHH (exportación de datos de horas en formato estándar).

- Reportes: `report.hr_generic_report`
- Depende de: `hr_hours_to_invoice`

---

### Capa 9 — Control de dotación

#### `employee_hiring_control`
Control de contrataciones: qué empleados están autorizados a ser contratados en cada período/UTE.

- **Modelos**: `employee.hiring.control`, `employee.hiring.import.wizard` (+ línea)
- Depende de: `base`, `hr`, `base_period_ypf`, `hr_employee_hours`, `base_users_role`, `emergency_role_ypf`

#### `category_load_by_file`
Carga masiva de categorías de empleados desde archivo Excel/CSV.

- **Modelos**: `hr.category.load.file.wizard` (+ línea)
- Depende de: `hr_extended`, `hr_timesheet_control`

#### `employee_load_by_file`
Carga masiva de empleados desde archivo. Integra con SIGEO para validación.

- **Modelos**: `hr.employee.load.file.wizard` (+ línea), extiende `res.partner`
- Depende de: `hr_extended_ypf`, `base_users_role`, `hr_timesheet_control`, `org_chart_extended`, `ws_sigeo_ypf`

---

### Capa 10 — Usuarios

#### `user_control`
Control de creación y gestión de usuarios YPF. Aplica restricciones adicionales sobre `res.users`.

- Extiende: `hr.employee`, `res.users`
- Depende de: `hr_extended`, `base_users_role`, `basic_auditlog`, `mail`

---

### Capa 11 — Renderizado de reportes

#### `report_qweb_custom_renderer`
Módulo base para renderizado de PDFs alternativo (no wkhtmltopdf).

- Extiende: `ir.actions.report` + controller HTTP
- Descripción: "Base module for non-wkhtmlpdf report rendering"
- Depende de: `base`

#### `report_qweb_weasyprint_renderer`
Implementa **WeasyPrint** como motor de renderizado de PDFs en lugar de wkhtmltopdf.

- Descripción: "Use WeasyPrint to create PDFs"
- Depende de: `report_qweb_custom_renderer`, `web`
- > Reemplaza wkhtmltopdf. Los reportes QWeb se renderizan con WeasyPrint. Útil para control más preciso sobre CSS y HTML moderno.

#### `controller_report_xls`
Controlador HTTP para descarga de reportes XLS generados con `report_xlsx`.

- Archivos: `main.py` (controller), `xfstyle.py` (estilos XLS)
- Depende de: `report_xlsx` (OCA)

---

### Capa 12 — Frontend y controllers

#### `web_hierarchy_ypf`
Vista jerárquica YPF para visualizar estructura organizativa.

- Depende de: `hr`, `web_hierarchy`, `hr_org_chart`

#### `controllers_ypf`
Controllers HTTP YPF para endpoints personalizados de RRHH.

- Controllers: `hr_employee_hours`, `hr_leave_controller`
- Depende de: `base`, `hr_holidays_custom`, `basic_auditlog`, `hr_extended_ypf`

---

### Capa 13 — Integraciones externas

#### `ws_sigeo_ypf`
Integración con **SIGEO**, el sistema SAP externo de YPF. Sincroniza unidades organizativas y empleados.

- **Modelos**: `ws.sigeo.config` (configuración del WS), `organizational.unit.sigeo.error`
- Extiende: `organizational.unit`, `res.currency`
- Descripción: "Connection to sigeo interfaces"
- Depende de: `base`, `base_users_role`, `hr_extended`, `basic_auditlog`

#### `wsmail_ypf`
Web service de correo YPF. Customiza el envío de mails a través del servidor de correo corporativo YPF.

- Extiende: `ir.mail_server`, `mail.mail`, `mail.template`
- Descripción: "YPF Web Service of Mail"
- Depende de: `hr`, `base_users_role`, `mail`

---

### Capa 14 — Módulos integradores / testing

#### `emergency_role_ypf`
Módulo agregador que instala el set completo de roles de emergencia. Depende de prácticamente todos los módulos del proyecto. Se usa para acceso de administración en situaciones de emergencia.

#### `integration_testing`
Módulo agregador para tests de integración. Depende de todos los módulos principales. Solo para entornos de testing.

---

## Módulos en `src/otros/` (compartidos, no YPF-específicos)

| Módulo | Qué hace |
|---|---|
| `display_import_button` | Muestra el botón "Importar" en vistas de lista (ocultado por defecto en algunos grupos) |
| `partner_mail_notification` | Notificaciones por mail a partners en eventos específicos |
| `web_field_tooltip` | Agrega soporte de tooltips en campos de formularios web |

---

## Repos OCA usados

| Repo | Módulos usados |
|---|---|
| `OCA/hr` | `hr_employee_firstname` |
| `OCA/hr-holidays` | `hr_holidays_public` |
| `OCA/reporting-engine` | `report_xlsx` |
| `OCA/web` | `web_widget_x2many_2d_matrix` |

---

## Arquitectura del sistema — dependencias simplificadas

```
basic_auditlog  base_users_role  base_period
       └───────────────┴──────────────┘
                       │
              base_period_ypf
                       │
          ┌────────────┼────────────────┐
   hr_extended   hr_timesheet_control  auth_sso
          │
   hr_extended_ypf ── user_control
          │
   ute_position_rules ── hr_holidays_custom ── org_chart_employee
                                                      │
                                            org_chart_extended
                       │
   hr_employee_hours (CENTRAL) ──── annual_plan
          │
   ┌──────┼──────────────────┐
delegate  hr_timesheet_  employee_hiring_control
_timesheet adjustments
                │
   hr_hours_to_invoice ── hr_generic_report
          │
   employee_load_by_file ── category_load_by_file
          │
   ws_sigeo_ypf    wsmail_ypf    controllers_ypf
          │
   emergency_role_ypf (todo)
```

---

## Módulos más complejos (para estimar esfuerzo)

| Módulo | Complejidad | Por qué |
|---|---|---|
| `annual_plan` | ★★★★★ | 13 modelos + 18 wizards, lógica de snapshots y deltas |
| `hr_employee_hours` | ★★★★★ | Módulo central con 11 wizards, depende de todo |
| `hr_hours_to_invoice` | ★★★★ | Puente RRHH ↔ contabilidad, agrupaciones complejas |
| `ute_position_rules` | ★★★★ | Reglas de cómputo por período/UTE/posición |
| `hr_extended` | ★★★ | Base de todos los otros, cambiar con cuidado |
| `ws_sigeo_ypf` | ★★★ | Integración externa, rompe si SIGEO cambia su API |

---

## Características del proyecto

- El proyecto tiene `CLAUDE.md` propio en `odoo/custom/src/`
- **Sin** [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — notable excepción (YPF no factura electrónicamente desde Odoo)
- Usa **WeasyPrint** en lugar de wkhtmltopdf para todos los PDFs
- Doodba v7.0.0 (la versión más nueva entre todos los proyectos v17)
- Sin módulos Enterprise (todo es Community + custom)
- El flujo de aprobación usa un sistema propio con `base_users_role` (no `base_tier_validation`)

## Ver también

- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
