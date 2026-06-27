# Plan de Capacitación — Stack Odoo Eynes

Capacitación completa para incorporarse al equipo de desarrollo Odoo de Eynes. Organizada en tres bloques progresivos.

---

## Bloque 1 — Infraestructura y entorno de trabajo (Día 1)

**Objetivo**: que el desarrollador pueda levantar, restaurar y usar cualquier entorno Eynes.

### 1.1 Herramientas y setup inicial

**Leer primero:**
- [[Infraestructura/Doodba - Entornos Eynes|Doodba - Entornos Eynes]] — estructura de carpetas
- [[Infraestructura/Comandos Frecuentes|Comandos Frecuentes]] — comandos del día a día

**Ejercicios:**
- [ ] Clonar un entorno (ej: ypf17) y ejecutar `inv develop`
- [ ] Levantar el entorno con `inv start` y acceder a Odoo en el browser
- [ ] Ver los logs con `inv logs`
- [ ] Parar con `inv stop`
- [ ] Levantar solo pgweb (`docker compose up -d pgweb`) y explorar la base

### 1.2 Restaurar base de datos con doorestore

**Leer:**
- [[Infraestructura/doorestore - Guía Completa|doorestore - Guía Completa]] — completo

**Ejercicios:**
- [ ] Ejecutar `doorestore legacy restoredb -e EynesDesarrollo:` y seleccionar backup
- [ ] Verificar que `auto_clean.sql` se ejecutó (login con `admin` / `admin`)
- [ ] Restaurar desde archivo local: `doorestore legacy restoredb -p ../db.sql.gz`
- [ ] Explicar qué hace `auto_clean.sql` y por qué existe

### 1.3 repos.yaml y addons.yaml

**Ejercicios:**
- [ ] Abrir `odoo/custom/src/repos.yaml` de ypf17 y explicar su estructura
- [ ] Abrir `odoo/custom/src/addons.yaml` y explicar qué activa y qué no
- [ ] Agregar un repo al `repos.yaml` y ejecutar `inv git-aggregate`
- [ ] Agregar el módulo al `addons.yaml` e instalar con:
  ```bash
  docker compose run odoo --workers=0 --stop-after-init -d devel -i <modulo>
  ```

### 1.4 Git — Flujo Eynes

**Ejercicios:**
- [ ] Crear rama con formato de tarea: `git checkout -b T00000`
- [ ] Commit con formato Eynes: `[T00000] 00:30 descripción`
- [ ] Push y ver el resultado en GitLab
- [ ] Usar `mgitstatus` en el directorio de addons y entender la salida

**Formato de commit estándar:**
```
[T<número>] HH:MM descripción en español
```

**Checklist día 1:**
- [ ] Puede levantar y parar cualquier entorno
- [ ] Puede restaurar una base de producción
- [ ] Entiende repos.yaml y addons.yaml
- [ ] Sabe el flujo de git del equipo

---

## Bloque 2 — Desarrollo de módulos Odoo (Días 2 y 3)

**Objetivo**: crear y modificar módulos Odoo 17 desde cero siguiendo los estándares del equipo.

### 2.1 Estructura de un módulo (Día 2 — mañana)

**Leer:**
- [[Odoo/Desarrollo - Manifest|Manifest y estructura de módulo]] — completo

**Ejercicios:**
- [ ] Crear un módulo vacío con estructura correcta
- [ ] Completar `__manifest__.py` con `name`, `version`, `depends`, `data`
- [ ] Instalar el módulo vacío y ver que aparece en la lista
- [ ] Agregar `security/ir.model.access.csv` y `security/security_groups.xml`

### 2.2 Modelos ORM (Día 2 — tarde)

**Leer:**
- [[Odoo/Desarrollo - ORM y Modelos|ORM y Modelos]] — completo

**Ejercicios:**
- [ ] Crear modelo con `_name`, `_description`, campos básicos y `active`
- [ ] Agregar relación Many2one a `res.partner`
- [ ] Agregar campo computado con `@api.depends` y `store=True`
- [ ] Agregar `_sql_constraints` para unicidad
- [ ] Override de `create()` usando `@api.model_create_multi`
- [ ] Agregar `@api.constrains` con `ValidationError`
- [ ] Heredar `mail.thread` y `mail.activity.mixin` para el chatter
- [ ] Usar `self.env['modelo'].search(domain)` con distintos operadores

### 2.3 Vistas XML (Día 3 — mañana)

**Leer:**
- [[Odoo/Desarrollo - Vistas XML|Vistas XML]] — completo

**Ejercicios:**
- [ ] Crear Form View con header, statusbar, grupos y notebook
- [ ] Agregar smart buttons con contador
- [ ] Crear Tree View con `decoration-danger`, `sum` y badge de estado
- [ ] Crear Search View con filtros y group by
- [ ] Crear Window Action y menú
- [ ] Heredar vista existente con xpath (ej: agregar campo en `sale.order`)
- [ ] Usar `invisible=` con expresión Python — **no** usar `attrs=` (obsoleto en v17)

### 2.4 Wizards, Reportes y Seguridad (Día 3 — tarde)

**Leer:**
- [[Odoo/Desarrollo - Wizards|Wizards]] — completo
- [[Odoo/Desarrollo - Reportes QWeb|Reportes QWeb]] — completo
- [[Odoo/Desarrollo - Seguridad|Seguridad]] — completo

**Ejercicios:**
- [ ] Crear wizard que se abre desde un botón del form
- [ ] Implementar `default_get()` que toma datos del registro activo
- [ ] Crear reporte QWeb (PDF A4) con tabla de líneas y totales
- [ ] Crear grupos de seguridad (Usuario / Manager) con jerarquía
- [ ] Agregar record rule de multi-empresa

**Checklist días 2-3:**
- [ ] Puede crear un módulo completo desde cero
- [ ] Entiende el ORM de Odoo 17 y sus decoradores
- [ ] Puede crear vistas con herencia xpath
- [ ] Sabe crear wizards y reportes QWeb
- [ ] Entiende el sistema de permisos y record rules

---

## Bloque 3 — Localización Argentina (Días 4 y 5)

**Objetivo**: entender [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] para poder extenderlo y mantenerlo.

### 3.1 Facturación local y base fiscal (Día 4 — mañana)

**Leer:**
- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — estructura y sub-módulos
- [[Localización Argentina/AFIP - WSAA y WSFE|AFIP — WSAA y WSFE]] — protocolo

**Archivos en `/home/ari3l/eynes/l10n_ar_eynes/l10n_ar_eynes/`:**
- `__manifest__.py` — dependencias y alcance
- `models/res_document_type.py` — tipos de comprobante AFIP (FA, FB, FC, ND, NC…)
- `models/res_voucher_type.py` — tipos de voucher
- `models/account_move.py` — campos fiscales en factura
- `models/account_journal.py` — configuración de diarios AFIP
- `views/account_move_views.xml` — UI de facturas

**Ejercicios:**
- [ ] Identificar los campos AFIP en `res_document_type.py` (código, letra, tipo)
- [ ] Explicar cómo se valida el CUIT/documento del partner
- [ ] Trazar cómo `voucher_type_id` se selecciona al crear una factura
- [ ] Identificar el campo `fiscal_type` y cuándo aplica cada valor
- [ ] Encontrar dónde se genera el QR de factura electrónica

### 3.2 Percepciones y Retenciones (Día 4 — tarde)

**Leer:**
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]

**Archivos:**
- `models/perception.py`
- `models/retention.py`
- `models/account_tax.py`
- `utils/*_fixed_width_dicts.py` — formatos de exportación

**Ejercicios:**
- [ ] Explicar cuándo se crea un `perception.tax.line`
- [ ] Trazar el cálculo de base e importe en una percepción
- [ ] Diferenciar `aliq_type=percent` vs `aliq_type=scale` en retenciones
- [ ] Identificar la relación entre `retention.tax.application` y el partner
- [ ] Localizar los diccionarios de formato fixed-width para ARBA/ARCIBA

### 3.3 WSAA y WSFE (Día 5 — mañana)

**Archivos:**
- `models/wsaa.py` — autenticación y tokens X509
- `models/wsfe.py` — configuración y tablas AFIP
- `models/ws.py` — POS AFIP y relación con journals
- `wsfetools/wsfe_helper.py` — parsing de facturas
- `wsfetools/ws_afip.py` — cliente SOAP y manejo de errores

**Flujo a trazar completo:**
```
Certificado .p12 → WSAA → Token+Sign (TRA) → AFIP → TA (Ticket de Acceso)
TA + datos factura → WSFE → CAE + Vencimiento → grabado en account.move
```

**Ejercicios:**
- [ ] Trazar el flujo de WSAA: certificado → TRA firmada → TA
- [ ] Encontrar dónde se guarda el TA y cuándo expira
- [ ] Explicar `get_token_sign()` y el proceso de firma X509
- [ ] Trazar qué hace `parse_invoice()` en `wsfe_helper.py`
- [ ] Identificar cómo se manejan los errores de AFIP (códigos de error)
- [ ] Localizar dónde se guarda el CAE en `account.move`

### 3.4 Exportadores y Cobros (Día 5 — tarde)

**Archivos:**
- `models/sicore.py` — exportador SICORE (retenciones Ganancias/SUSS)
- `models/sifere.py` — exportador SIFERE (retenciones IIBB)
- `wizard/create_*_file.py` — wizards de exportación
- `models/account_payment_order.py` — órdenes de cobro/pago
- `models/account_check.py` — cheques
- `l10n_ar_pos_wsfe/models/pos_order.py` — POS con facturación electrónica
- `l10n_ar_padron_ws_consumer/models/res_partner.py` — validación CUIT online

**Ejercicios:**
- [ ] Revisar `sicore.py` y entender qué registros incluye
- [ ] Diferenciar SICORE (Ganancias/SUSS) de SIFERE (IIBB)
- [ ] Ejecutar un wizard de exportación ARBA/ARCIBA y revisar el archivo
- [ ] Explicar el flujo de `account.payment.order` de draft a posted
- [ ] Diferenciar cheque `issued` (propio) vs `third_party` (terceros)
- [ ] Trazar `_generate_pos_order_invoice()` en POS WSFE
- [ ] Explicar el cron del Padrón WS consumer y cuándo se ejecuta

**Checklist días 4-5:**
- [ ] Entiende la estructura de tipos de comprobante AFIP
- [ ] Puede trazar el flujo completo de facturación electrónica
- [ ] Sabe cómo funcionan percepciones y retenciones
- [ ] Conoce los exportadores regulatorios (SICORE, SIFERE, ARBA, ARCIBA)
- [ ] Entiende el módulo de cheques y pagos

---

## Bloque bonus — OWL Frontend (Día 6, opcional)

Para quienes necesiten desarrollar widgets o componentes JS.

**Leer:**
- [[Odoo/OWL - Frontend Odoo|OWL — Frontend Odoo]] — completo

**Ejercicios:**
- [ ] Crear componente OWL que muestre datos de un modelo
- [ ] Usar `useState` y `onMounted` para cargar con `orm.searchRead`
- [ ] Registrar widget de campo personalizado con `registry.category("fields")`
- [ ] Extender `ListController` para agregar botón de acción masiva
- [ ] Llamar a un controlador HTTP con `rpc()` desde el frontend

---

## Referencias rápidas

| Tema | Nota |
|---|---|
| Comandos del día | [[Infraestructura/Comandos Frecuentes\|Comandos Frecuentes]] |
| Restaurar DB | [[Infraestructura/doorestore - Guía Completa\|doorestore]] |
| Setup entornos | [[Infraestructura/Doodba - Entornos Eynes\|Doodba]] |
| ORM y modelos | [[Odoo/Desarrollo - ORM y Modelos\|ORM y Modelos]] |
| Vistas XML | [[Odoo/Desarrollo - Vistas XML\|Vistas XML]] |
| Wizards | [[Odoo/Desarrollo - Wizards\|Wizards]] |
| Reportes PDF | [[Odoo/Desarrollo - Reportes QWeb\|Reportes QWeb]] |
| Seguridad | [[Odoo/Desarrollo - Seguridad\|Seguridad]] |
| Manifest | [[Odoo/Desarrollo - Manifest\|Manifest]] |
| OWL Frontend | [[Odoo/OWL - Frontend Odoo\|OWL]] |
| Localización AR | [[Localización Argentina/l10n_ar_eynes\|l10n_ar_eynes]] |
| AFIP protocolo | [[Localización Argentina/AFIP - WSAA y WSFE\|AFIP]] |
| Percepciones/Retenciones | [[Localización Argentina/Percepciones y Retenciones\|Percepciones]] |
| Odoo 17 | [[Odoo/Odoo 17 - Referencia\|Odoo 17]] |
| Odoo 19 | [[Odoo/Odoo 19 - Referencia\|Odoo 19]] |
| Todos los proyectos | [[Proyectos/Índice de Proyectos\|Índice de Proyectos]] |
