# doomigrate — Migración de datos entre versiones de Odoo

Herramienta Eynes para migrar registros entre instancias Odoo vía XML-RPC + click-odoo.
Repo: `/home/ari3l/eynes/doomigrate/`

---

## Flujo general

```
Odoo ORIGEN                  Archivos locales              Odoo DESTINO
(cualquier versión)          (JSON intermedios)            (cualquier versión)

[XML-RPC read]   ──get──►  data/                ──write──►  [ORM create/write]
                            └─ res_partner.json
                ──transform──►  data_new/
                                └─ res_partner.json
```

**Tres fases independientes**:

| Fase | Comando | Corre en | Hace |
|---|---|---|---|
| **get** | `python3 doomigrate.py ... get` | cualquier máquina | Lee origen vía XML-RPC → JSON |
| **transform** | `python3 doomigrate.py ... transform` | cualquier máquina | Transforma JSON → JSON nuevo |
| **write** | `python3 doomigrate.py -d <db> ... write` | destino (click-odoo) | Escribe en Odoo destino vía ORM |

---

## Setup

```bash
cd /home/ari3l/eynes/doomigrate/

# Dependencias
pip install click click-odoo

# Editar la configuración
cp config.py config.py.bak
nano config.py
```

Si el destino es un entorno Doodba, el `write` se ejecuta **desde adentro del contenedor**:

```bash
# Entrar al contenedor de Odoo destino
docker compose run --rm odoo bash

# Dentro del contenedor, ir al directorio del script
cd /path/to/doomigrate

# Ejecutar write
python3 doomigrate.py -d nombre_db --log-level=error write
```

> Si el origen tiene Doodba: whitelistear la IP de la máquina que corre `get` en el `common.yaml` del origen.

---

## Ejecución paso a paso

```bash
# 1. Extraer datos del origen
python3 doomigrate.py -d cualquier_db --log-level=error get
# → crea: data/res_partner.json, data/res_country.json, etc.

# 2. Verificar qué se extrajo
python3 doomigrate.py -d cualquier_db --log-level=error info
# → imprime: res.partner: 1542 records collected

# 3. Transformar
python3 doomigrate.py -d cualquier_db --log-level=error transform
# → crea: data_new/res_partner.json, data_new/res_country.json, etc.

# 4. Escribir en destino (desde el entorno destino)
python3 doomigrate.py -d nombre_db_destino --log-level=error write
```

> `-d` es requerido por click-odoo pero en las fases `get` y `transform` no se usa Odoo — puede pasarse cualquier valor.

### Reanudar tras una interrupción

Las fases `get` y `write` tienen checkpoints automáticos. Si el proceso se interrumpe:

```bash
# Simplemente volver a ejecutar — retoma desde el último checkpoint
python3 doomigrate.py -d db --log-level=error get    # continúa desde IDs no procesados
python3 doomigrate.py -d db --log-level=error write   # continúa desde último ID escrito
```

Para **reiniciar desde cero** (limpiar checkpoints):

```bash
rm -rf checkpoints/ write_checkpoints/ data/ data_new/ logs/
```

---

## `config.py` — Referencia completa

### Conexión al origen

```python
SOURCE_DB = {
    'host': 'https://cliente.staging.eynes.com.ar',  # URL completa (con https://)
    'port': 80,       # generalmente 80 (http) o 443 (https)
    'database': 'prod',
    'user': 'admin',
    'password': 'admin',
    'version': 7,     # versión API XML-RPC: 7 para Odoo < 9, ≥9 usa xmlrpc/2
}
```

> La versión API no es la versión de Odoo: `version >= 9` usa endpoint `xmlrpc/2`, el resto usa `xmlrpc`. Odoo 12+ → usar `version: 12` (o cualquier número ≥ 9).

### Modelo principal y dominio

```python
MIGRATE_MODEL = "res.partner"      # modelo raíz de la migración
BASE_SEARCH_DOMAIN = []            # dominio ORM para filtrar registros del modelo raíz

# Ejemplos de dominios útiles:
BASE_SEARCH_DOMAIN = [('id', '<', 10000)]                  # solo primeros 10k
BASE_SEARCH_DOMAIN = [('id', 'in', [63994, 759, 1230])]    # IDs específicos
BASE_SEARCH_DOMAIN = [('active', 'in', [True, False])]     # incluir archivados
BASE_SEARCH_DOMAIN = [('create_date', '>=', '2023-01-01')] # por fecha
```

### Campos excluidos globalmente

```python
EXCLUDED_FIELDS = [
    "company_id",    # evita conflictos multi-empresa
    "company_ids",
    "write_uid",     # no migrar metadatos de auditoría
    "create_uid",
]
```

Estos campos se ignoran en **todos** los modelos. Agregar aquí campos técnicos que siempre causan problemas.

### Directorios

```python
CHECKPOINT_DIR      = './checkpoints'        # checkpoints de lectura (get)
WRITE_CHECKPOINT_DIR = './write_checkpoints' # checkpoints de escritura (write)
DATA_DIR            = './data'               # JSON crudos del origen
TRANSFORMED_DIR     = "./data_new"           # JSON transformados (input del write)
```

---

## `MODELS_CONFIG` — Todas las opciones

```python
MODELS_CONFIG = {
    "nombre.modelo": {

        # OBLIGATORIO: claves para identificar si el registro ya existe en destino
        # Si existe → update, si no → create
        "keys": ["vat", "name"],

        # Campos a extraer. Si no se especifica → todos los campos del modelo
        "fields": ["name", "vat", "email", "phone", "partner_type_id"],

        # Campos a ignorar para este modelo (además de EXCLUDED_FIELDS)
        "fields_ignore": ["child_contact_ids", "website_message_ids"],

        # Campos que se escriben en destino (subset de los campos transformados)
        # Si no se especifica → todos los campos preparados
        "fields_write": ["name", "vat", "email"],

        # Transformaciones
        "transform": {

            # Modificar campos existentes
            "fields": {
                "nombre_campo_origen": {
                    "new_field": "nombre_campo_destino",        # renombrar el campo
                    "transform_method": lambda v: v.upper(),   # transformar el valor
                    "new_field_type": "integer:string",         # transformación de tipo
                },
            },

            # Crear campos nuevos en el registro transformado
            "new_fields": {
                "display_name": lambda r: "{} ({})".format(r.get("name"), r.get("vat")),
                "is_argentinian": lambda r: r.get("country_id") == [11, "Argentina"],
            },

            # Renombrar el modelo en destino
            "new_model_name": "nombre.modelo.nuevo",

            # Crear campos M2M a partir de campos planos (caso avanzado)
            "new_2m": {
                "tag_ids": {
                    "model": "res.partner.category",
                    "fields": {
                        "name": "category_name",  # campo en m2m ← campo en registro
                    },
                },
            },
        },

        # Registros por lote en get (default: 500)
        "batch_size": 1000,

        # No atravesar relaciones de este modelo recursivamente
        "stop": True,

        # No verificar existencia — siempre crear (útil para modelos sin clave natural)
        "force_create": True,

        # Campos que se actualizan vía SQL directo (bypasa ORM — usar con precaución)
        "FORCE_QUERY_FIELDS": ["state"],
    },
}
```

### Transformaciones de tipo disponibles

| Código | Desde → Hasta |
|---|---|
| `"integer:string"` | int → str |
| `"string:integer"` | str → int |
| `"float:string"` | float → str |
| `"string:float"` | str → float |
| `"boolean:string"` | bool → str |
| `"string:boolean"` | str → bool |
| `"o2m:m2m"` | One2many → Many2many |
| `"m2m:o2m"` | Many2many → One2many |
| `"o2m:m2o"` | One2many → Many2one (toma primer elemento) |
| `"m2m:m2o"` | Many2many → Many2one (toma primer elemento) |
| `"m2o:o2m"` | Many2one → One2many |
| `"integer:m2o"` | int (ID crudo) → Many2one |

---

## Cómo funciona la extracción (`get_data.py`)

### Conexión XML-RPC

```python
# DataCollector conecta al origen en __init__
common = xmlrpc.client.ServerProxy('{host}/xmlrpc/2/common')
models = xmlrpc.client.ServerProxy('{host}/xmlrpc/2/object')
uid = common.authenticate(db, user, password, {})

# Cada read usa execute_kw
records = models.execute_kw(db, uid, password,
    'res.partner', 'read',
    record_ids,
    fields_to_read
)
```

### Traversal recursivo

El `get` parte de `MIGRATE_MODEL` con `BASE_SEARCH_DOMAIN` y **profundiza automáticamente** por todos los campos relacionales que encuentre:

```
res.partner (MIGRATE_MODEL)
    ├── state_id → res.country.state (si está en MODELS_CONFIG)
    ├── country_id → res.country (si está en MODELS_CONFIG)
    ├── category_id → res.partner.category (si está en MODELS_CONFIG)
    └── bank_ids → res.partner.bank (si está en MODELS_CONFIG)
```

**Cuándo profundiza**: si el modelo relacionado está en `MODELS_CONFIG` O si el modelo origen no tiene `"stop": True`.
**Cuándo para**: si el modelo tiene `"stop": True` en su config.

### Formato de los datos extraídos

XML-RPC devuelve los campos de la siguiente forma:

```python
# Char / Integer / Float / Boolean → valor directo
{"name": "Empresa S.A.", "active": True, "credit_limit": 50000.0}

# Many2one → [id, display_name]
{"country_id": [11, "Argentina"], "state_id": [7, "Buenos Aires"]}

# Many2many → [id1, id2, id3]
{"category_id": [3, 7, 12]}

# One2many → [id1, id2, id3]  (solo IDs, no los registros)
{"bank_ids": [45, 46]}
```

### Checkpoints de lectura

Cada batch procesado guarda en `checkpoints/res_partner_checkpoint.json`:

```json
{"processed_ids": [1, 2, 3, 4, 5, ...]}
```

Si el proceso se interrumpe, al reiniciar busca `('id', 'not in', processed_ids)` para saltar los ya extraídos.

> **Nota SSL**: el get usa `ssl._create_unverified_context()` para ignorar errores de certificado. Funciona con certificados autofirmados (staging).

---

## Cómo funciona la transformación (`transform_data.py`)

Lee cada `data/*.json`, aplica las reglas de `MODELS_CONFIG[modelo]["transform"]` y guarda en `data_new/*.json`.

### Orden de aplicación

1. Por cada campo del registro:
   - Si tiene `transform_method` (lambda): lo aplica
   - Si tiene `new_field_type`: usa el método de tipo (tabla arriba)
   - Si tiene `new_field`: renombra el campo
   - Si no tiene nada: copia el valor sin cambios
2. Agrega los `new_fields` (lambdas que reciben el registro completo)
3. Procesa `new_2m` (campos M2M construidos desde campos planos)

### Ejemplo real

```python
# Origen (data/res_partner.json):
{"id": 1, "vat": "30-12345678-9", "type": "default", "property_account_receivable": [15, "Deudores"]}

# Config:
"res.partner": {
    "transform": {
        "fields": {
            "vat": {
                "transform_method": lambda cuit: ''.join(filter(str.isdigit, str(cuit))),
            },
            "type": {
                "transform_method": lambda t: "contact" if t == "default" else t,
            },
            "property_account_receivable": {
                "new_field": "property_account_receivable_id",
            },
        },
    },
}

# Resultado (data_new/res_partner.json):
{"id": 1, "vat": "30123456789", "type": "contact", "property_account_receivable_id": [15, "Deudores"]}
```

---

## Cómo funciona la escritura (`write_data.py`)

Corre **dentro de Odoo destino** vía click-odoo. Tiene acceso directo al ORM con `env`.

### Flujo por registro

```
Para cada registro en data_new/<MIGRATE_MODEL>.json:
    1. Preparar datos (resolver relaciones)
    2. Buscar si ya existe: env[model].search(domain_por_keys, limit=1)
    3. Si existe → comparar campos → write() solo los que cambiaron
    4. Si no existe → create() con savepoint (no aborta si falla)
    5. Procesar campos One2many (después de crear el registro principal)
    6. Guardar checkpoint
```

### Resolución de relaciones en write

**Many2one** (`[id_origen, nombre]`):
1. Busca el registro relacionado en `data_new/<related_model>.json` por id_origen
2. Busca en Odoo destino por las `keys` del modelo relacionado
3. Si no existe en destino → lo crea recursivamente
4. Si no está en JSON → intenta buscar por `name` en Odoo destino

**Many2many** (`[id1, id2, id3]`):
1. Para cada id: resuelve igual que M2O
2. Genera `[(6, 0, [new_id1, new_id2, ...])]` para Odoo

**One2many**:
1. Se procesa **después** de crear el registro principal (necesita el ID del padre)
2. Para cada related_id: busca en JSON y llama `_create_or_update_record` con `inverse_name = parent_id`
3. Vincula con `[(6, 0, related_ids)]`

### `keys` — La clave del upsert

Las `keys` definen cómo se identifica si un registro ya existe en destino:

```python
# Con keys: ["vat", "name"]
# → busca: env['res.partner'].search([('vat', '=', '30123456789'), ('name', '=', 'Empresa SA')])

# Si el valor es una tupla [id, name] (M2O), usa el name:
# → busca: env['res.partner'].search([('country_id.name', '=', 'Argentina')])
```

> Elegir `keys` que sean **únicas y estables** en ambas versiones de Odoo. Para `res.partner` → `vat`. Para `product.template` → `default_code`. Para `account.account` → `code`.

### Cache de registros procesados

`DataWriter` mantiene `self.updated_records` como dict `{(model, key_values) → record}` para evitar procesar el mismo registro dos veces en la misma sesión:

```python
# Si ya se procesó (model, ('30123456789', 'Empresa SA')) → devuelve el record del cache
# Evita bucles infinitos en relaciones circulares
```

### `FORCE_QUERY_FIELDS` — SQL directo

Para campos que el ORM no puede escribir (ej. campos computed stored, o campos protegidos):

```python
"sale.order": {
    "FORCE_QUERY_FIELDS": ["state"],  # Escribe state con SQL directo
}
```

```python
# Genera: UPDATE "sale_order" SET state = 'done' WHERE id = 42
self.env.cr.execute('UPDATE "{}" SET {} = {} WHERE id = {}'.format(...))
```

---

## Manejo de errores

El `write` usa `savepoint` por registro — un fallo no aborta la transacción:

```python
with self.env.cr.savepoint():
    created_record = self.env[model].create(prepared_data)
self.env.cr.commit()   # commit después de cada registro exitoso
```

Los errores se acumulan en `self.exceptions` y se loguean en `logs/errors_write_data_YYYY-MM-DD.log`.

### Logs

```
logs/
├── get_data2025-01-15.log       # INFO de la extracción
├── errors_get_data_2025-01-15.log
├── write_data2025-01-15.log     # INFO de la escritura
└── errors_write_data_2025-01-15.log
```

Para ver errores en tiempo real:

```bash
tail -f logs/errors_write_data_$(date +%Y-%m-%d).log
```

---

## Recetas para casos comunes

### Migrar partners con sus cuentas bancarias

```python
MIGRATE_MODEL = "res.partner"
BASE_SEARCH_DOMAIN = []

MODELS_CONFIG = {
    "res.partner": {
        "keys": ["vat"],
        "fields": ["name", "vat", "email", "phone", "street", "city",
                   "country_id", "state_id", "bank_ids", "active"],
    },
    "res.partner.bank": {
        "keys": ["acc_number"],
        "fields": ["acc_number", "partner_id", "bank_id"],
    },
    "res.bank": {
        "keys": ["bic"],
        "stop": True,  # no seguir relaciones del banco
    },
    "res.country": {
        "keys": ["code"],
        "stop": True,
    },
    "res.country.state": {
        "keys": ["code", "country_id"],
        "stop": True,
    },
}
```

### Migrar productos con categorías y atributos

```python
MIGRATE_MODEL = "product.template"
BASE_SEARCH_DOMAIN = [('active', 'in', [True, False])]  # incluir archivados

MODELS_CONFIG = {
    "product.template": {
        "keys": ["default_code"],
        "fields": ["name", "default_code", "categ_id", "list_price",
                   "standard_price", "type", "active", "description"],
        "transform": {
            "fields": {
                "type": {
                    # v12 usa 'product', v17 usa 'consu'
                    "transform_method": lambda t: "consu" if t == "product" else t,
                },
            },
        },
    },
    "product.category": {
        "keys": ["complete_name"],
        "stop": True,
    },
}
```

### Migrar facturas (solo cabeceras, sin líneas)

```python
MIGRATE_MODEL = "account.move"
BASE_SEARCH_DOMAIN = [
    ('move_type', 'in', ['out_invoice', 'out_refund']),
    ('state', '=', 'posted'),
    ('invoice_date', '>=', '2023-01-01'),
]

MODELS_CONFIG = {
    "account.move": {
        "keys": ["name"],  # número de factura
        "fields": ["name", "partner_id", "invoice_date", "invoice_date_due",
                   "move_type", "amount_total", "state", "ref"],
        "fields_ignore": ["invoice_line_ids", "line_ids"],  # ignorar líneas
        "transform": {
            "fields": {
                # v12: journal_id era obligatorio, en v17 se auto-asigna
                "journal_id": {
                    "transform_method": lambda v: False,  # ignorar
                },
            },
        },
        "FORCE_QUERY_FIELDS": ["state"],  # state no se puede escribir por ORM en facturas
    },
    "res.partner": {
        "keys": ["vat"],
        "stop": True,
    },
}
```

### Renombrar modelo en destino (modelo que cambió de nombre entre versiones)

```python
# En Odoo 12: account.invoice
# En Odoo 17: account.move
MODELS_CONFIG = {
    "account.invoice": {
        "keys": ["number"],  # campo que en v12 era 'number'
        "transform": {
            "new_model_name": "account.move",
            "fields": {
                "number": {"new_field": "name"},  # renombrar campo también
            },
        },
    },
}
```

### Migrar solo campos específicos (update parcial en destino)

```python
# Solo actualizar el precio y descripción de productos ya existentes
MODELS_CONFIG = {
    "product.template": {
        "keys": ["default_code"],
        "fields": ["default_code", "list_price", "description"],
        "fields_write": ["list_price", "description"],  # no tocar otros campos
    },
}
```

---

## Opciones avanzadas

### `get_data_all.py` — Extraer todos los modelos

Hay una clase `DataCollectorAll` comentada en `doomigrate.py`. Extrae **todos** los modelos de la instancia (sin filtrar por `MODELS_CONFIG`). Útil para exploratorio, no para producción.

```bash
# Descomenten el import en doomigrate.py y:
python3 doomigrate.py -d db --log-level=error get_all
```

### `info` — Ver qué se extrajo

```bash
python3 doomigrate.py -d db --log-level=error info
# → res.partner: 1542 records collected
# → res.country: 240 records collected
# → ...
```

### Migración incremental (solo registros nuevos)

```python
# En una segunda ejecución, filtrar solo registros creados desde la última migración
BASE_SEARCH_DOMAIN = [('create_date', '>=', '2024-06-01')]
```

Los checkpoints aseguran que no se reprocesen registros ya migrados en runs anteriores.

---

## Diagnóstico y troubleshooting

### "Campo X no existe en el modelo Y"

El campo existe en origen pero fue renombrado o eliminado en destino. Soluciones:
1. Agregar el campo a `fields_ignore` del modelo
2. Usar `"new_field"` en transform para mapearlo al nuevo nombre

### "No se encontró ningún registro relacionado para X"

El modelo relacionado no está en `MODELS_CONFIG` y el registro no existe en destino.
- Si es un modelo de catálogo (países, monedas, etc.): agregar con `"stop": True` y `"keys"` apropiados
- Si el dato no importa: agregar el campo a `fields_ignore`

### "Error al crear registro" + ValidationError

El modelo tiene constrains que bloquean la creación. Causas comunes:
- Campo required no incluido en `fields`
- Uniqueness violation (el registro ya existe pero las `keys` no lo encontraron)
- Estado inválido (ej. intentar crear una factura en state `posted`)

### Checkpoint roto / loop infinito

```bash
# Resetear solo el checkpoint del modelo problemático
rm checkpoints/account_move_checkpoint.json
rm write_checkpoints/account_move_write_checkpoint.json
```

### El origen devuelve error en un campo específico

```python
# Ejemplo del código: res.currency ID 189 daba error en el origen
# Solución: filtrar ese ID en el dominio o comentar en collect_all_records:
# if model == "res.currency":
#     record_ids.remove(189)
```

### Relaciones circulares

`res.partner.parent_id → res.partner` es una relación circular. El cache `updated_records` evita bucles, pero pueden aparecer errores de `parent_id` autorreferencial:

```python
# En write_data.py ya hay un fix hardcodeado:
if model == "res.partner" and to_update_data.get("parent_id") == existing_record.id:
    to_update_data.pop("parent_id", None)
```

Para otros modelos con autorreferencias, agregar lógica similar.

---

## Limitaciones conocidas

| Limitación | Workaround |
|---|---|
| No migra adjuntos (`ir.attachment`) | Agregar `ir.attachment` a `MODELS_CONFIG` con cuidado |
| No maneja secuencias (nextval) | Resetear secuencias manualmente en destino después |
| `state` de facturas/pedidos no se puede escribir por ORM | Usar `FORCE_QUERY_FIELDS: ["state"]` |
| No migra configuración de la empresa (res.company) | Configurar manualmente en destino |
| SSL sin verificación | `ssl._create_unverified_context()` — aceptable para staging |
| `get_data_all` está comentado | Descomentar en `doomigrate.py` si se necesita |
| Sin paralelismo en write | El write es secuencial — puede ser lento para millones de registros |

---

## Estructura de archivos generados

```
doomigrate/
├── data/                          # Fase GET — datos crudos del origen
│   ├── res_partner.json           # [ {id, name, vat, country_id: [11, "Argentina"], ...} ]
│   ├── res_country.json
│   └── ...
├── data_new/                      # Fase TRANSFORM — datos listos para destino
│   ├── res_partner.json           # [ {id, name, vat: "20123456", ...} ]  (transformado)
│   └── ...
├── checkpoints/                   # Checkpoints de lectura (get)
│   └── res_partner_checkpoint.json  # {"processed_ids": [1, 2, 3, ...]}
├── write_checkpoints/             # Checkpoints de escritura
│   └── res_partner_write_checkpoint.json  # {"last_processed_id": 542}
└── logs/
    ├── get_data2025-01-15.log
    ├── errors_get_data_2025-01-15.log
    ├── write_data2025-01-15.log
    └── errors_write_data_2025-01-15.log
```

---

## Ver también

- [[Proyectos/Índice de Proyectos|Índice de Proyectos]] — versiones Odoo de cada cliente
- [[Odoo/Odoo 17 - Referencia|Odoo 17 — Referencia]] — cambios de API entre versiones
- [[Odoo/Odoo 12 - Referencia|Odoo 12 — Referencia]] — diferencias v12 vs v17
- [[Odoo/Odoo 18 - Performance y Anti-Patrones|Performance y Anti-Patrones]] — ORM patterns usados en write_data
