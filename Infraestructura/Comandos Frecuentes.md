# Comandos Frecuentes — Eynes

Basado en el historial real de uso. Ordenados por frecuencia y agrupados por tarea.

---

## Invoke (inv) — Ciclo de vida del entorno

Todos corren desde la raíz del proyecto (donde está `tasks.py`).

| Comando | Uso | Veces visto |
|---|---|---|
| `inv start` | Levanta el entorno de desarrollo | ★★★ (146) |
| `inv stop` | Detiene todos los contenedores | ★★★ (130) |
| `inv restart` | Para y vuelve a levantar | ★★ (56) |
| `inv logs` | Ver logs del contenedor Odoo | ★ (17) |
| `inv git-aggregate` | Clonar/actualizar todos los repos del manifest | ★ (21) |
| `inv img-build` | Construir imagen Docker local | ★ (15) |
| `inv img-pull` | Traer imagen desde el registry | ★ (13) |
| `inv develop` | Setup inicial completo (git-aggregate + build) | ★ (11) |
| `inv resetdb` | Recrear la base de datos de cero | ★ (7) |
| `inv stop --purge` | Detener y borrar volúmenes | raro |

> `inv start` es equivalente a `docker compose up -d` pero con algunas validaciones extra de Doodba.

---

## Docker Compose — Operaciones directas

```bash
# Levantar todo en background
docker compose up -d

# Solo la base de datos (para restaurar antes de subir odoo)
docker compose up -d db

# pgweb — browser de base de datos en http://localhost:XXXXX
docker compose up -d pgweb

# Ver logs en tiempo real
docker compose logs -f odoo

# Detener
docker compose stop

# Estado de contenedores
docker compose ps
```

### Instalar o actualizar un módulo

```bash
# Forma estándar (más usada en historial)
docker compose run odoo --workers=0 --stop-after-init -d devel -u nombre_modulo

# Instalar módulo nuevo (primera vez)
docker compose run odoo --workers=0 --stop-after-init -d devel -i nombre_modulo

# Actualizar todos los módulos
docker compose run odoo --workers=0 --stop-after-init -d devel -u all

# Actualizar en una DB diferente a devel (ej: prod_lw)
docker compose run odoo --workers=0 --stop-after-init -d prod_lw -u nombre_modulo
```

> `--workers=0` fuerza un solo proceso. `--stop-after-init` detiene Odoo al terminar. Siempre usar ambos para actualizaciones.

---

## doorestore — Restaurar base de datos

Ver [[doorestore - Guía Completa]] para documentación exhaustiva.

```bash
# Restaurar desde Google Drive (entorno en la nube)
doorestore legacy restoredb -e EynesDesarrollo:

# Restaurar desde archivo local .sql.gz
doorestore legacy restoredb -p ../db.sql.gz

# Sin desactivar crons/mails (--no-deactivate)
doorestore legacy restoredb -p ../db.sql.gz -n
```

---

## Git — Flujo de trabajo estándar

El flujo es consistente en todo el historial: **branch por tarea** con prefijo T + número de ticket.

```bash
# Ver estado
git status
git diff

# Crear rama de tarea
git checkout -b T15039

# Confirmar cambios
git add .
git commit -m "[T15039] 02:00 descripción de lo que se hizo"

# Pushear
git push origin T15039

# Traer cambios de la rama principal
git pull origin 17.0
git pull origin 17.0-stage

# Ver ramas
git branch -v

# Guardar cambios temporalmente
git stash
git stash pop

# Ver historial detallado
git log -p
git log
```

### Formato de commit de Eynes

```
[T<numero_tarea>] HH:MM descripción en español
```

Ejemplos del historial:
```
[T13874] 04:00 Agrego mejoras al retiro de efectivo del POS
[T15039] 02:00 cambios para que el cargador pueda cargar las horas
[T15184] 01:00 cambios en estilos para mejorar vistas de matrices
```

---

## mgitstatus — Estado de todos los repos

```bash
mgitstatus
```

Muestra un resumen del estado git de todos los subdirectorios. Muy útil para ver si quedaron cambios sin commitear en los repos de `odoo/auto/addons/`.

---

## Docker — Mantenimiento y limpieza

```bash
# Ver espacio usado por Docker
docker system df
docker system df -v    # detallado

# Limpiar imágenes sin uso
docker image prune -a

# Limpiar volúmenes huérfanos
docker volume ls -f dangling=true
docker volume prune

# Limpiar todo (imágenes, contenedores, redes, cache)
docker system prune -a --volumes

# Limpiar cache de build
docker builder prune

# Ver contenedores corriendo
docker ps
```

> Antes de `prune -a --volumes`: verificar que no haya datos importantes en volúmenes locales.

---

## Setup inicial de un entorno nuevo

Secuencia completa desde cero:

```bash
# 1. Clonar el repo del proyecto
git clone https://gitlab.eynes.com.ar/<cliente>/<proyecto>.git
cd <proyecto>

# 2. Setup de desarrollo (clona todos los repos del manifest)
export DOODBA_GITAGGREGATE_UID="$(id -u $USER)" \
       DOODBA_GITAGGREGATE_GID="$(id -g $USER)" \
       DOODBA_UMASK="$(umask)"
docker compose -f setup-devel.yaml run --rm odoo

# O simplemente:
inv develop

# 3. Levantar
inv start

# 4. Restaurar base de datos de producción
doorestore legacy restoredb -e EynesDesarrollo:
# o desde archivo:
doorestore legacy restoredb -p /ruta/al/dump.sql.gz

# 5. Ya está
```

---

## Ports por defecto en entornos Doodba

| Puerto | Servicio |
|---|---|
| `8069` / `XXXX69` | Odoo principal |
| `8072` / `XXXX72` | Longpolling |
| `8081` / `XXXX81` | pgweb (DB browser) |
| `8025` / `XXXX25` | MailHog (SMTP fake) |
| `8984` / `XXXX84` | WDB (Python debugger) |

> En desarrollo cada proyecto usa un prefijo diferente para evitar colisiones (ej: `17069` para ypf17).

---

## ncdu — Análisis de espacio en disco

```bash
ncdu                # analizar directorio actual
ncdu repos/         # analizar carpeta específica
ncdu Descargas/
```

Útil cuando Docker consume mucho espacio o hay dumps pesados.

---

## Ver también

- [[doorestore - Guía Completa]]
- [[Doodba - Entornos Eynes]]
- [[Índice de Proyectos]]
