# Odoo 12 — Referencia

> Versión EOL. Tres entornos Eynes activos: [[rafaela12]], [[rafaela-ventas]], [[serivet]].

## Datos técnicos

| | |
|---|---|
| Release | Octubre 2018 |
| EOL | Octubre 2020 |
| Python | 3.6+ |
| Postgres recomendado | 10 / 11 |
| Postgres en producción (Eynes) | **13** |

## Cambios importantes respecto a v11

- `@api.one` eliminado oficialmente
- `@api.multi` todavía presente
- Nuevas vistas `list`, `form` con mejoras menores
- Introducción de `account.move` para diarios (pero facturas aún en `account.invoice`)
- Mejor soporte multi-empresa

## ORM

```python
# v12: todavía @api.multi
@api.multi
def action_confirm(self):
    for rec in self:
        rec.state = 'confirmed'
```

- `mapped()`, `filtered()`, `sorted()` bien establecidos
- `env.ref()` para referencias XML
- `sudo()` con o sin usuario: `self.sudo()`, `self.sudo(user_id)`

## Modelos clave que cambian en v13+

| v12 | v13+ |
|---|---|
| `account.invoice` | `account.move` |
| `account.invoice.line` | `account.move.line` |
| `account.payment` | `account.payment` (refactorizado) |

> Si mantenés código v12, **no uses** `account.move` para facturas — eso vino después.

## Módulos presentes en entornos Eynes v12

- muk-it (muk_dms, muk_web, muk_base) — gestión documental
- Pentaho Reports Server integrado
- `localization/l10n-argentina` (predecesor de [[l10n_ar_eynes]])
- OCA/account-invoicing con módulos seleccionados manualmente

## Ecosistema OCA en v12

Gran actividad OCA en esta versión. La mayoría de los repos clave tenían versión 12.0 bien mantenida. Ver [[rafaela12]] para lista completa.

## Entornos Eynes en esta versión

- [[rafaela12]] — más complejo, Pentaho, 4GB memory limit
- [[rafaela-ventas]] — rama ventas con Playwright testing
- [[serivet]] — manufactura y proyectos

## Migración a v17

Los proyectos en v12 son candidatos a migración. Puntos de atención:
- `account.invoice` → `account.move` es el cambio más grande
- muk-it no tiene soporte activo en v17+
- La localización cambia de `l10n-argentina` a [[l10n_ar_eynes]]

## Ver también

- [[Odoo 15 - Referencia]]
- [[Odoo 17 - Referencia]]
- [[Índice de Proyectos]]
