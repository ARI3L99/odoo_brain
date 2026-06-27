# Odoo 11 — Referencia

> Versión EOL. Solo queda [[kasch]] activo en este stack.

## Datos técnicos

| | |
|---|---|
| Release | Octubre 2017 |
| EOL | Octubre 2019 |
| Python | 3.5+ |
| Postgres recomendado | 9.6 / 10 |
| Postgres en producción (Eynes) | **10** (EOL) |

## Cambios respecto a v10

- Introducción de `ir.sequence.mixin` para secuencias
- Nuevo sistema de vistas `qweb` mejorado
- `mail.thread` y `mail.activity.mixin` en muchos modelos base
- Eliminación de old-style workflow (osv_memory)
- `@api.multi` / `@api.one` todavía presentes (se eliminan en v13)
- Módulo `web_editor` con TinyMCE

## ORM

- `self.env['model'].search(domain)` — API new style
- `@api.multi` en métodos que reciben recordsets
- `@api.one` deprecado pero funcional
- `@api.returns` para control de retorno
- No hay `For`, siempre usar `recordset.mapped()`

## Diferencias clave vs versiones modernas

- Sin `active_test=False` por defecto en algunos contextos
- `account.invoice` en lugar de `account.move` (el split vino en v13)
- `account.invoice.line` en lugar de `account.move.line`
- Pagos: `account.payment` existía pero con lógica diferente
- Sin `res.currency.rate` multi-empresa nativa

## Entornos Eynes en esta versión

- [[kasch]] — Único. Doble localización AR + CO.

## Riesgo

- Postgres 10 EOL desde noviembre 2022
- Python 3.5 sin soporte
- Sin parches de seguridad de Odoo

## Ver también

- [[Odoo 12 - Referencia]] — siguiente versión soportada
- [[Índice de Proyectos]]
