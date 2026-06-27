# Eynes15 (Interno)

Entorno interno de Eynes para la gestión propia de la empresa. Odoo 15 Community, sin Enterprise.

## Stack

| | |
|---|---|
| Odoo | **15.0** |
| Postgres | **13** (alpine, `ghcr.io/tecnativa/postgres-autoconf:13-alpine`) |
| Enterprise | ❌ |
| Doodba | Sí (`registry.eynes.com.ar/eynes/eynes15:master-latest`) |
| Path | `/home/ari3l/eynes/eynes15/` |
| Dominio prod | `eynes15.eynes.com.ar` / `eynes.com.ar` |
| Workers prod | 6 workers + 2 cron threads |

## Dominio de negocio

Eynes15 es el Odoo de uso **interno de Eynes Ingeniería del Software**. No es un cliente externo: es la herramienta con la que el equipo gestiona sus propios proyectos, recursos humanos, liquidaciones de sueldos y CRM comercial.

El flujo central es la **gestión de proyectos con metodología Scrum**: sprints, user stories, tareas con código secuencial, milestones con ítems chequeables, y registro de horas por naturaleza (billable vs interno). Las horas se imputan via timesheets ligadas a proyectos de clientes o tareas internas.

En paralelo corre un stack de **RRHH argentino completo**: liquidación de sueldos con `hr_payroll_community`, integración LSD (Libro de Sueldos Digital AFIP), retenciones de ganancias, préstamos a empleados, exportaciones bancarias para el pago de haberes (Patagonia, Santander, BBVA, BNA), y gestión de licencias y vacaciones conforme a legislación argentina.

La integración con **GitLab** permite que los webhooks de commits y merge requests se registren directamente en Odoo, vinculándose con tareas y empleados para medir actividad de desarrollo.

## Módulos propios

### Grupo: Gestión de Proyectos y Productividad

#### `eynes_project_custom` (`src/custom/`)
Personalización central de la gestión de proyectos Eynes. Extiende `project_scrum` con razones de cambio de estado de tarea, milestones con ítems tipificados y plantillas, integración con helpdesk y ventas.

- **Modelos propios:** `project.task.stage.reason`, `project.task.stage.reason.history`, `project.milestone.item.type`, `project.milestone.item.template`, `project.milestone.item.template.line`, `project.milestone.item`
- **Modelos extendidos:** `project.project`, `project.task`, `project.task.type`, `project.scrum.sprint`, `project.scrum.us`, `helpdesk.ticket`, `sale.order.line`, `mail.activity`, `calendar.event`, `account.analytic.line`, `res.config.settings`
- **Wizards:** `apply.milestone.template.wizard`, `create.task.from.template.wizard`, `project.task.mass_move_stage.wizard`
- **Depends:** `project_scrum`, `web_project_gantt_view`, `helpdesk_mgmt_project`, `gitlab_webhooks`, `sale_project`

#### `eynes_improvements` (`src/otros/`)
Mejoras generales al entorno Eynes 15. Agrega el concepto de "naturaleza de hora" para clasificar imputaciones, versiones de Odoo registradas, y ajustes de calendario para horario laboral en zona horaria Argentina.

- **Modelos propios:** `hour.nature`, `odoo.version`
- **Modelos extendidos:** `project.project`, `project.task`, `account.analytic.line`, `hr.department`, `res.company`, `sale.order.line`, `calendar.event`
- **Depends:** `project`, `project_scrum`, `eynes_project_custom`, `hr_timesheet`, `website`

#### `gitlab_webhooks` (`src/custom/`)
Integración con GitLab CI/CD mediante webhooks. Registra commits y merge requests en Odoo, vinculándolos con proyectos, tareas y empleados. Incluye un modelo de "dev bucket" para agrupar eventos de desarrollo diarios.

- **Modelos propios:** `gitlab.commit`, `gitlab.merge.request`, `gitlab.project`, `dev.task.module.daily.bucket`, `dev.task.module.event`
- **Modelos extendidos:** `project.project`, `project.task`, `hr.employee`, `hr.employee.public`, `account.analytic.line`
- **Wizard:** `dev.bucket.reassign.task.wizard`
- **Depends:** `project`, `project_scrum`, `hr_timesheet`, `calendar`, `analytic`

#### `project_block` (`src/private/`)
Permite bloquear/desbloquear proyectos y tareas con registro histórico de acciones. Impide imputar horas o actividades en proyectos bloqueados.

- **Modelos propios:** `project.block.log`, `project.block.wizard` (wizard)
- **Modelos extendidos:** `project.project`, `project.task`, `account.analytic.line`, `mail.activity`, `res.partner`
- **Depends:** `project`, `hr_timesheet`, `mail`

#### `cost_hour` (`src/custom/`)
Cálculo mensual del costo horario de empleados en USD, con snapshots históricos y logs de auditoría. Genera visualizaciones con Bokeh. Modela el costo real por proyecto integrando gastos operativos, sueldos y horas trabajadas.

- **Modelos propios:** `cost_hour.settings`, `cost_hour.monthly_calc`, `cost_hour.employee_line`, `cost_hour.calc_expense_line`, `cost_hour.operational_expense`, `cost_hour.employee_project_time`, `cost_hour.hours_map`, `cost_hour.log_calculation`, `cost_hour.employee_cost_overview`, `hr.employee.cost_usd_history`
- **Modelos extendidos:** `hr.employee`, `account.analytic.line`
- **Depends:** `hr_payroll_community`, `account`, `project`, `resource`, `web_widget_bokeh_chart`

#### `web_project_gantt_view` (`src/otros/`)
Vista Gantt para proyectos. Repo externo Eynes.

#### `project_dashboard_odoo` (`src/custom/`)
Dashboard detallado para proyectos (Cybrosys Techno Solutions, adaptado).

#### `custom_calendar` (`src/custom/`)
Vista personalizada de calendario para horas laborales de empleados. Parchea el controlador, modelo y popover del calendario estándar mediante assets JS.

- **Depends:** `calendar`, `web`, `hr`

#### `project_scrum` (`src/jvescio/`)
Módulo Scrum para proyectos (fork interno Eynes de OCA/project-agile). Sprints, user stories, códigos de tarea. Base de todo el stack de gestión de proyectos.

### Grupo: RRHH y Liquidación de Sueldos

#### `hr_payroll_base_config` (`src/aconcagua/`)
Configuración base para liquidación de sueldos en Argentina. Define estructuras salariales, membresías sindicales, líneas de recibo extendidas, y gestión de nómina en lote. Módulo core del stack de payroll.

- **Modelos propios:** `hr.payroll.base.config`, `hr.union.membership`, `hr.employee.diary.line`
- **Modelos extendidos:** `hr.contract`, `hr.employee`, `hr.salary.rule`, `hr.payslip`, `hr.payslip.worked_days`, `hr.payslip.input`, `hr.payslip.run`, `hr.payslip.line`, `res.partner.bank`, `res.company`
- **Depends:** `hr_payroll_community`, `hr_base_custom`
- **Nota:** el manifest declara versión `12.0.0.0.0` pero corre en 15.0 (legacy portado)

#### `hr_payroll_import` (`src/longportARG/`)
Importación de conceptos extras y días trabajados en liquidaciones. Soporta importación SIRADIG, conceptos extra, embargos y tipos de contrato complementarios. Base para exportaciones bancarias.

- **Modelos propios:** `hr.payroll.extra.concept`, `hr.contract.embargo`, `hr.union.membership`, `hr.complement.contract.type`
- **Modelos extendidos:** `hr.contract`, `hr.employee`, `hr.payslip`, `hr.payslip.worked_days`, `hr.payslip.input`, `hr.payslip.run`, `hr.retention.deduction`, `hr.retention.deduction.employee`, `hr.payroll.structure`, `hr.salary.rule`, `ir.ui.menu`
- **Wizards:** `charge.employee`, `charge.employee.wizard.sucessfull`, `hr.payroll.extra.concept.import`
- **Depends:** `hr_payroll_community`, `hr_payroll_base_config`, `l10n_ar_hr_retentions`

#### `l10n_ar_lsd` (`src/otros/`)
Libro de Sueldos Digital (LSD) para presentación AFIP. Configura situaciones de revista, condiciones LSD, tipos de modalidad contractual, obras sociales y mapeo de estructuras salariales a reglas LSD.

- **Modelos propios:** `lsd.configuration`, `lsd.configuration.struct.type`, `lsd.struct.type.rules.map`, `lsd.condition`, `lsd.magazine.situation`, `lsd.presentation`, `health.insurance`, `modality.contract`, `hr.contract.activity`
- **Modelos extendidos:** `hr.employee`, `hr.contract`, `hr.payslip`, `hr.leave`, `hr.leave.type`, `hr.payroll.structure`, `hr.union.membership`
- **Depends:** `hr_holidays`, `hr_payroll_community`

#### `l10n_ar_hr_retentions` (`src/hr-localization/`)
Retenciones de ganancias (4ta categoría) para liquidación de sueldos argentina. Modela escalas, zonas, deducciones personales, cargas de familia y log de cálculos.

- **Modelos propios:** `hr.retention.zone`, `hr.retention.scale`, `hr.retention.application`, `hr.retention.deduction`, `hr.retention.deduction.employee`, `hr.retention.deduction.log`, `hr.retention.deduction.log.line`, `hr.retention.personal.deduction`, `hr.employee.family.responsibilities`
- **Modelos extendidos:** `hr.employee`, `hr.payslip`, `hr.payroll.base.config`
- **Depends:** `hr`, `hr_payroll_base_config`

#### `l10n_ar_hr_bank_exportations` (`src/otros/`)
Exportaciones bancarias para pago de haberes. Genera archivos para Banco Patagonia (xlsx), Santander (xlsx), BBVA (txt), BNA (txt) y BNA-GT (txt). Registra historial de exportaciones.

- **Modelos propios:** `bank.exports`, `bank.constants`
- **Modelos extendidos:** `hr.employee`, `hr.payslip`, `res.partner.bank`, `impound.balance.lines`
- **Wizards:** `export.wizard`, `hr.no.payslips.message`, `hr.status.exportation.message`, `hr.no.loans.message`
- **Depends:** `hr_payroll_community`, `hr_payroll_import`, `hr_employee_loans`

#### `l10n_ar_f1357` (`src/otros/`)
Formulario AFIP 1357 (certificado de remuneraciones y retenciones). Depends: `hr_payroll_base_config`.

#### `l10n_ar_hr_payroll_bank_report` (`src/otros/`)
Reportes bancarios de nómina.

#### `l10n_ar_hr_payslip_search_fix` (`src/otros/`)
Fix de búsqueda en recibos de sueldo.

#### `hr_payslip_improvements` (`src/hr/`)
Mejoras a recibos de sueldo: extiende `hr.payslip`, `hr.payslip.line`, `hr.salary.rule`.

#### `hr_payroll_error_message` (`src/hr/`)
Mensajes de error descriptivos en reglas salariales. Extiende `hr.salary.rule`.

#### `hr_employee_loans` (`src/hr/`)
Préstamos a empleados con seguimiento de cuotas y métodos de pago. Integrado con payroll para descuento automático.

- **Modelos propios:** `hr.employee.loans`, `hr.employee.loans.line`, `hr.employee.loans.payment.method`
- **Modelos extendidos:** `hr.employee`, `hr.payslip`, `res.config.settings`
- **Wizard:** `hr.extra_concept`
- **Depends:** `hr`, `hr_payroll_import`

#### `hr_employee_seniority` (`src/private/`)
Seguimiento de antigüedad y plan de carrera de empleados. Agrega campos de antigüedad en empleado y contrato.

- **Modelos propios:** `hr.seniority`, `hr.career.plan`
- **Modelos extendidos:** `hr.employee`, `hr.contract`
- **Depends:** `hr`, `hr_contract`

#### `hr_base_custom` (`src/hr/`)
Personalizaciones base de RRHH. Extiende `hr.employee` y `res.partner.bank`.

#### `hr_payroll_addons` (`src/otros/`)
Paquete con tres módulos comunitarios de payroll (Cybrosys Techno Solutions): `hr_payroll_community` (nómina community para Odoo 15), `hr_contract_types` (tipos de contrato), `hr_payroll_account_community` (asiento contable de nómina).

### Grupo: Licencias y Ausencias

#### `holidays_assignment` (`src/hr/`)
Asignación masiva de licencias y vacaciones. Wizards para asignar días a múltiples empleados, con notificaciones.

- **Modelos extendidos:** `hr.leave.allocation`, `hr.leave.type`, `hr.leave`, `bi.sql.view`
- **Wizards:** `holidays.assignment`, `holidays.assignment.notify`, `massive.leave.assignment`, `massive.license.assignment`
- **Depends:** `hr_holidays_allocation_max`, `hr_payroll_base_config`, `bi_sql_editor`

#### `hr_holidays_allocation_max` (`src/hr/`)
Límite máximo configurable de días asignables por tipo de licencia. Extiende `hr.leave.type` y `hr.leave.allocation`.

#### `hr_holidays_extend` (`src/hr/`)
Extensiones generales a licencias. Extiende `hr.leave.type` y `hr.leave`.

#### `hr_holidays_holidays` (`src/hr/`)
Gestión de feriados en ausencias. Incluye wizard para fines de semana y feriados interrumpidos.

- **Modelos extendidos:** `hr.leave`, `hr.leave.type`, `hr.leave.allocation`
- **Wizards:** `hr.leave.weekend`, `hr.leave.weekend.line`, `hr.interrupted.holidays`
- **Depends:** `hr_contract`, `hr_holidays_extend`, `hr_holidays_public`

#### `hr_holidays_exclude_weekend` (`src/hr/`)
Opción en tipos de licencia para excluir fines de semana/días de descanso del cómputo. Extiende `hr.leave`, `hr.leave.type`, `resource.calendar`.

### Grupo: Herramientas y Utilidades

#### `data_merger` (`src/private/`)
Wizard genérico para fusionar registros duplicados de cualquier modelo. Usa introspección SQL de foreign keys para reasignar referencias.

- **Modelos extendidos:** `ir.model`
- **Wizard:** `data.merger.wizard`
- **Depends:** `base`

#### `popup_messages` (`src/otros/`)
Módulo utilitario para crear wizards de mensajes emergentes personalizados. Usado como dependencia por otros módulos para alertas en flujos.

#### `month_year_widget` (`src/otros/`)
Widget de campo fecha que muestra solo mes y año (sin día). De Alliantum.

#### `heldesk_customization` (`src/custom/`)
Personalización menor de helpdesk: plantillas de vistas para `helpdesk.ticket`. Depends: `helpdesk_mgmt`.

### Grupo: CRM

#### `crm` (`src/otros/`)
Colección de módulos OCA de CRM adaptados (repo `bfacu/crm`). Incluye: `crm_phonecall` (llamadas telefónicas como modelo propio), `crm_won_reason` (razones de ganado), `crm_location`, `crm_industry`, `crm_project_task`, `crm_partner_assign`, `crm_multicompany_reporting_currency`, entre otros. Aproximadamente 20 submódulos.

## Repos externos usados

| Repo | Módulos/contenido |
|---|---|
| `jvescio/project_scrum` | `project_scrum` — Scrum para proyectos |
| `OCA/web` | Todo (web widgets) |
| `OCA/helpdesk` | Todo (`helpdesk_mgmt`, `helpdesk_mgmt_project`) |
| `OCA/timesheet` | Todo (mejoras de timesheets) |
| `OCA/contract` | Todo (contratos recurrentes) |
| `OCA/social` | Todo (notificaciones, email marketing) |
| `OCA/hr-holidays` | Todo (`hr_holidays_public`, etc.) |
| `OCA/reporting-engine` | Todo (Jasper, QWeb reports) |
| `OCA/account-financial-reporting` | Todo (reportes financieros) |
| `OCA/account-financial-tools` | Todo |
| `OCA/server-tools` | Todo |
| `OCA/server-ux` | Todo |
| `OCA/bank-statement-import` | Todo |
| `OCA/account-reconcile` | Todo |
| `OCA/website` | Todo |
| `OCA/project` | Todo (`project_task_code`, `project_task_stage_state`) |
| `localization/l10n_ar_eynes` | `l10n_ar_eynes`, `l10n_ar_padron_ws_consumer`, `l10n_ar_pos_wsfe`, `l10n_ar_reconciliation`, `l10n_ar_remito_r` |
| `localization/l10n_ar_padron_ws` | `l10n_ar_padron_ws_importer` |
| `hr-localization` | `l10n_ar_hr_retentions` |
| `mmeldi/web_widget_ckeditor` | `web_widget_ckeditor` |
| `odoomates/odooapps` | `project_scrum` (fork), `task_check_list`, `om_hr_payroll`, y otros módulos OdooMates |
| `JasperReports` | `jasperreports_odoo` |
| `otros/design-themes` | Temas de diseño (odoo/design-themes) |
| `otros/crm` | Colección CRM OCA (bfacu fork) |

## Características del proyecto

- **Entorno interno Eynes**: no es un cliente externo, es la operatoria propia de la empresa
- **Integración GitLab**: webhooks sincronizan commits y MRs con tareas Odoo en tiempo real
- **Stack payroll Argentina completo**: `hr_payroll_community` + retenciones + LSD + exportaciones bancarias (Patagonia, Santander, BBVA, BNA, BNA-GT) + SIRADIG
- **Metodología Scrum**: sprints, user stories, Gantt, burndown, razones de cambio de estado de tarea
- **Costo horario USD**: módulo propio `cost_hour` para calcular y auditar el costo real por empleado y proyecto (con gráficos Bokeh)
- **`hr_payroll_base_config` portado de v12**: el manifest declara `12.0.0.0.0` pero funciona en 15.0 — código legacy sin actualizar versión
- **Sin backup S3** documentado
- **Dominio productivo**: `eynes15.eynes.com.ar` y `eynes.com.ar`
- **Patches al core de Odoo**: `use_builtins_rpc.patch` y `resource.patch` aplicados vía `shell_command_after` en repos.yaml
- **`hr_payroll_community`** en lugar de módulo Enterprise: usa la versión comunitaria de payroll (Cybrosys Techno Solutions)
- **`l10n_ar_padron_ws`**: consulta al padrón AFIP (ARCA) para validación de CUIT/contribuyentes

## Ver también

- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]]
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]
- [[Odoo/Odoo 15 - Referencia|Odoo 15 — Referencia]]
- [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
