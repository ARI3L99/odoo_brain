# AFIP — Web Services: WSAA, WSFE, WSFEX, WSFECred, Padrón

> Referencia técnica del protocolo AFIP. Independiente de framework o lenguaje.
> Librería Python recomendada: **pyafipws** (PyAfipWs en PyPI).
> Ver también: [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] · [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]]

---

## Arquitectura general

```
Tu sistema
    │
    ├─ 1. Certificado X.509 (.pem) + Clave privada (.key)
    │
    ├─► WSAA (autenticación)
    │       └─► Devuelve: Token + Sign (vigencia 12h)
    │
    └─► WS de negocio (WSFE / WSFEX / WSFECred / Padrón)
            └─► Autenticado con: CUIT + Token + Sign
```

Todos los web services de AFIP son **SOAP sobre HTTPS**. Cada uno tiene un WSDL público.

---

## URLs de los Web Services

### Producción

| Servicio | URL |
|---|---|
| **WSAA** | `https://wsaa.afip.gov.ar/ws/services/LoginCms` |
| **WSFE** (Fact. Electrónica) | `https://servicios1.afip.gov.ar/wsfev1/service.asmx?WSDL` |
| **WSFEX** (Exportaciones) | `https://servicios1.afip.gov.ar/wsfexv1/service.asmx?WSDL` |
| **WSFECred** (MiPyME/FCE) | `https://serviciosjava.afip.gob.ar/wsfecred/FECredService?wsdl` |
| **Padrón A5** | `https://aws.afip.gov.ar/sr-padron/webservices/personaServiceA5?wsdl` |

### Homologación (testing)

| Servicio | URL |
|---|---|
| **WSAA** | `https://wsaahomo.afip.gov.ar/ws/services/LoginCms` |
| **WSFE** | `https://wswhomo.afip.gov.ar/wsfev1/service.asmx?WSDL` |
| **WSFEX** | `https://wswhomo.afip.gov.ar/wsfexv1/service.asmx?WSDL` |
| **WSFECred** | `https://fwshomo.afip.gov.ar/wsfecred/FECredService?wsdl` |
| **Padrón A5** | `https://awshomo.afip.gov.ar/sr-padron/webservices/personaServiceA5?wsdl` |

> En homologación se usa un certificado de prueba provisto por AFIP. Las facturas emitidas en homo no tienen validez fiscal.

---

## 1. WSAA — Autenticación y Autorización

### Prerrequisitos

1. **Certificado X.509** emitido por AFIP (o auto-firmado solo para homo)
2. **Clave privada RSA** correspondiente al certificado
3. **CUIT** de la empresa representada
4. El CUIT debe tener el servicio habilitado en el Portal AFIP → "Administrador de Relaciones de Clave Fiscal"

### Generar certificado y clave (OpenSSL)

```bash
# 1. Generar clave privada RSA 2048
openssl genrsa -out empresa.key 2048

# 2. Generar CSR
openssl req -new -key empresa.key \
  -subj "/C=AR/O=Mi Empresa SA/CN=mi_empresa/serialNumber=CUIT 30712345678" \
  -out empresa.csr

# 3. Enviar empresa.csr a AFIP para firma → AFIP devuelve empresa.crt
# Para homologación, se puede auto-firmar:
openssl x509 -req -days 365 -in empresa.csr -signkey empresa.key -out empresa.crt
```

### Flujo de autenticación

```
1. Crear TRA (Ticket de Requerimiento de Acceso) — XML
2. Firmar TRA con clave privada + certificado → CMS (PKCS#7 / S/MIME)
3. POST al endpoint WSAA con el CMS → devuelve TA (Ticket de Acceso) XML
4. Parsear TA: extraer Token + Sign + FechaExpiracion
5. Usar Token + Sign en cada request al WS de negocio
```

### Estructura del TRA (XML a firmar)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<loginTicketRequest version="1.0">
  <header>
    <uniqueId>1234567890</uniqueId>
    <!-- generationTime y expirationTime en UTC, formato ISO 8601 -->
    <generationTime>2024-01-15T10:00:00</generationTime>
    <expirationTime>2024-01-15T22:00:00</expirationTime>
  </header>
  <service>wsfe</service>
</loginTicketRequest>
```

Nombre del servicio según WS destino:

| WS | Valor en `<service>` |
|---|---|
| WSFE | `wsfe` |
| WSFEX | `wsfexv1` |
| WSFECred | `wsfecred` |
| Padrón A5 | `ws_sr_padron_a5` |

### Firmar el TRA y obtener el TA (pyafipws)

```python
from pyafipws.wsaa import WSAA

wsaa = WSAA()
wsaa.LanzarExcepciones = True  # raise exceptions on failure

# TTL máximo: 43200 segundos (12h)
tra = wsaa.CreateTRA(service="wsfe", ttl=43200)
cms = wsaa.SignTRA(tra, cert_pem_text, key_pem_text)

# Enviar a WSAA
ta_xml = wsaa.CallWSAA(
    cms,
    url="https://wsaahomo.afip.gov.ar/ws/services/LoginCms"
)

# Parsear respuesta
wsaa.AnalizarXml(xml=ta_xml)
token      = wsaa.ObtenerTagXml("token")
sign       = wsaa.ObtenerTagXml("sign")
expiration = wsaa.ObtenerTagXml("expirationTime")
```

### Estructura del TA (respuesta XML de WSAA)

```xml
<loginTicketResponse version="1.0">
  <header>
    <source>CN=wsaahomo, ...</source>
    <destination>CN=mi_empresa, ...</destination>
    <uniqueId>1234567890</uniqueId>
    <generationTime>2024-01-15T10:00:00.000-03:00</generationTime>
    <expirationTime>2024-01-15T22:00:00.000-03:00</expirationTime>
  </header>
  <credentials>
    <token>eyJhbGciOiJSUzI1NiJ9...</token>
    <sign>AbCdEf1234...</sign>
  </credentials>
</loginTicketResponse>
```

### Parsear la fecha de expiración

```python
from datetime import datetime

# Formato: "2024-01-15T22:00:00.123-03:00"
# Truncar milisegundos:
exptime_iso = expiration[:expiration.rfind('.') + 4]
exp_dt = datetime.strptime(exptime_iso, '%Y-%m-%dT%H:%M:%S.%f')
```

### Caché del Token

El token dura 12 horas. Guardar Token + Sign + FechaExpiracion en base de datos y reutilizar. Renovar solo cuando `datetime.now() > exp_dt`. Nunca pedir un token nuevo por cada factura.

---

## 2. WSFE — Facturación Electrónica Mercado Interno

### Conectar

```python
from pyafipws.wsfev1 import WSFEv1

ws = WSFEv1()
ws.LanzarExcepciones = True
ws.Conectar(wsdl="https://wswhomo.afip.gov.ar/wsfev1/service.asmx?WSDL")
ws.Cuit  = "30712345678"  # CUIT del emisor, sin guiones
ws.Token = token
ws.Sign  = sign
```

### Obtener el último número autorizado

Siempre consultar antes de emitir para obtener el número correlativo correcto.

```python
ultimo = ws.CompUltimoAutorizado(tipo_cbte=6, punto_vta=1)
numero_a_emitir = int(ultimo or 0) + 1
```

### Armar y solicitar el CAE

```python
# Paso 1: Crear la factura en memoria
ws.CrearFactura(
    tipo_cbte   = 6,            # tipo de comprobante AFIP
    punto_vta   = 1,            # punto de venta (entero)
    fecha_cbte  = "20240115",   # yyyymmdd
    concepto    = 1,            # 1=Productos, 2=Servicios, 3=Ambos
    tipo_doc    = 80,           # tipo documento receptor
    nro_doc     = "20301234567",# documento del receptor (string)
    cbt_desde   = 1,            # número desde
    cbt_hasta   = 1,            # número hasta (igual si es una sola factura)
    imp_total   = 1210.00,      # total de la factura
    imp_tot_conc= 0.00,         # neto no gravado
    imp_neto    = 1000.00,      # neto gravado (base IVA)
    imp_iva     = 210.00,       # total IVA
    imp_trib    = 0.00,         # total otros tributos (percepciones)
    imp_op_ex   = 0.00,         # operaciones exentas
    moneda_id   = "PES",        # código de moneda
    moneda_ctz  = 1.0,          # cotización (1.0 para pesos)
    cond_iva_receptor = 5,      # condición IVA del receptor
    # Solo para concepto 2 o 3 (servicios):
    fecha_venc_pago  = "20240131",
    fecha_serv_desde = "20240101",
    fecha_serv_hasta = "20240131",
    # Para facturas en moneda extranjera que anulan:
    cancela_misma_mon_ext = "N",
)

# Paso 2: Líneas de IVA (una por alícuota)
ws.AgregarIva(
    iva_id  = 5,        # código IVA AFIP
    base_imp= 1000.00,  # base imponible
    importe = 210.00,   # monto de IVA
)

# Paso 3: Otros tributos (percepciones, impuestos internos) — opcional
ws.AgregarTributo(
    tributo_id = 2,     # 1=Nacional, 2=Provincial, 3=Municipal, 4=Internos, 99=Otro
    desc       = "Percepción IIBB Bs.As.",
    base_imp   = 1000.00,
    alic       = 2.5,
    importe    = 25.00,
)

# Paso 4: Comprobante asociado (para NC / ND) — opcional
ws.AgregarCmpAsoc(
    tipo    = 6,            # tipo del comprobante original
    pto_vta = 1,
    nro     = 1,
    cuit    = "30712345678",# CUIT del emisor original
    fecha   = "20240115",
)

# Paso 5: Período de comprobantes asociados (FCE) — opcional
ws.AgregarPeriodoComprobantesAsociados(
    fecha_desde="20240101",
    fecha_hasta="20240131",
)

# Paso 6: Campos opcionales (CBU para FCE, etc.)
ws.AgregarOpcional(opcional_id=2101, valor="CBU1234567890123456789012")

# Paso 7: Solicitar el CAE
ws.CAESolicitar()

# Paso 8: Leer resultado
print(ws.Resultado)    # "A"=Aprobado  "R"=Rechazado  "O"=Observado
print(ws.CAE)          # "12345678901234" — 14 dígitos
print(ws.Vencimiento)  # "20240125" — fecha límite de entrega al cliente
print(ws.CbteNro)      # número asignado
print(ws.FechaCbte)
print(ws.PuntoVenta)
print(ws.ErrMsg)       # errores
print(ws.Obs)          # observaciones
```

### Consultar un comprobante ya emitido

```python
ws.CompConsultar(tipo_cbte=6, punto_vta=1, cbte_nro=1)
print(ws.CAE)
```

### Consultar cotización de moneda

```python
ws.ParamGetCotizacion(mon_id="DOL")
print(ws.Cotizacion)
# AFIP no cotiza en tiempo real — usar el día hábil anterior
```

### Sincronizar tablas de parámetros

```python
# Devuelven lista de strings separados por ";"
for item in ws.ParamGetTiposIva(sep=";"):
    code, desc, desde, hasta = item.split(";")

for item in ws.ParamGetTiposMonedas(sep=";"):
    print(item)

for item in ws.ParamGetPtosVenta(sep=";"):
    print(item)

for item in ws.ParamGetTiposOpcional(sep=";"):
    print(item)
```

---

## 3. Tablas AFIP — Códigos de referencia

### Tipos de comprobante (CbteTipo / tipo_cbte)

| Código | Descripción |
|---|---|
| 1 | Factura A |
| 2 | Nota de Débito A |
| 3 | Nota de Crédito A |
| 6 | Factura B |
| 7 | Nota de Débito B |
| 8 | Nota de Crédito B |
| 11 | Factura C |
| 12 | Nota de Débito C |
| 13 | Nota de Crédito C |
| 51 | Factura M |
| 52 | Nota de Débito M |
| 53 | Nota de Crédito M |
| 19 | Factura de Exportación → usar WSFEX |
| 20 | Nota de Débito de Exportación |
| 21 | Nota de Crédito de Exportación |
| 201 | Factura de Crédito Electrónica MiPyME A (FCE) |
| 202 | Nota de Débito Electrónica MiPyME A |
| 203 | Nota de Crédito Electrónica MiPyME A |
| 206 | Factura de Crédito Electrónica MiPyME B |
| 207 | Nota de Débito Electrónica MiPyME B |
| 208 | Nota de Crédito Electrónica MiPyME B |
| 211 | Factura de Crédito Electrónica MiPyME C |

### Tipos de IVA (IvaId / iva_id)

| Código | Alícuota |
|---|---|
| 3 | 0% |
| 4 | 10.5% |
| 5 | 21% |
| 6 | 27% |
| 8 | 5% |
| 9 | 2.5% |

### Tipos de documento receptor (DocTipo / tipo_doc)

| Código | Descripción |
|---|---|
| 80 | CUIT |
| 86 | CUIL |
| 87 | CDI |
| 89 | LE |
| 90 | LC |
| 96 | DNI |
| 94 | Pasaporte |
| 99 | Consumidor Final (usar nro_doc="0") |

### Condición IVA receptor (CondicionIVAReceptorId / cond_iva_receptor)

| Código | Descripción |
|---|---|
| 1 | IVA Responsable Inscripto |
| 2 | IVA Responsable No Inscripto |
| 3 | IVA No Responsable |
| 4 | IVA Sujeto Exento |
| 5 | Consumidor Final |
| 6 | Responsable Monotributo |
| 7 | Sujeto No Categorizado |
| 8 | Importador del Exterior |
| 9 | Cliente del Exterior |
| 10 | IVA Liberado – Ley Nº 19.640 |
| 11 | IVA Responsable Inscripto – Agente de Percepción |
| 13 | Monotributista Social |

### Concepto (concepto)

| Código | Tipo | FchServDesde/Hasta | FchVtoPago |
|---|---|---|---|
| 1 | Productos | No requerido | No requerido |
| 2 | Servicios | **Obligatorio** | **Obligatorio** |
| 3 | Productos y Servicios | **Obligatorio** | **Obligatorio** |

### Tipos de tributos adicionales (tributo_id)

| Código | Descripción |
|---|---|
| 1 | Impuestos nacionales |
| 2 | Impuestos provinciales |
| 3 | Impuestos municipales |
| 4 | Impuestos internos |
| 99 | Otro |

### Monedas (MonId / moneda_id) — principales

| Código | Moneda |
|---|---|
| `PES` | Pesos Argentinos |
| `DOL` | Dólar Estadounidense |
| `EUR` | Euro |
| `BRL` | Real Brasileño |
| `CHF` | Franco Suizo |

### Campos opcionales relevantes (opcional_id)

| Código | Descripción | Comprobante |
|---|---|---|
| 2101 | CBU del emisor | FCE A/B/C (**obligatorio**) |
| 27 | Referencia comercial | FCE (opcional) |
| 22 | Indicador anulación (`S`/`N`) | FCE NC/ND de anulación |

---

## 4. Resultado de la autorización

```
ws.Resultado:
  "A" → Aprobado   — CAE emitido. Guardar ws.CAE y ws.Vencimiento.
  "R" → Rechazado  — ws.ErrMsg explica el motivo. No hay CAE.
  "O" → Observado  — Aprobado con observaciones. CAE emitido, pero revisar ws.Obs.
```

### Campos de la respuesta

```python
ws.CAE           # "12345678901234" — código autorización (14 dígitos)
ws.Vencimiento   # "20240125" — yyyymmdd — fecha límite para entregar al cliente
ws.CbteNro       # número de comprobante asignado por AFIP
ws.FechaCbte     # fecha del comprobante confirmada
ws.PuntoVenta    # punto de venta
ws.ErrMsg        # errores (string)
ws.Errores       # lista de strings "código: descripción"
ws.Obs           # observaciones (string)
ws.Observaciones # lista de strings
ws.Eventos       # eventos informativos del sistema AFIP
ws.XmlRequest    # XML enviado → log para auditoría
ws.XmlResponse   # XML recibido
```

### Código de barras en el comprobante impreso (PDF417)

```python
# Se forma concatenando:
barcode_data = (
    f"{cuit_emisor}"           # 11 dígitos, sin guiones
    f"{tipo_cbte:02d}"         # 2 dígitos
    f"{punto_vta:05d}"         # 5 dígitos
    f"{cae}"                   # 14 dígitos
    f"{vencimiento_yyyymmdd}"  # 8 dígitos
)
# Ejemplo: "3071234567806000011234567890123420240125"
# Formato de barras: PDF417
```

---

## 5. WSFEX — Facturas de Exportación

Para comprobantes tipos 19, 20, 21 (exportación definitiva y otros).

### Conectar

```python
from pyafipws.wsfexv1 import WSFEXv1

ws = WSFEXv1()
ws.LanzarExcepciones = True
ws.Conectar(wsdl="https://wswhomo.afip.gov.ar/wsfexv1/service.asmx?WSDL")
ws.Cuit  = "30712345678"
ws.Token = token
ws.Sign  = sign
```

### Emitir factura de exportación

```python
ws.CrearFactura(
    tipo_cbte         = 19,
    punto_vta         = 1,
    fecha_cbte        = "20240115",
    tipo_expo         = 1,              # 1=Definitiva, 4=Otros
    permiso_existente = "N",            # S/N — si ya existe permiso de embarque
    dst_cmp           = 203,            # código país destino (tabla WSFEX)
    cliente           = "John Doe",
    cuit_pais_cliente = "50000000016",  # CUIT del país (ver tabla AFIP)
    domicilio_cliente = "123 Main St, New York",
    id_impositivo     = "US-TaxID-123", # número fiscal cliente en su país
    moneda_id         = "DOL",
    moneda_ctz        = 900.0,          # cotización ARS/USD
    obs_comerciales   = "Exported goods as per PO-2024-01",
    obs               = "",
    forma_pago        = "30 days",
    incoterms         = "FOB",
    incoterms_ds      = "Free On Board",
    idioma_cbte       = 1,              # 1=Español, 2=Inglés, 3=Portugués
    imp_total         = 1000.00,
    cbt_desde         = 1,
    cbt_hasta         = 1,
)

# Permiso de embarque (si permiso_existente="S")
ws.AgregarPermiso(id_permiso="12345678901234AB", dst_merc=203)

# Líneas de detalle (obligatorio en WSFEX)
ws.AgregarItem(
    codigo    = "PROD001",
    ds        = "Producto exportado",
    qty       = 10,
    umed      = 1,          # código UoM tabla WSFEX (1=unidades)
    precio_unit = 100.0,
    imp_bonif = 0.0,
    imp_total = 1000.0,
)

ws.Authorize(id=1)   # id = número único de esta solicitud (no el nro de factura)
```

---

## 6. WSFECred — Facturas de Crédito Electrónica MiPyME (FCE)

Se emiten con WSFE normal (tipos 201/206/211), pero con restricciones adicionales:

- El receptor debe ser empresa (no consumidor final, no monotributista)
- **Obligatorio**: campo opcional `2101` con el CBU del emisor
- La FCE queda en estado "Pendiente de Aceptación" hasta que el comprador la confirma en AFIP

```python
# Emitir FCE con WSFE (tipo 201 = FCE A)
ws.CrearFactura(tipo_cbte=201, ...)
ws.AgregarIva(...)

# CBU del emisor — obligatorio
ws.AgregarOpcional(opcional_id=2101, valor="CBU1234567890123456789012")

# Referencia comercial — opcional pero recomendado
ws.AgregarOpcional(opcional_id=27, valor="OC-2024-001")

ws.CAESolicitar()
```

### Consultar estado de FCEs (WSFECred)

```python
from pyafipws.wsfecred import WSFECred

wsfecred = WSFECred()
wsfecred.Conectar(wsdl="https://fwshomo.afip.gov.ar/wsfecred/FECredService?wsdl")
wsfecred.CUIT  = "30712345678"
wsfecred.Token = token
wsfecred.Sign  = sign

# FCEs emitidas en un período
resultado = wsfecred.ConsultarCbtesEmitidosEntreFechas(
    fecha_desde="20240101",
    fecha_hasta="20240131",
    cuit_comprador="30987654321",  # opcional, filtra por comprador
)
```

---

## 7. WS Padrón A5 — Consulta de Contribuyentes

Permite consultar datos fiscales de cualquier CUIT en tiempo real.

### Conectar y consultar

```python
from pyafipws.ws_sr_padron import WSSrPadronA5

ws = WSSrPadronA5()
ws.LanzarExcepciones = True
ws.Conectar(wsdl="https://awshomo.afip.gov.ar/sr-padron/webservices/personaServiceA5?wsdl")
ws.CUIT  = "30712345678"   # CUIT del consultante (tu empresa)
ws.Token = token
ws.Sign  = sign

ws.Consultar(id_persona="20301234567")  # CUIT a consultar
```

### Datos retornados

```python
ws.TipoPersona   # "FISICA" o "JURIDICA"
ws.IdPersona     # CUIT consultado
ws.RazonSocial   # razón social (jurídicas)
ws.Nombre        # nombre (físicas)
ws.Apellido      # apellido (físicas)
ws.EstadoClave   # "ACTIVO" | "INACTIVO" | "BLOQUEADO" | "INEXISTENTE"
ws.Domicilio     # dict: {calle, numero, localidad, provincia, codigoPostal}
ws.Datos         # dict completo con toda la respuesta

# Impuestos inscriptos (lista de dicts)
# Cada elemento: {idImpuesto, descripcion, periodo}
# Códigos relevantes:
#   11 → IVA Responsable Inscripto
#   30 → Ganancias
#   32 → IVA No Inscripto / Exento
#   301 → Monotributo

# Actividades económicas (lista)
# Cada elemento: {idActividad, descripcion, periodo}

# Categoría de monotributo
ws.Categoria     # "A", "B", "C"... si es monotributista
```

---

## 8. Manejo de errores

### Tipos de error

| Tipo | Detección | Descripción |
|---|---|---|
| Error SOAP | `except SoapFault` | Problema de protocolo / red |
| Rechazo AFIP | `ws.Resultado == "R"` | Datos inválidos de negocio |
| Observación AFIP | `ws.Resultado == "O"` | Aprobado con aviso |
| Error interno pyafipws | `ws.Excepcion` | Ya parseado como string legible |
| Timeout / infra | Exception genérica | AFIP no responde |

### Patrón de manejo recomendado

```python
from pysimplesoap.client import SoapFault

try:
    ws.CAESolicitar()
except SoapFault as e:
    error = f"SOAP {e.faultcode}: {e.faultstring}"
except Exception as e:
    error = ws.Excepcion or str(e)
    # ws.Excepcion ya parsea el XML de error AFIP → más legible que str(e)

# Errores de negocio (no excepción, sino resultado "R")
if ws.ErrMsg and "0: ok" not in ws.ErrMsg.lower():
    for err in (ws.Errores or []):
        print(err)   # "700: El importe total es incorrecto"
```

### Errores AFIP frecuentes

| Código | Causa | Solución |
|---|---|---|
| `10001` | Certificado inválido o vencido | Renovar certificado en AFIP |
| `10002` | CUIT no habilitado para el servicio | Agregar servicio en "Administrador de Relaciones" AFIP |
| `10003` | Token inválido | Renovar vía WSAA |
| `700` | `imp_total` no cuadra | Verificar: `total == neto + iva + trib + ex + no_grav` |
| `701` | Tipo doc + nro inválido para el comprobante | Factura A requiere DocTipo=80 (CUIT), no 99 |
| `800` | Número no correlativo | Consultar `CompUltimoAutorizado` y sumar 1 |
| `10016` | Punto de venta no habilitado | Crear el POS en portal AFIP y sincronizar tablas |

---

## 9. Validaciones previas obligatorias

```
✓ imp_total = imp_neto + imp_iva + imp_trib + imp_op_ex + imp_tot_conc
  (todos con exactamente 2 decimales)

✓ tipo_cbte A (1,2,3) → tipo_doc debe ser 80 (CUIT), nunca 99

✓ concepto 2 o 3 → fecha_serv_desde, fecha_serv_hasta, fecha_venc_pago obligatorios

✓ moneda_id ≠ "PES" → moneda_ctz debe ser cotización real del día hábil anterior
  (AFIP no cotiza en tiempo real; usar el WS de cotización o nolaborables.com.ar para
   determinar el día hábil anterior)

✓ cbt_desde == cbt_hasta (AFIP ya no acepta lotes de más de un comprobante por request)

✓ cbt_desde == CompUltimoAutorizado(tipo, pto_vta) + 1

✓ FCE (201/206/211) → AgregarOpcional(2101, CBU) obligatorio

✓ NC o ND → AgregarCmpAsoc() referenciando la factura original

✓ Todos los importes deben estar redondeados a 2 decimales
```

### Redondeo correcto de importes

```python
from decimal import Decimal, ROUND_HALF_UP

def afip_round(value: float) -> float:
    """Redondeo bancario correcto para evitar errores de floating point."""
    return float(Decimal(str(value)).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP))
```

---

## 10. Ejemplo completo funcional (WSAA + WSFE Factura B)

```python
from pyafipws.wsaa import WSAA
from pyafipws.wsfev1 import WSFEv1
from pysimplesoap.client import SoapFault
from datetime import datetime

HOMO  = True
CUIT  = "30712345678"
CERT  = open("empresa.crt").read()
KEY   = open("empresa.key").read()

# ─── 1. Autenticar ────────────────────────────────────────────────────────────
wsaa = WSAA()
wsaa.LanzarExcepciones = True
tra = wsaa.CreateTRA(service="wsfe", ttl=43200)
cms = wsaa.SignTRA(tra, CERT, KEY)
ta  = wsaa.CallWSAA(
    cms,
    url="https://wsaahomo.afip.gov.ar/ws/services/LoginCms"
        if HOMO else "https://wsaa.afip.gov.ar/ws/services/LoginCms"
)
wsaa.AnalizarXml(xml=ta)
token = wsaa.ObtenerTagXml("token")
sign  = wsaa.ObtenerTagXml("sign")

# ─── 2. Conectar a WSFE ───────────────────────────────────────────────────────
ws = WSFEv1()
ws.LanzarExcepciones = True
ws.Conectar(wsdl=(
    "https://wswhomo.afip.gov.ar/wsfev1/service.asmx?WSDL"
    if HOMO else "https://servicios1.afip.gov.ar/wsfev1/service.asmx?WSDL"
))
ws.Cuit  = CUIT
ws.Token = token
ws.Sign  = sign

# ─── 3. Número siguiente ──────────────────────────────────────────────────────
tipo_cbte = 6    # Factura B
punto_vta = 1
ultimo    = int(ws.CompUltimoAutorizado(tipo_cbte=tipo_cbte, punto_vta=punto_vta) or 0)
numero    = ultimo + 1

# ─── 4. Emitir ────────────────────────────────────────────────────────────────
ws.CrearFactura(
    tipo_cbte=tipo_cbte, punto_vta=punto_vta,
    fecha_cbte=datetime.today().strftime("%Y%m%d"),
    concepto=1,           # Productos
    tipo_doc=99, nro_doc="0",   # Consumidor Final
    cbt_desde=numero, cbt_hasta=numero,
    imp_total=1210.00, imp_neto=1000.00, imp_iva=210.00,
    imp_tot_conc=0.00, imp_op_ex=0.00, imp_trib=0.00,
    moneda_id="PES", moneda_ctz=1.0,
    cond_iva_receptor=5,  # Consumidor Final
)
ws.AgregarIva(iva_id=5, base_imp=1000.00, importe=210.00)

# ─── 5. Solicitar CAE ─────────────────────────────────────────────────────────
error = ""
try:
    ws.CAESolicitar()
except SoapFault as e:
    error = f"SOAP {e.faultcode}: {e.faultstring}"
except Exception as e:
    error = ws.Excepcion or str(e)

if ws.Resultado == "A":
    print(f"Aprobado — CAE: {ws.CAE}  Vence: {ws.Vencimiento}")
    print(f"Nro: {str(punto_vta).zfill(5)}-{str(ws.CbteNro).zfill(8)}")
else:
    print(f"Rechazado — {ws.ErrMsg or error}")
```

---

## 11. pyafipws — Librería Python

```bash
pip install pyafipws
```

### Clases principales

| Clase | WS | Import |
|---|---|---|
| `WSAA` | Autenticación | `from pyafipws.wsaa import WSAA` |
| `WSFEv1` | Facturación mercado interno | `from pyafipws.wsfev1 import WSFEv1` |
| `WSFEXv1` | Facturas de exportación | `from pyafipws.wsfexv1 import WSFEXv1` |
| `WSFECred` | FCE MiPyME | `from pyafipws.wsfecred import WSFECred` |
| `WSSrPadronA5` | Padrón contribuyentes | `from pyafipws.ws_sr_padron import WSSrPadronA5` |

### Atributos de resultado comunes

```python
ws.Resultado      # "A" / "R" / "O"
ws.CAE            # código de autorización
ws.Vencimiento    # yyyymmdd
ws.ErrMsg         # error string
ws.Errores        # lista de errores
ws.Obs            # observación string
ws.Observaciones  # lista de observaciones
ws.Excepcion      # excepción interna pyafipws (ya parseada)
ws.XmlRequest     # XML enviado (para logs)
ws.XmlResponse    # XML recibido
```

---

## Ver también

- [[Localización Argentina/l10n_ar_eynes|l10n_ar_eynes]] — implementación en Odoo
- [[Localización Argentina/Percepciones y Retenciones|Percepciones y Retenciones]] — tributos en la factura
- [[Plan de Capacitación|Plan de Capacitación]] — ejercicios de trazado del flujo
- Documentación oficial AFIP: https://www.afip.gob.ar/ws/documentacion/
- pyafipws GitHub: https://github.com/PyAr/pyafipws
