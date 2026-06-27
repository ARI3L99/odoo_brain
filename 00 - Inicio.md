# Cerebro Odoo — Eynes

Vault de conocimiento técnico Odoo para el equipo Eynes.

## Entornos y Proyectos

### [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
Todos los clientes, versiones Odoo, estado. 14 entornos mapeados.

### [[Migraciones/doomigrate|doomigrate — Migración de datos entre versiones]]
Extracción XML-RPC → transformación → escritura ORM. config.py, MODELS_CONFIG, relaciones, checkpoints, recetas.

### Guías de migración por versión

| Salto | Dificultad | Cambio más crítico |
|---|---|---|
| [[Migraciones/v12-a-v13\|v12 → v13]] | Baja | `ir.values` eliminado, `@api.multi` deprecado |
| [[Migraciones/v13-a-v14\|v13 → v14]] | **Alta** | `@api.multi` eliminado, `account.invoice` eliminado |
| [[Migraciones/v14-a-v15\|v14 → v15]] | Media | Analytic changes, OWL introducido |
| [[Migraciones/v15-a-v16\|v15 → v16]] | Media | `analytic_distribution` JSON, `name_get()` deprecado |
| [[Migraciones/v16-a-v17\|v16 → v17]] | **Alta** | `attrs=` eliminado, OWL 2, `name_get()` eliminado |
| [[Migraciones/v17-a-v18\|v17 → v18]] | Media | `<tree>` eliminado, ES modules obligatorio |
| [[Migraciones/v18-a-v19\|v18 → v19]] | Media | Python 3.12, PostgreSQL 17 |

### [[Infraestructura/Doodba - Entornos Eynes|Doodba — Entornos Eynes]]
Setup, repos.yaml, addons.yaml, comandos frecuentes. Versiones por proyecto.

### [[Infraestructura/Comandos Frecuentes|Comandos Frecuentes]]
inv start/stop/restart, docker compose, doorestore, git, mgitstatus, ncdu. Con frecuencias reales del historial.

### [[Infraestructura/doorestore - Guía Completa|doorestore — Guía Completa]]
CLI para restaurar bases Odoo desde Google Drive, S3 o archivo local. auto_clean.sql, modos, opciones, errores.

### [[Plan de Capacitación|Plan de Capacitación — Stack Eynes]]
6 días. Infraestructura → Desarrollo → Localización Argentina → OWL Frontend. Con checklists por ejercicio.

## Por Versión Odoo

### [[Odoo/Odoo 11 - Referencia|Odoo 11]] · [[Proyectos/kasch|kasch]]
Legado. Postgres 10 EOL. Doble localización AR + CO.

### [[Odoo/Odoo 12 - Referencia|Odoo 12]] · [[Proyectos/rafaela12|rafaela12]] · [[Proyectos/rafaela-ventas|rafaela-ventas]] · [[Proyectos/serivet|serivet]]
Legado. account.invoice todavía existe. Pentaho Reports. muk-it DMS.

### [[Odoo/Odoo 15 - Referencia|Odoo 15]] · [[Proyectos/eynes15|eynes15]] · [[Proyectos/imoberdof|imoberdof]]
account.move activo. @api.multi eliminado. l10n_ar_eynes maduro.

### [[Odoo/Odoo 17 - Referencia|Odoo 17]] · [[Proyectos/aceros21|aceros21]] · [[Proyectos/diesel|diesel]] · [[Proyectos/francoparma|francoparma]] · [[Proyectos/macro17|macro17]] · [[Proyectos/ypf17|ypf17]]
Versión principal. Owl 2. attrs→inline. Enterprise en aceros21 y francoparma.

### [[Odoo/Odoo 19 - Referencia|Odoo 19]] · [[Proyectos/ivess19|ivess19]] · [[Proyectos/rym19|rym19]] · [[Proyectos/l10n-v19-testing|l10n-v19-testing]]
Versión más nueva. Python 3.12. Postgres 17-18. l10n_ar_eynes portado.

## Localización Argentina

### [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes — Módulo Propio]]
Sub-módulos, estructura, flujo WSFE, qué entornos lo usan.

### [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]]
Autenticación, facturación electrónica, tablas AFIP, parsing.

### [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]
Cálculo, escalas, alícuotas, exportadores SICORE/SIFERE/ARBA/ARCIBA.

## Repos y Módulos Externos

> **[[Antes de Desarrollar|⚠ Antes de Desarrollar — Checklist de módulos existentes]]** — leer esto primero.

### [[Repos Externos/OCA - Repositorios y Módulos|OCA — Repositorios y Módulos]]
35+ repos. Reporting, server-ux, web widgets, contabilidad, stock, RRHH, manufactura. La fuente principal.

### [[Repos Externos/Odoomates - OdooApps|Odoomates — OdooApps]]
Alternativas Community a módulos Enterprise: nómina, presupuestos, seguimiento de deudores.

### [[Repos Externos/CybroOdoo - CybroAddons|CybroOdoo — CybroAddons]]
REST API (`rest_api_odoo`), múltiples UoM en POS, 400+ módulos disponibles.

### [[Repos Externos/Otros Repos Externos|Otros Repos Externos]]
muk-it DMS (v12), adhoc, akretion, JasperReports, ssaid/enterprise.

---

## Desarrollo — Referencias técnicas

### [[Odoo/Desarrollo - ORM y Modelos|ORM y Modelos]]
Model, fields, herencia, compute, constrains, CRUD overrides, dominios. Válido v17/18/19.

### [[Odoo/Desarrollo - Vistas XML|Vistas XML]]
Form, tree, kanban, search, herencia xpath, visibilidad condicional, menús.

### [[Odoo/Desarrollo - Wizards|Wizards (TransientModel)]]
Popups modales, default_get, acciones masivas, cierre/retorno.

### [[Odoo/Desarrollo - Reportes QWeb|Reportes QWeb (PDF)]]
ir.actions.report, paper format, template, custom parser, widgets t-field.

### [[Odoo/Desarrollo - Seguridad|Seguridad]]
ir.model.access.csv, grupos, record rules, multi-empresa.

### [[Odoo/Desarrollo - Manifest|Manifest y estructura de módulo]]
__manifest__.py, __init__.py, secuencias, checklist módulo nuevo.

### [[Odoo/OWL - Frontend Odoo|OWL — Frontend Odoo 17/18/19]]
Component, useState, hooks, ORM desde JS, campos custom, extender vistas nativas.

### [[Odoo/Desarrollo - Widgets de Campos|Widgets de Campos Custom (OWL)]]
Registry de campos, props estándar, patch de widgets nativos, formatters/parsers, ejemplo completo.

### [[Odoo/Odoo 18 - Desarrollo|Desarrollo Odoo (v17/v18) — detalle extendido]]
ORM profundo, fields avanzados, decoradores, mixins, transacciones.

### [[Odoo/Desarrollo - Reportes SQL|Reportes SQL y Vistas PostgreSQL]]
`_auto=False`, `_table_query`, `read_group`, SQL directo, materialized views, `bi_sql_editor`.

### [[Odoo/Odoo 18 - Performance y Anti-Patrones|Performance y Anti-Patrones]]
N+1, batch, índices, compute store, ormcache, profiling con EXPLAIN ANALYZE, advisory locks.
