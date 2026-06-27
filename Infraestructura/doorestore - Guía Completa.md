# doorestore — Guía Completa

Herramienta CLI de Eynes para restaurar bases de datos y filestores de Odoo desde backups en Google Drive, S3 o archivos locales.

Instalada con `pipx`. Versión actual: **0.10.2** en Python 3.12.

```bash
which doorestore   # → /home/ari3l/.local/bin/doorestore
```

---

## Arquitectura y cómo funciona

### Detección automática de modo

`doorestore` lee el symlink `docker-compose.yml` para saber en qué modo está parado el entorno:

```
docker-compose.yml → devel.yaml   # modo devel
docker-compose.yml → prod.yaml    # modo prod
docker-compose.yml → test.yaml    # modo test
```

Si no encuentra el symlink o no está en un directorio con `docker-compose.yml`, falla con:
```
FileNotFoundError: HINT: Maybe you are in a wrong place?
```

> **Siempre ejecutar desde la raíz del proyecto** (donde está `tasks.py`).

### Renombrado automático `prod` → `devel`

Cuando el modo detectado es `devel`, la base de datos `prod` se restaura con nombre `devel`. Esto evita tener una base llamada "prod" en el entorno de desarrollo.

### auto_clean.sql — limpieza post-restore

Después de restaurar, `doorestore` ejecuta automáticamente un script SQL que:

- **Elimina** configuraciones de producción: `fetchmail_server`, `ir_mail_server`, crons (excepto los 8 base), tokens WSAA/WSFE, configs de integraciones
- **Trunca** tablas ruidosas: `mail_message`, `auditlog_log`, `queue_job`
- **Resetea** credenciales de usuarios: todos pasan a tener contraseña `11d60W8`, login `<id>@eynes.com.ar`
- **Anonimiza** datos sensibles: partners, empleados, contratos (nombres → IDs, emails → id@eynes.com.ar, teléfonos/direcciones → NULL)
- **Limpia** URLs de servicios externos: todas pasan a `test_clean`

Si el proyecto tiene un `auto_clean.sql` local en la raíz, lo usa en lugar del template global. Ver [[rafaela12]] que tiene el suyo.

**Para omitir este proceso**: usar `--no-deactivate` / `-n`.

---

## Comandos disponibles

### Árbol de comandos

```
doorestore
├── duplicity          ← restaurar desde S3 (boto3/duplicity)
└── legacy
    ├── restoredb      ← restaurar base de datos
    └── restorefs      ← restaurar filestore
```

---

## `doorestore legacy restoredb` — Restaurar base de datos

El comando más usado. Restaura un dump `.sql.gz`.

### Sintaxis

```bash
doorestore legacy restoredb [OPTIONS]
```

### Opciones

| Opción | Corta | Descripción |
|---|---|---|
| `--env-url` | `-e` | URL del entorno en Google Drive (ej: `EynesDesarrollo:`) |
| `--path` | `-p` | Ruta local al archivo `.sql.gz` |
| `--db-name` | `-d` | Nombre de la base destino. Default: `prod` → renombra a `devel` |
| `--no-deactivate` | `-n` | No ejecutar `auto_clean.sql` ni resetear contraseñas |

### Casos de uso

```bash
# 1. Restaurar desde Google Drive (el más frecuente)
#    Abre menú interactivo para seleccionar entorno y backup
doorestore legacy restoredb -e EynesDesarrollo:

# 2. Restaurar desde archivo local
doorestore legacy restoredb -p ../db.sql.gz

# 3. Restaurar desde archivo local sin hacer auto-clean
doorestore legacy restoredb -p ../db.sql.gz -n

# 4. Restaurar con nombre de base específico
doorestore legacy restoredb -p ../db.sql.gz -d mi_db

# 5. Restaurar todas las bases del entorno
doorestore legacy restoredb -e EynesDesarrollo: -d all
```

### Flujo interno (restoredb desde archivo local)

```
1. detect_mode()         → lee symlink docker-compose.yml
2. check_traefik()       → pausa Traefik si está corriendo (prod)
3. docker compose stop   → detiene todo
4. docker compose up -d db → solo levanta la base de datos
5. sleep 5               → espera a que postgres esté listo
6. dropdb + createdb     → borra y recrea la base
7. gunzip -c dump.sql.gz | psql odoo <dbname>
8. auto_clean_sql()      → ejecuta limpieza post-restore
9. print contraseñas finales
```

### Flujo desde Google Drive

```
1. detect_mode() + check_traefik()
2. google_drive_data()   → lista backups disponibles (menú interactivo con curses)
3. download()            → descarga el .sql.gz a /tmp/doorestore_<date>/
4. restore_db_local()    → igual al flujo de archivo local
5. Limpia /tmp/doorestore_* de días anteriores
```

---

## `doorestore legacy restorefs` — Restaurar filestore

Restaura el filestore (adjuntos, imágenes) desde un archivo `.fs.gz`.

```bash
doorestore legacy restorefs [OPTIONS]
```

| Opción | Corta | Descripción |
|---|---|---|
| `--env-url` | `-e` | URL del entorno en Google Drive |
| `--path` | `-p` | Ruta local al archivo `.fs.gz` |
| `--db-name` | `-d` | Nombre del filestore destino |

```bash
# Restaurar filestore desde Google Drive
doorestore legacy restorefs -e EynesDesarrollo:

# Desde archivo local
doorestore legacy restorefs -p ../filestore.fs.gz
```

> Usualmente no es necesario restaurar el filestore en desarrollo. Con la base de datos sola alcanza para la mayoría de las tareas.

---

## `doorestore duplicity` — Restaurar desde S3

Usado cuando el backup está en S3/AWS (duplicity). Para entornos con `docker-duplicity-postgres-s3` configurado.

```bash
doorestore duplicity [OPTIONS]
```

| Opción | Corta | Descripción |
|---|---|---|
| `--passphrase` | `-b` | Contraseña del backup cifrado |
| `--db-password` | `-g` | Contraseña de la base de datos |
| `--env-url` | `-e` | URL S3 del entorno |
| `--no-deactivate` | `-n` | No ejecutar auto_clean.sql |
| `--db-name` | `-d` | Nombre de la base. `all` = todas |
| `--filter` | `-f` | Regex para filtrar bases de datos |
| `--omit-download` | `-o` | Omitir descarga (usar archivos ya bajados) |

```bash
# Restaurar desde S3 con contraseña de backup
doorestore duplicity -e s3://bucket/proyecto/ -b mi_passphrase

# Solo restaurar (ya descargado previamente)
doorestore duplicity -e s3://bucket/proyecto/ -o
```

---

## Prerequisitos

### rclone para Google Drive

Para usar `restoredb -e` con Google Drive, rclone debe estar configurado con el remote del entorno. El remote `EynesDesarrollo:` es el de producción de Eynes.

```bash
rclone listremotes    # ver remotes configurados
rclone ls EynesDesarrollo:   # listar archivos
```

Ver [[rclone-eynes]] para la configuración.

### Variables de entorno para Postgres externo

Si la base no está en Docker (modo local/prod):

```bash
export PGHOST=127.0.0.1
export PGUSER=odoo
export PGPASSWORD=<password>
export PGPORT=5432
```

Si no están seteadas, `doorestore` las pide interactivamente.

---

## auto_clean.sql personalizado

Para sobrescribir el comportamiento de limpieza del entorno, colocar un `auto_clean.sql` en la raíz del proyecto. `doorestore` lo detecta automáticamente y lo usa en lugar del template global.

```bash
# Ver si el proyecto tiene auto_clean personalizado
ls auto_clean.sql
```

Proyectos Eynes con auto_clean.sql propio:
- [[rafaela12]] — `/home/ari3l/eynes/rafaela12/auto_clean.sql`

---

## Errores comunes

| Error | Causa | Solución |
|---|---|---|
| `HINT: Maybe you are in a wrong place?` | No hay `docker-compose.yml` en el directorio actual | `cd` a la raíz del proyecto |
| `File X doesn't exist.` | La ruta del `.sql.gz` no existe | Verificar la ruta con `ls` |
| `File X is not a .sql.gz file.` | El archivo no tiene extensión correcta | El dump debe ser `.sql.gz` |
| Error de Google Drive | rclone no configurado | Configurar remote con `rclone config` |
| Postgres connection refused | Postgres no levantó a tiempo | Esperar y reintentar |

---

## Log de doorestore

Guarda un log detallado en:

```
/tmp/doorestore.log
```

```bash
tail -f /tmp/doorestore.log    # seguir el log en tiempo real
cat /tmp/doorestore.log        # ver todo el log
```

---

## Instalación / actualización

```bash
# Instalar
pipx install doorestore

# Actualizar
pipx upgrade doorestore

# Ver versión
doorestore --version
```

---

## Ver también

- [[Comandos Frecuentes]] — flujo diario de uso
- [[Doodba - Entornos Eynes]] — estructura de proyectos
- [[Índice de Proyectos]] — qué entornos tienen backup S3
