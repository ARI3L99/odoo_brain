# Odoo 15 — Referencia

> Versión EOL. Dos entornos activos: [[eynes15]] (interno), [[imoberdof]].

## Datos técnicos

| | |
|---|---|
| Release | Octubre 2021 |
| EOL | Octubre 2023 |
| Python | 3.8+ |
| Postgres recomendado | 12 / 13 / 14 |
| Postgres en producción (Eynes) | **13** |

## Cambios importantes respecto a v12

### ORM y API

- **`@api.multi` eliminado** — todos los métodos reciben `self` como recordset
- **`@api.one` eliminado**
- `_check_access_rights()` mejorado
- `write_date` y `create_date` automáticos en todos los modelos

```python
# v15+: no más @api.multi
def action_confirm(self):
    for rec in self:  # o usar mapped/write en lote
        rec.state = 'confirmed'
```

### Contabilidad (v13-v15)

- `account.invoice` **eliminado** → todo es `account.move`
- `account.move` con `move_type`:
  - `out_invoice` — Factura cliente
  - `in_invoice` — Factura proveedor
  - `out_refund` — NC cliente
  - `in_refund` — NC proveedor
  - `entry` — Asiento manual

```python
# Crear factura en v15+
move = self.env['account.move'].create({
    'move_type': 'out_invoice',
    'partner_id': partner.id,
    'invoice_line_ids': [(0, 0, {
        'product_id': product.id,
        'quantity': 1,
        'price_unit': 100,
    })],
})
```

### Vistas

- Nuevo sistema de assets con `ir.asset`
- `web.assets_backend` como bundle principal
- Reemplazo de `assets_backend` de v14

### Campos nuevos útiles

- `Many2one.domain` acepta string Python evaluable
- `Char(trim=True)` — trim automático
- `Html` field mejorado

## Módulos OCA relevantes en v15

Los repos OCA en esta versión son más estables que v12. Ver [[eynes15]] para lista completa usada por Eynes.

## Localización Argentina

- [[l10n_ar_eynes]] activo y maduro en v15
- `l10n_ar_padron_ws` disponible (ver [[imoberdof]])

## Entornos Eynes en esta versión

- [[eynes15]] — interno Eynes, RRHH, proyectos, GitLab integration
- [[imoberdof]] — OCR con IA, WhatsApp, tipo de cambio BNA

## Upgrade desde v12

El salto v12→v15 implica:
1. `account.invoice` → `account.move` (mayor impacto)
2. Reescribir `@api.multi` / `@api.one`
3. Revisar dependencias muk-it (no disponibles en v15)
4. Migrar assets JS al nuevo sistema `ir.asset`

## Ver también

- [[Odoo 17 - Referencia]]
- [[Índice de Proyectos]]
