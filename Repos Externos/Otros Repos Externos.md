# Otros Repos Externos

Repositorios externos usados en proyectos Eynes que no son OCA, Odoomates ni CybroAddons.

---

## muk-it — DMS y UI (Odoo 12)

> Repos: `muk-it/muk_base`, `muk-it/muk_dms`, `muk-it/muk_web`
> Proyectos: rafaela12, serivet (Odoo 12)
> Estado: **activo solo en v12** — no portar a v17+, hay alternativas mejores

### muk_dms — Document Management System

Sistema de gestión documental integrado en Odoo.

```yaml
# repos.yaml (Odoo 12)
./muk-it/muk_dms:
  remotes:
    origin: https://github.com/muk-it/muk_dms.git
  target: origin 12.0
```

| Módulo | Qué hace |
|---|---|
| `muk_dms` | Motor base del DMS |
| `muk_dms_actions` | Acciones sobre documentos |
| `muk_dms_access` | Control de acceso en DMS |
| `muk_dms_file` | Gestión de archivos en DMS |

### muk_web — UI Extensions (Odoo 12)

| Módulo | Qué hace |
|---|---|
| `muk_web_client` | Mejoras al cliente web |
| `muk_web_preview` | Preview de archivos (PDF, imágenes) en Odoo |
| `muk_web_client_refresh` | Auto-refresh del cliente |

### muk_base

| Módulo | Qué hace |
|---|---|
| `muk_fields_file` | Campo de tipo archivo en formularios |

> **Alternativa v17+**: usar el DMS nativo de Odoo (disponible en Enterprise) o `OCA/dms` si existe.

---

## adhoc-dev — Web extensions (Argentina)

> Repo: https://github.com/adhoc-dev/web
> Proyectos: no está en uso activo en Eynes actualmente
> Origen: ADHOC (empresa argentina de Odoo)

Módulos de UI de ADHOC, empresa argentina referente en Odoo. Están en el radar pero no activos en proyectos actuales.

---

## akretion/odoo-usability

> Repo: https://github.com/akretion/odoo-usability
> Proyectos: rafaela12 (Odoo 12), serivet (Odoo 12)

Módulos de usabilidad de Akretion (empresa francesa).

| Módulo | Qué hace |
|---|---|
| `sale_purchase_no_product_template_menu` | Oculta el menú de plantillas de producto en ventas/compras |
| `pos_no_product_template_menu` | Idem en POS |

---

## ingadhoc/product (Argentina)

> Repo: https://github.com/ingadhoc/product
> Proyectos: serivet (Odoo 12)

Módulos de producto de ADHOC.

| Módulo relevante | Qué hace |
|---|---|
| `product_multi_image` | Múltiples imágenes en productos |
| `product_no_negative` | No permitir stock negativo |
| `product_pack` | Packs/kits de productos |

---

## JayVora-SerpentCS / Jasperreports_odoo

> Repo: https://github.com/JayVora-SerpentCS/Jasperreports_odoo
> Proyectos: kasch (Odoo 11), eynes15

Integración con JasperReports para reportes desde Odoo.

```
Odoo → request → JasperServer → PDF/XLS → Odoo
```

| Concepto | Detalle |
|---|---|
| Servidor | JasperReports Server separado |
| Formato de reporte | JRXML |
| Autenticación | usuario/password de JasperServer |

> **Solo en proyectos legacy (v11/v12)**. En v15+ usar `report_xlsx` de OCA o QWeb.

---

## mmakenn/web

> Repo: https://github.com/mmakenn/web
> Proyectos: francoparma, macro17 (Odoo 17)

Fork custom de módulos web. Funcionalidades específicas no disponibles en OCA/web standard.

---

## straga/odoo_vik_main

> Repo: https://github.com/straga/odoo_vik_main
> Proyectos: kasch (Odoo 11)

Módulos de usuario específicos para Kasch (localización especial AR+CO).

---

## ssaid/enterprise (token privado)

> Repo: https://github.com/ssaid/enterprise (con PAT en repos.yaml)
> Proyectos: aceros21, francoparma, ivess19 (Odoo 17/19 Enterprise)

Copia privada del repositorio Enterprise de Odoo. Se accede con un GitHub PAT almacenado en `repos.yaml`.

> **Nunca commitear el PAT al repositorio.** Usar variables de entorno o `.env` local.

```yaml
# repos.yaml — formato con token (no commitear)
./enterprise:
  remotes:
    origin: https://enterprise:<TOKEN>@github.com/ssaid/enterprise
  target: origin 17.0
```

---

## Tabla resumen — qué usar para qué

| Necesidad | Primero revisar | Alternativa |
|---|---|---|
| Exportar a Excel | `OCA/reporting-engine` → `report_xlsx` | - |
| REST API externa | `CybroAddons` → `rest_api_odoo` | Odoo JSON-RPC nativo |
| Nómina sin Enterprise | `Odoomates` → `om_hr_payroll` | Enterprise |
| DMS documentos | DMS Enterprise nativo | `muk_dms` (solo v12) |
| Presupuestos | `OCA/account-budgeting` → `account_budget_oca` | `Odoomates` → `om_account_budget` |
| Reportes JasperReports | Solo en kasch/legacy | QWeb o XLSX |
| Múltiples UoM en POS | `CybroAddons` → `product_multi_uom_pos` | - |
| Aprobaciones multinivel | `OCA/server-ux` → `base_tier_validation` | - |
| Conciliación bancaria | `OCA/account-reconcile` | - |

---

## Ver también

- [[OCA - Repositorios y Módulos]] — el catálogo principal
- [[Odoomates - OdooApps]] — alternativas Community a Enterprise
- [[CybroOdoo - CybroAddons]] — módulos de Cybrosys
- [[Infraestructura/Doodba - Entornos Eynes]] — cómo configurar repos.yaml
