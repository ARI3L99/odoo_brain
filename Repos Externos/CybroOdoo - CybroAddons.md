# CybroOdoo — CybroAddons

> Repo: https://github.com/CybroOdoo/CybroAddons
> Empresa: Cybrosys Technologies (India)
> Versiones: branches por versión de Odoo (11–18)
> Usado en: diesel (`rest_api_odoo`), francoparma (`product_multi_uom_pos`), kasch (fork propio en ARI3L99)

---

## Agregar al proyecto

```yaml
# repos.yaml
./cybroaddons:
  defaults:
    depth: 1
  remotes:
    origin: https://github.com/CybroOdoo/CybroAddons.git
  merges:
    - origin 17.0
  target: origin 17.0
```

```yaml
# addons.yaml — siempre selectivo (el repo es enorme, 400+ módulos)
cybroaddons:
  - rest_api_odoo
  - product_multi_uom_pos
```

> **Nunca habilitar `"*"`** — el repo tiene cientos de módulos de todo tipo.

---

## Módulos usados en proyectos Eynes

| Módulo | Proyecto | Qué hace |
|---|---|---|
| `rest_api_odoo` | diesel | REST API genérica para exponer modelos Odoo como endpoints JSON |
| `product_multi_uom_pos` | francoparma | Múltiples unidades de medida en el POS |

---

## Módulos relevantes disponibles

CybroAddons tiene 400+ módulos. Los más útiles para el contexto Eynes:

### Contabilidad y Finanzas

| Módulo | Qué hace |
|---|---|
| `account_budget_limit_alert` | Alerta cuando se supera el presupuesto |
| `account_interest_on_overdue_invoice` | Intereses en facturas vencidas |
| `account_restrict_journal` | Restringir diarios por usuario/grupo |
| `account_payment_approval` | Aprobación de pagos |
| `account_pdc` | Pagos con cheques posfechados (PDC) |
| `account_move_multi_cancel` | Cancelar múltiples asientos |
| `account_line_view` | Vista de líneas de asiento mejorada |

### API e Integraciones

| Módulo | Qué hace |
|---|---|
| `rest_api_odoo` | REST API completa: CRUD genérico sobre cualquier modelo |
| `advanced_json_widget` | Widget JSON avanzado en formularios |

### POS

| Módulo | Qué hace |
|---|---|
| `product_multi_uom_pos` | UoM múltiples en POS |
| `advanced_pos_reports` | Reportes avanzados de POS |

### RRHH

| Módulo | Qué hace |
|---|---|
| `advanced_loan_management` | Gestión de préstamos a empleados |

### Stock y Fabricación

| Módulo | Qué hace |
|---|---|
| `advanced_fleet_rental` | Alquiler de vehículos (flota) |

### Frontend y UX

| Módulo | Qué hace |
|---|---|
| `advanced_dynamic_dashboard` | Dashboard dinámico configurable |
| `advanced_chatter_view` | Vista de chatter mejorada |
| `advanced_many2many_tags` | Tags Many2many con más opciones |
| `bi_view_editor` | Editor visual de vistas (BI) |

---

## `rest_api_odoo` — Referencia rápida

El módulo más usado de CybroAddons en Eynes (activo en diesel).

### Endpoints generados automáticamente

```
GET    /api/<modelo>          → search_read
GET    /api/<modelo>/<id>     → read
POST   /api/<modelo>          → create
PUT    /api/<modelo>/<id>     → write
DELETE /api/<modelo>/<id>     → unlink
```

### Autenticación

```bash
# Obtener token
POST /api/auth/get_token
Content-Type: application/json
{
  "params": {
    "db": "devel",
    "login": "admin",
    "password": "admin"
  }
}

# Usar token en requests
Authorization: Bearer <token>
```

### Ejemplo de uso

```bash
# Listar partners
curl -X GET "http://localhost:8069/api/res.partner" \
  -H "Authorization: Bearer <token>"

# Crear partner
curl -X POST "http://localhost:8069/api/res.partner" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"params": {"name": "Test", "email": "test@test.com"}}'
```

### Consideraciones de seguridad

- El módulo expone TODOS los modelos por defecto. Configurar permisos por grupo.
- En producción: siempre usar HTTPS y limitar los modelos expuestos.
- Ver configuración en Ajustes → API Configuration.

---

## Consideraciones generales de CybroAddons

- **Calidad variable**: módulos simples generalmente bien hechos, los complejos pueden tener bugs.
- **Sin proceso de revisión OCA**: el código no pasa por la revisión estricta de OCA.
- **Documentación**: la mayoría tiene un README básico y un blog post en el sitio de Cybrosys.
- **Licencia**: LGPL-3 generalmente, verificar por módulo.
- **Alternativa**: antes de usar CybroAddons, verificar si OCA tiene equivalente (suele ser de mejor calidad).

---

## Ver también

- [[OCA - Repositorios y Módulos]] — alternativa revisada por la comunidad
- [[Odoomates - OdooApps]] — otra fuente de módulos gratuitos
- [[Proyectos/diesel]] — usa `rest_api_odoo` para integración con WMS
