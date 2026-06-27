# l10n_ar_eynes — Localización Argentina Eynes

Módulo propio de localización Argentina. Núcleo de casi todos los entornos modernos.

## Ubicación

`/home/ari3l/eynes/l10n_ar_eynes/`

## Sub-módulos

| Módulo | Descripción |
|---|---|
| `l10n_ar_eynes` | Módulo principal — base de localización |
| `l10n_ar_padron_ws_consumer` | Validación CUIT contra padrón AFIP |
| `l10n_ar_pos_wsfe` | POS con facturación electrónica AFIP |
| `l10n_ar_remito_r` | Remito R (remitos de ventas) |
| `l10n_ar_taxes_report` | Reportes de impuestos |
| `print_check` | Impresión de cheques |

## Módulo principal: `l10n_ar_eynes`

### Estructura

```
l10n_ar_eynes/
├── controllers/      # Endpoints (WSFE, autenticación)
├── data/            # Datos maestros AFIP (alícuotas, tipos doc)
├── demo/            # Datos demo
├── i18n/            # Traducciones
├── migrations/      # Scripts de migración entre versiones Odoo
├── models/          # Modelos extendidos
├── report/          # Reportes QWeb
├── security/        # Permisos
├── static/          # Assets JS/CSS
├── tests/           # Tests
├── utils/           # Utilidades Python
├── views/           # Vistas XML
├── wizard/          # Wizards
└── wsfetools/       # Herramientas WSFE (cliente SOAP AFIP)
```

### Funcionalidades clave

- **WSAA** — Token de autenticación AFIP (X509)
- **WSFE** — Web Service Facturación Electrónica
- **Tipos de comprobante** — FA, FB, FC, ND, NC, Remito, etc.
- **Condiciones de IVA** — Responsable Inscripto, Monotributista, Exento, etc.
- **Percepciones y retenciones** — IIBB, Ganancias, SUSS, municipales
- **Exportadores** — SICORE, SIFERE, ARBA, ARCIBA
- **Padrón AFIP** — validación de CUIT online
- **Tipo de cambio** — integración BNA

### Dependencias de sistema

```python
# wsfetools usa:
import zeep       # cliente SOAP
import OpenSSL    # certificados X509
import cryptography
```

## Uso en los entornos

| Entorno | Versión | Uso |
|---|---|---|
| [[aceros21]] | 17.0 | Completo |
| [[diesel]] | 17.0 | Completo |
| [[eynes15]] | 15.0 | Completo |
| [[francoparma]] | 17.0 | Completo |
| [[imoberdof]] | 15.0 | Completo + padron_ws |
| [[ivess19]] | 19.0 | Completo |
| [[kasch]] | 11.0 | ❌ No — usa `l10n-argentina` vieja |
| [[macro17]] | 17.0 | Completo |
| [[rafaela12]] | 12.0 | ❌ No — usa `l10n-argentina` vieja |
| [[rafaela-ventas]] | 12.0 | ❌ No |
| [[serivet]] | 12.0 | ❌ No |
| [[ypf17]] | 17.0 | ❌ No — excepción notable |
| [[l10n-v19-testing]] | 19.0 | Completo (modo test) |
| [[rym19]] | 19.0 | No listado explícitamente |

## Proceso WSFE (flujo resumido)

```
1. Certificado .p12 → WSAA → Token+Sign (TRA)
2. TRA firmada → AFIP → TA (Ticket de Acceso)
3. TA + datos factura → WSFE → CAE + Vto.
4. CAE grabado en account.move
```

## Ver también

- [[AFIP - WSAA y WSFE]] — detalle técnico del protocolo
- [[Percepciones y Retenciones]]
- [[Odoo 17 - Referencia]]
- [[Odoo 19 - Referencia]]
