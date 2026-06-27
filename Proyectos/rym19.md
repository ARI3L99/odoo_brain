# RYM 19

## Stack

| | |
|---|---|
| Odoo | **19.0** |
| Postgres | **18** |
| Enterprise | ✅ (repo `enterprise` + módulos propios) |
| Doodba | **v9.5.0** (doodba-copier-template el más nuevo del portfolio) |
| Path | `/home/ari3l/repos/rym19/` |
| Backup S3 | ❌ (`backup_dst: ''`) |

## Dominio de negocio

RYM es una empresa chilena de **alquiler y leasing de vehículos** (car rental / fleet leasing). El flujo principal en Odoo cubre:

- Contratos de alquiler de vehículos (con conductor, póliza de seguro, documentos del cliente, pagos y facturación)
- Tracking GPS de flota vía integración con **Traccar** (servidor externo de telemetría vehicular)
- Comunicación con clientes y operaciones internas via **WhatsApp** (sin Meta Business API, vía QR code)
- Localización chilena: comunas (`l10n_cl_counties`), facturas electrónicas (`l10n_cl`)

## Módulos propios

Todos los módulos están en el repo privado `standardtech_local` (GitHub: `BOKG/standardtech_local`, rama `19.0_owa`), desarrollados por FitSoft / Standard Tech / Guido Saavedra / Ariel Caruso.

---

### Área: Alquiler de Vehículos

#### `vehicle_rental` — Rental App (v19.0.5.1.0)
Núcleo del sistema. Gestiona el ciclo completo de alquiler de vehículos.

**Modelos propios:**
- `vehicle.contract` — contrato de alquiler (con estados, conductor, cliente, fechas, pagos)
- `contract.location` — ubicación de entrega/recepción del vehículo
- `cancellation.policy` — políticas de cancelación
- `customer.documents` — documentos del cliente (licencia, DNI, etc.)
- `extra.service` / `extra.service.billing` — servicios adicionales y su facturación
- `fleet.curricular.service` — servicio curricular de flota
- `insurance.policy` — pólizas de seguro asociadas al contrato
- `maintenance.schedule` — cronograma de mantenimiento
- `replacement.history` — historial de vehículos de reemplazo
- `vehicle.fines` — registro de multas
- `vehicle.maintenance.part` / `vehicle.maintenance.service` / `vehicle.maintenance.schedule` — partes y servicios de mantenimiento
- `vehicle.payment.option` — opciones de pago del contrato
- `vehicle.profit.report` — reporte de rentabilidad por vehículo
- `vehicle.scratch.report` — reporte de daños/rayones
- `vehicle.siniestro` — registro de siniestros
- `vehicle.tag` — etiquetas para vehículos

**Modelos extendidos:** `fleet.vehicle`, `fleet.vehicle.log.contract`, `account.move`, `account.move.send`, `account.payment`, `purchase.order`, `purchase.order.line`, `product.product`, `res.partner`, `maintenance.request`, `res.config.settings`, `base_import.import`

**Depends:** `mail`, `contacts`, `product`, `fleet`, `sale_management`, `purchase`, `maintenance`, `web`, `base_import`

**Wizards:** `vehicle.damage`, `rental_contract_booking`, `maintenance_request_bill`, `receive_vehicles`, `update_payment`, `vehicle_replacement`, `invoice_tags`, `autocomplete_toll_provider`, `sanitize_rutas_del_maipo`

---

#### `leasingrym_custom` — Leasingrym RYM customizations (v19.0.0.0.1)
Customizaciones específicas de RYM sobre `vehicle_rental`. Autor: Guido Saavedra, Ariel Caruso.

**Funcionalidad principal:**
- Cron diario que sincroniza automáticamente el conductor del vehículo con el cliente del contrato activo
- Control de edición de campos bloqueados en contratos (grupo de seguridad `group_contract_edit_locked`)
- Lógica de reemplazo por pérdida total (`total_loss`)
- Personalización de vistas de facturas y contratos

**Modelos extendidos:** `vehicle.contract`, `account.move`

**Depends:** `accountant`, `vehicle_rental`

**Cron:** `Sincronizar conductor con cliente del contrato` (cada 1 día)

---

#### `rentapp_cl` — RentApp Chile (v19.0.1.1.0)
Ajustes de localización chilena para el flujo de alquiler. Autor: Guido Saavedra, Ariel Caruso.

**Funcionalidad:** Override del dominio de estados para ubicaciones de contrato y contratos de vehículo, adaptado a flujos chilenos.

**Modelos extendidos:** `contract.location`, `vehicle.contract`

**Depends:** `vehicle_rental`, `l10n_cl_counties`

---

### Área: Tracking GPS (Traccar)

#### `odoo_traccar_tracking` — Odoo Fleet Traccar Tracking (v19.0.1.1.5)
Integración con servidor Traccar para rastreo GPS de flota. Autor: Webkul Software Pvt. Ltd.

**Funcionalidad:** Conecta vehículos de la flota con dispositivos GPS Traccar. Muestra historial de posiciones, eventos de dispositivo y detalles de viaje. Cron de actualización de eventos.

**Modelos propios:** `traccar.configuration`, `traccar.device.events`, `event.details`, `trip.details` (nombres técnicos inferidos de archivos)

**Modelos extendidos:** `fleet.vehicle`

**Depends:** `fleet`, `base_geolocalize`, `wk_wizard_messages`, `mail`, `vehicle_rental`

**Wizards:** `tracking_history_wizard`, `device_history_wizard`

---

#### `traccar_custom` — Traccar Tracking Extended (v1.0)
Extensión custom de Eynes/FitSoft sobre `odoo_traccar_tracking`. Autor: Guido Saavedra - BOKG.

**Funcionalidad:** Historial de posición de vehículos, historial de combustible, monitoreo de tanque de combustible con reporte.

**Modelos propios:**
- `fuel.history` — historial de cargas de combustible
- `fuel.history.details` — detalles de carga de combustible
- `vehicle.position.history.wizard` — wizard de historial de posición

**Modelos extendidos:** `fleet.vehicle`

**Depends:** `fleet`, `odoo_traccar_tracking`, `contacts`

**Wizards:** `vehicle_position_history`, `fuel_history`

**Reportes:** `fuel_tank_monitoring_report`

---

### Área: WhatsApp

#### `open_whatsapp_connector` — Open WhatsApp Connector (v19.0.51.0.0)
Integración completa de WhatsApp para Odoo usando el protocolo WhatsApp Web (no Meta Business API). Conexión via QR code. Autor: Roshan.

**Funcionalidad:** Discuss inbox integrado con WhatsApp, dashboard operacional, campañas, chatbots con menús, comandos slash, grupos de broadcast, órdenes permanentes, reglas de entrada automática (crea leads CRM / tickets Helpdesk / pedidos de venta / tareas de proyecto / solicitantes de RRHH), Customer-360 timeline, blacklist y opt-in tracking, sidecar Node.js autogestionado desde Odoo.

**Modelos propios (selección):**
- `owa.account` — cuenta de WhatsApp (QR code, credenciales, estado de conexión)
- `owa.message` — mensajes de WhatsApp
- `owa.campaign` / `owa.newsletter` — campañas y newsletters
- `owa.chatbot` / `owa.chatbot.step` / `owa.chatbot.menu.option` / `owa.chatbot.session` — chatbots con flujos de menú
- `owa.broadcast.group` / `owa.contact.list` / `owa.contact.list.member` — grupos y listas de contactos
- `owa.auto.reply` / `owa.auto.reply.log` — respuestas automáticas
- `owa.inbound.rule` / `owa.inbound.dedupe` — reglas de entrada
- `owa.call.log` — registro de llamadas de voz/video
- `owa.customer360` — timeline 360 del cliente
- `owa.quick.reply` / `owa.quick.reply.button` — respuestas rápidas e interactivas
- `owa.slash.command` — comandos slash
- `owa.standing.order` — órdenes permanentes
- `owa.status.broadcast` — broadcasts de estado
- `owa.cloud.template` / `owa.cloud.template.button` / `owa.cloud.template.variable` — plantillas
- `owa.notification.rule` / `owa.notification.log` — reglas y logs de notificaciones
- `owa.tag.rule` — reglas de etiquetado
- `owa.dashboard` / `owa.health.issue` / `owa.channel.label` — dashboard y salud del sistema
- `owa.blacklist` / `owa.allowlist.entry` — blacklist y whitelist
- `owa.community` / `owa.group.session` / `owa.group.participant.event` — comunidades y grupos
- `owa.satisfaction.score` — puntuación CSAT
- `owa.pending.pair` — pares pendientes de conexión

**Modelos extendidos:** `discuss.channel`, `discuss.channel.member`, `mail.message`, `mail.thread`, `res.partner`, `res.users.settings`, `res.config.settings`

**Depends:** `mail`, `phone_validation`, `sales_team`

---

#### `open_whatsapp_connector_account` — WhatsApp Statements & Reminders (v19.0.1.0.0)
Auto-instalado cuando coexisten `open_whatsapp_connector` y `account`.

**Funcionalidad:** Botón "Enviar estado de cuenta por WhatsApp" en contactos. Dunning automático por WhatsApp (cron diario a los 7/30/60 días de vencimiento de facturas), con deduplicación por factura+bucket.

**Modelos propios:** `owa.account.dunning.config`, `owa.dunning.send.log`

**Modelos extendidos:** `res.partner`

---

#### `open_whatsapp_connector_helpdesk` — WhatsApp Helpdesk Tickets (v19.0.1.0.0)
Auto-instalado cuando coexisten `open_whatsapp_connector` y `helpdesk`.

**Funcionalidad:** Sincronización bidireccional entre conversaciones de WhatsApp y tickets de Helpdesk. Mensajes entrantes se replican como notas internas en el ticket; respuestas públicas del agente se envían de vuelta por WhatsApp.

**Modelos extendidos:** `helpdesk.ticket` (campo `wa_channel_id_int`), `discuss.channel` (campo `helpdesk_ticket_id_int`)

---

#### `open_whatsapp_connector_sale` — WhatsApp Catalog & Ordering (v19.0.1.0.0)
Auto-instalado cuando coexisten `open_whatsapp_connector` y `sale`.

**Funcionalidad:** Catálogo de productos interactivo vía WhatsApp. El cliente envía `/catalog`, recibe un list picker nativo de WhatsApp, selecciona productos, y el bot crea un `sale.order` en borrador. `DONE` confirma el pedido, `CANCEL` lo abandona.

**Modelos propios:** `owa.catalog.menu`, `owa.catalog.menu.section`, `owa.catalog.menu.item`, `owa.catalog.session`, `owa.catalog.session.line`

---

#### `open_whatsapp_connector_website` — WhatsApp Website Button (v19.0.1.0.0)
Auto-instalado cuando coexisten `open_whatsapp_connector` y `website`.

**Funcionalidad:** Botón flotante de WhatsApp (wa.me click-to-chat) en todas las páginas públicas del sitio web.

**Modelos extendidos:** `ir.config_parameter`

---

#### `open_whatsapp_connector_website_sale` — WhatsApp eCommerce Ordering (v19.0.1.0.0)
Auto-instalado cuando coexisten `open_whatsapp_connector` y `website_sale`.

**Funcionalidad:** Botones "Ask on WhatsApp" y "Order on WhatsApp" en páginas de producto, "Checkout via WhatsApp" en el carrito. Recuperación de carrito abandonado via WhatsApp (cron horario, una vez por cliente).

**Modelos extendidos:** `sale.order`, `res.config.settings`

---

### Área: Actividades

#### `activity_management` — Advanced Activity Management (v1.3.1)
Módulo de TechKhedut Inc. para gestión avanzada de actividades.

**Funcionalidad:** Dashboard de actividades con KPIs por usuario, vistas lista/kanban/form, checklists con barra de progreso, prioridades, tags, estado con ribbon, roles administrador/usuario, historial de actividades completadas.

**Modelos propios:** `activity.checklist`, `activity.tag`

**Modelos extendidos:** `mail.activity`, `res.users`

**Depends:** `mail`, `calendar`

---

#### `tk_activity_ext` — Activity Extended (v1.1)
Extensión de TechKhedut Inc. para recordatorios de actividades.

**Funcionalidad:** Cron de recordatorios de actividades por email, configuración desde Settings.

**Modelos extendidos:** `mail.activity`, `res.config.settings`

**Depends:** `base`, `mail`

---

### Área: Localización Chile

#### `l10n_cl_counties` — Chile Localization Regions, Cities and Counties (v19.0.1.1.0)
Autor: Blanco Martín & Asociados (bmya.cl).

**Funcionalidad:** Agrega comunas de Chile como campo de selección en clientes/proveedores, compatible con `l10n_cl` y `l10n_cl_edi` (facturación electrónica). Copia el valor de la comuna al campo `city` para compatibilidad.

**Modelos extendidos:** `res.partner`, `res.company`, `res.city`, `res.country.state`

**Depends:** `l10n_cl`, `base_address_extended`

---

### Utilidades

#### `wk_wizard_messages` — Webkul Message Wizard (v1.0.0)
Dependencia de Webkul. Utilidad para mostrar mensajes/warnings en ventanas emergentes de Odoo.

## Repos externos usados

El repo `standardtech_local` contiene todos los módulos custom; no hay repos externos OCA en `repos.yaml`. El OCB base se usa directamente desde OCA/OCB.

| Repo | Módulos instalados |
|---|---|
| `BOKG/standardtech_local` (rama `19.0_owa`) | Todos los módulos listados arriba (`addons.yaml: standardtech_local: ["*"]`) |
| `odoo/enterprise` (rama `19.0`) | Enterprise completo (`addons.yaml: enterprise: ["*"]`) |
| `OCA/OCB` (rama `19.0`) | Base de Odoo (merge con OCB) |

## Características del proyecto

- **Doodba v9.5.0** — template más moderno del portfolio Eynes, el más actualizado
- **Postgres 18** — versión más nueva del portfolio (otros proyectos usan 13-15)
- **Localización chilena** — `l10n_cl` + comunas custom; cliente en Chile (no Argentina)
- **Sin backup S3** configurado (`backup_dst: ''` en copier-answers)
- **WhatsApp via WhatsApp Web protocol** (no Meta Business API) — sidecar Node.js autogestionado desde Odoo, conexión por QR code
- **Traccar GPS** — servidor externo de telemetría para tracking de flota; integrado via API Traccar
- **Único en `/repos/`** — fuera del workspace `eynes/`, refleja que es un cliente externo gestionado por la empresa Standard Tech / FitSoft / BOKG
- **Ariel Caruso como autor** de `vehicle_rental`, `leasingrym_custom`, `rentapp_cl`
- **Sin `use_refurb`** (`use_refurb: false`)
- **`DB_FILTER: ^prod`** — single-database production setup
- **Whitelisted hosts devel:** CDN (cdnjs.cloudflare.com), Google Fonts, Google APIs, Gravatar

## Ver también

- [[Proyectos/ivess19|ivess19]] — otro entorno Odoo 19 Eynes
- [[Proyectos/l10n-v19-testing|l10n-v19-testing]] — testing de localización v19
- [[Odoo/Odoo 19 - Referencia|Odoo 19 — Referencia]]
- [[Proyectos/Índice de Proyectos|Índice de Proyectos]]
