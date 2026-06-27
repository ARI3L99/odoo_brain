# Odoo 19 — Referencia

> Versión más nueva. Tres entornos: [[ivess19]] (producción), [[rym19]] (producción), [[l10n-v19-testing]] (testing).

## Datos técnicos

| | |
|---|---|
| Release | ~2025 |
| EOL | ~2027 |
| Python | 3.12+ |
| Postgres recomendado | 16 / 17 |
| Postgres en producción (Eynes) | **17** (ivess19, l10n-v19-testing) / **18** (rym19) |

## Estado en Eynes

- Localización Argentina ([[l10n_ar_eynes]]) activa en testing y producción
- Primer cliente productivo: [[ivess19]]
- [[l10n-v19-testing]] es el sandbox de localización
- [[rym19]] usa Postgres 18 (más experimental)

## Cambios principales respecto a v17

### ORM

- Python 3.12 — f-strings en `_sql_constraints`, walrus operator `:=` disponible
- `Model._check_company_auto` mejorado
- `@property` en fields para valores computados simples sin `compute=`
- `Constraint` API más expresiva

### Frontend: Owl 2 consolidado

- Mismos patrones que v17 pero más pulido
- `useComponent()` helper añadido
- Mejor TypeScript support en Owl

### IA integrada (v18+)

- `mail.ai.mixin` para asistencia con IA en chatter
- Sumarización automática de hilos
- Módulo `knowledge` mejorado con IA

### Nuevas features de negocio

- Spreadsheet integrado mejorado (OCA/spreadsheet no tan necesario)
- `project.task` con vistas Kanban refactorizadas
- `sign` module mejorado (presente en [[l10n-v19-testing]])

### Contabilidad

Sin cambios de modelo respecto a v15/v17. `account.move` estable.

## Localización Argentina en v19

Estado actual (vía [[l10n-v19-testing]]):

- [[l10n_ar_eynes]] portado a v19 ✅
- WSFE funcionando
- OCA/web, OCA/server-ux, OCA/reporting-engine en v19 ✅
- `odoomates` en v19 ✅

## Postgres 18 (rym19)

Postgres 18 es experimental en producción. Cambios clave:
- `MERGE` statement mejorado
- Mejoras en `VACUUM` y `ANALYZE`
- Virtual generated columns

## Doodba v9.5.0 (rym19)

La versión más nueva del template Doodba observada en el portfolio. Ver [[Doodba - Entornos Eynes]].

## Consideraciones de upgrade v17→v19

1. Actualizar OCA repos a rama `19.0`
2. Verificar compatibilidad de módulos de terceros
3. Python 3.12: f-strings `{variable=}` muy útil para debug
4. Revisar módulos que usen deprecated APIs de Owl

## Entornos Eynes en esta versión

| Entorno | Enterprise | Especialidad |
|---|---|---|
| [[ivess19]] | ✅ | Manufactura |
| [[rym19]] | ✅ | Postgres 18, Doodba más nuevo |
| [[l10n-v19-testing]] | ❌ | Sandbox localización AR |

## Ver también

- [[Odoo 17 - Referencia]] — versión anterior activa
- [[l10n_ar_eynes]] — localización bajo test en esta versión
- [[Índice de Proyectos]]
