# Odoomates — OdooApps

> Repo: https://github.com/odoomates/odooapps
> Versiones: soporta 14, 15, 16, 17, 18 (rama por versión)
> Usado en: aceros21, diesel, eynes15, francoparma, imoberdof, ivess19, l10n-v19-testing, macro17

**Odoomates** ofrece reimplementaciones libres de módulos Enterprise de Odoo. La principal ventaja es reemplazar funcionalidades Enterprise costosas con alternativas Community-friendly.

---

## Agregar al proyecto

```yaml
# repos.yaml
./odoomates:
  remotes:
    origin: https://github.com/odoomates/odooapps.git
  merges:
    - origin 17.0
  target: origin 17.0
```

```yaml
# addons.yaml — habilitar todo o selectivo
odoomates:
  - "*"
# o específico:
odoomates:
  - om_account_budget
  - om_hr_payroll
```

---

## Módulos disponibles (clonados localmente)

### Contabilidad

| Módulo | Qué hace | Equivalente Enterprise |
|---|---|---|
| `om_account_budget` | Presupuestos contables con seguimiento | `account_budget` (Enterprise) |
| `om_account_daily_reports` | Reportes diarios de caja y movimientos | - |
| `om_account_followup` | Seguimiento de facturas vencidas | `account_followup` (Enterprise) |
| `om_fiscal_year` | Años fiscales | nativo en Enterprise |
| `om_account_bank_statement_import` | Importación de extractos bancarios | - |
| `accounting_pdf_reports` | Reportes PDF: diario, mayor, balance | - |
| `om_account_accountant` | Módulo de contabilidad extendido | `account_accountant` (Enterprise) |

### RRHH y Nómina

| Módulo | Qué hace | Equivalente Enterprise |
|---|---|---|
| `om_hr_payroll` | Nómina completa | `hr_payroll` (Enterprise) |
| `om_hr_payroll_account` | Integración nómina-contabilidad | `hr_payroll_account` (Enterprise) |

### Ventas y Pagos

| Módulo | Qué hace |
|---|---|
| `om_recurring_payments` | Pagos recurrentes / domiciliaciones |
| `om_credit_limit` | Límite de crédito por cliente |
| `om_mass_confirm_cancel` | Confirmar/cancelar registros en masa |

### POS y Otros

| Módulo | Qué hace |
|---|---|
| `om_pos_service_charge` | Cargo de servicio en POS |
| `om_hospital` | Módulo de gestión hospitalaria |
| `om_data_remove` | Herramienta para limpiar datos del sistema |
| `task_check_list` | Checklists en tareas de proyecto |

---

## Cuándo usar Odoomates

| Situación | Recomendación |
|---|---|
| Cliente sin Enterprise necesita presupuestos | `om_account_budget` |
| Cliente sin Enterprise necesita nómina | `om_hr_payroll` + `om_hr_payroll_account` |
| Necesita seguimiento de deudores | `om_account_followup` |
| Reportes básicos de caja/diario | `om_account_daily_reports` + `accounting_pdf_reports` |
| Límite de crédito sin Enterprise | `om_credit_limit` |

---

## Consideraciones

- **Calidad variable**: algunos módulos son maduros, otros básicos. Revisar el código antes de usar en producción.
- **Mantenimiento**: el repo se actualiza pero no siempre a la misma velocidad que Odoo. Verificar compatibilidad de versión.
- **Soporte de nómina AR**: `om_hr_payroll` es la base sobre la que `hr-localization` (Eynes) agrega la lógica argentina.
- **No es OCA**: sin proceso formal de revisión de código. Más flexible pero menos garantía de calidad.

---

## Ver también

- [[OCA - Repositorios y Módulos]] — alternativa más revisada
- [[CybroOdoo - CybroAddons]] — otro proveedor de módulos gratuitos
- [[Proyectos/eynes15]] · [[Proyectos/aceros21]] — proyectos que usan odoomates activamente
