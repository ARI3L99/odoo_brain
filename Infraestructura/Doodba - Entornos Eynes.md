# Doodba — Entornos Eynes

Template de Docker Compose para Odoo de [Tecnativa](https://github.com/Tecnativa/doodba). Base de todos los entornos Eynes.

## Versiones Doodba por proyecto

| Versión | Proyectos |
|---|---|
| v9.5.0 | [[rym19]] |
| v7.0.0 | [[ypf17]] |
| v6.1.5 | [[aceros21]], [[diesel]], [[francoparma]], [[ivess19]], [[l10n-v19-testing]] |
| v5.3.0 | [[macro17]] |
| v5.1.2 | [[kasch]] |
| v4.2.0 | [[eynes15]], [[serivet]] |
| v4.1.0 | [[imoberdof]], [[rafaela12]], [[rafaela-ventas]] |

## Estructura de carpetas estándar

```
proyecto/
├── common.yaml          # Servicios base (odoo, db, smtp)
├── devel.yaml           # Overrides de desarrollo
├── prod.yaml            # Overrides de producción
├── test.yaml            # Overrides de testing
├── setup-devel.yaml     # Setup inicial de dev
├── docker-compose.yml   # Symlink → devel.yaml en local
├── tasks.py             # Invoke tasks
└── odoo/
    ├── Dockerfile
    ├── auto/            # Repos clonados automáticamente
    │   └── addons/      # Addons resueltos del manifest
    └── custom/
        └── src/
            ├── repos.yaml    # Manifest de repositorios
            ├── addons.yaml   # Qué addons activar de cada repo
            ├── private/      # Módulos propios del cliente
            ├── otros/        # Módulos utilitarios compartidos
            ├── l10n_ar_eynes/
            ├── OCA/          # Repos OCA por categoría
            └── ...
```

## `repos.yaml` — formato

```yaml
# Clonar repo en /odoo/auto/addons/OCA/web
./OCA/web:
  defaults:
    depth: 1
  remotes:
    origin: https://github.com/OCA/web.git
  target: origin 17.0
  merges:
    - origin 17.0
```

## `addons.yaml` — formato

```yaml
# Activar todos los addons de un repo
l10n_ar_eynes:
  - "*"

# Solo algunos
OCA/web:
  - web_responsive
  - web_dialog_size

# Comentado = desactivado temporalmente
# OCA/reporting-engine:
#   - report_xlsx
```

## Comandos frecuentes

```bash
# Iniciar entorno de desarrollo
docker compose up -d

# Ver logs
docker compose logs -f odoo

# Entrar al contenedor
docker compose exec odoo bash

# Instalar módulo
docker compose exec odoo odoo -d prod --stop-after-init -i nombre_modulo

# Actualizar módulo
docker compose exec odoo odoo -d prod --stop-after-init -u nombre_modulo

# Rebuild imagen
docker compose build --no-cache odoo

# Setup inicial (clonar repos)
invoke git-aggregate  # o según tasks.py del proyecto
```

## Invoke tasks (tasks.py)

```bash
invoke --list          # Ver tareas disponibles
invoke git-aggregate   # Clonar/actualizar repos del manifest
invoke img-build       # Construir imagen Docker
invoke img-push        # Push al registry
```

## Variables de entorno clave

| Variable | Descripción |
|---|---|
| `IMAGE_NAME` | Imagen de registro (ej: `registry.eynes.com.ar/diesel/diesel`) |
| `IMAGE_TAG` | Tag de imagen (ej: `master-latest`) |
| `ODOO_VERSION` | Versión Odoo (ej: `17.0`) |
| `DB_VERSION` | Versión Postgres (ej: `15`) |
| `PGDATABASE` | Nombre de base de datos |
| `PGUSER` | Usuario PostgreSQL |

## Registry privado

`registry.eynes.com.ar` — Registro Docker privado de Eynes.

```bash
docker login registry.eynes.com.ar
```

## Backup S3

Proyectos con backup configuran `docker-duplicity-postgres-s3`:

```yaml
# en common.yaml
backup:
  image: ghcr.io/tecnativa/docker-duplicity-postgres-s3:latest
  volumes:
    - filestore:/mnt/backup/src/odoo:z
```

URL de backup: `boto3+s3://e2-production/doodba/<proyecto>/`

## Ver también

- [[Índice de Proyectos]]
- [[Odoo 17 - Referencia]]
- [[Odoo 19 - Referencia]]
