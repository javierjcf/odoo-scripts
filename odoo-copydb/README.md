# odoo-copydb

Copia una base de datos Odoo (Doodba + docker compose) desde un servidor remoto
a tu entorno local por SSH, con o sin filestore. Bash puro: solo `ssh`, `scp`,
`tar`, `rsync` (filestore), `docker compose` y, si usas password, `sshpass`.
No usa herramientas de terceros para el dump (`pg_dump` / `pg_restore` / `psql`).

```
odoo-copydb/
├── odoo-copydb.sh          # el script (genérico, sin datos de proyecto)
├── install.sh              # enlaza el script en ~/.local/bin
├── conf/
│   └── _example.conf       # plantilla comentada (subible a git)
└── README.md
```

## Instalación

```bash
git clone git@github.com:javierjcf/odoo-scripts.git
cd odoo-scripts/odoo-copydb
./install.sh        # enlaza el comando odoo-copydb en ~/.local/bin (o en $BIN_DIR)
```

Es un enlace simbólico al script del repo: un `git pull` actualiza el comando. Comprueba que
`~/.local/bin` esté en tu `PATH`. Después `odoo-copydb --help` funciona desde cualquier carpeta.

Dependencias: `ssh`, `scp`, `tar`, `rsync` (filestore), `docker compose` y, si usas password,
`sshpass`.

## Configuración

Todo lo específico de cada proyecto (servidor, rutas, passwords) va en un fichero
`<proyecto>.conf`, **fuera del repo**, en `~/.config/odoo-copydb/conf/`:

```
~/.config/odoo-copydb/
└── conf/
    ├── did_v18.conf
    └── delete_v18.conf             # uno por proyecto, chmod 600
```

- La carpeta se **crea sola** (permisos `700`) la primera vez que ejecutas el comando, con un
  aviso que indica dónde está y que ahí van los `.conf`. Si falta el `.conf` de un proyecto,
  el error te dice la ruta exacta y el comando para crearlo.
- Los proyectos nuevos se crean con `odoo-copydb --new <proyecto>`, que parte siempre de la
  plantilla del repo (`conf/_example.conf`), así que nunca usas una copia desfasada. Las
  versiones anteriores dejaban una copia `_example.conf` en esta carpeta: ya no se usa y
  puedes borrarla.
- Los `.conf` llevan passwords, así que no se suben a git. En un portátil nuevo hay que
  recrearlos (o copiarlos desde una copia segura).
- `ODOO_COPYDB_CONF_DIR=/otra/carpeta` cambia la ubicación. También puedes pasar la ruta de un
  `.conf` en lugar del nombre del proyecto.

### Añadir un proyecto (1 minuto)

```bash
odoo-copydb --new miproyecto                  # crea conf/miproyecto.conf con chmod 600
$EDITOR ~/.config/odoo-copydb/conf/miproyecto.conf   # rellena lo vacío y revisa el resto
odoo-copydb miproyecto --dry-run              # ver la configuración resuelta
```

`--new` copia la plantilla y sustituye `miproyecto` por el nombre que le das: rellena
`PROJECT_NAME`, propone rutas (`/opt/odoo/<proyecto>`, `$HOME/bbdd/<proyecto>`,
`<proyecto>_filestore`…) y apunta en la cabecera a este README. Si ya existe un `.conf` con ese
nombre, no lo toca. Para partir de un proyecto parecido, cópialo con `cp` y haz `chmod 600` (el
script se niega a leer un `.conf` con otros permisos).

La plantilla (`conf/_example.conf`) va **por función**, en el orden en que trabaja el script:
conexión → docker → base de datos → backups → filestore → después de restaurar. Dentro de
cada sección:

- `VAR="..."` (descomentada) es un **dato del proyecto**. Si está vacía (`""`), hay que
  rellenarla; el script se para y dice cuál falta. Las variables clave que tienen valor por
  defecto (`SSH_PORT`, `REMOTE_DB`, `LOCAL_DB`, `DUMP_FORMAT`, `KEEP_*`, `RUN_UPDATE`,
  `NEUTRALIZE`…) también van descomentadas y con su valor escrito, para verlas y cambiarlas
  sin más.
- `#VAR="..."` (comentada) muestra el **valor por defecto** de algo que rara vez se cambia.
  Descoméntala solo para cambiarlo.

Las opciones exclusivas de `DUMP_FORMAT="dir"` (`DUMP_JOBS`, `RESTORE_JOBS`, `COMPRESS_LEVEL`,
`PG_RESTORE_OPTS`) van en su propio bloque, debajo de `DUMP_FORMAT`.

## Opciones

| Opción | Qué hace |
|---|---|
| `-f`, `--filestore` | Trae también el filestore con rsync (`--delete`). Por defecto **no** se trae. |
| `--only-filestore` | Trae **solo el filestore**, sin tocar la BBDD, los contenedores ni los backups. Ver «Traer solo el filestore». |
| `--from-local` | **No toca el servidor**: restaura el último backup local del proyecto. |
| `--backup NOMBRE` | Restaura ese backup local (nombre con o sin `.tar.gz`, o ruta). Implica `--from-local`. |
| `--list-backups` | Lista los backups del proyecto, locales y remotos. |
| `--no-update` | Salta `click-odoo-update --update-all`. |
| `--no-neutralize` | Salta `odoo neutralize`. |
| `--no-space-check` | Salta la comprobación de espacio libre. |
| `-n`, `--dry-run` | Muestra la configuración resuelta y sale sin ejecutar nada. |
| `-l`, `--list` | Lista los proyectos disponibles. |
| `--new PROYECTO` | Crea `PROYECTO.conf` desde la plantilla (chmod 600) y sale. Ver «Añadir un proyecto». |
| `-h`, `--help` | Ayuda. |

La ubicación de los `.conf` y la variable `ODOO_COPYDB_CONF_DIR` están en «Configuración».

## Qué hace, paso a paso

1. **Comprobaciones**: permisos 600 del `.conf`, herramientas necesarias y conexión SSH.
2. **Espacio libre**: calcula el tamaño de la BBDD (`pg_database_size`) y exige al menos
   ese espacio libre en el servidor (`REMOTE_BACKUP_DIR`) y en local. Si no puede
   calcularlo, avisa y sigue.
3. **Dump remoto** dentro del contenedor: `pg_dump -Fd -j N` (`dir`) o SQL plano (`sql`),
   empaquetado en `AAAA-MM-DD_HH-MM_<proyecto>.tar.gz`.
4. **Descarga** por `scp`.
5. **Extracción**: detecta el formato del backup por su contenido (carpeta con `toc.dat`
   o `.sql`), así que puedes restaurar backups antiguos aunque hayas cambiado `DUMP_FORMAT`.
6. **Restore**: para el compose local, `dropdb` + `createdb` y `pg_restore -j N` / `psql`.
   La carpeta extraída se borra al terminar (también si algo falla); solo se conserva el `.tar.gz`.
   En el servidor pasa lo mismo: el dump sin comprimir se borra aunque falle el `pg_dump`.
7. **Filestore** (solo con `--filestore`): `rsync -azh --delete`.
8. **Post-restore**: update-all → módulos (`POST_MODULES`) → scripts python (`POST_SCRIPTS`)
   → `odoo neutralize`. Todo configurable por proyecto.
9. **Levanta** el entorno (`docker compose up -d`: crea los contenedores que falten, p. ej. tras
   un `invoke stop`) y **limpia** backups antiguos (remoto: `KEEP_REMOTE`, local: `KEEP_LOCAL`).

La salida de cada comando (incluido el update-all) se ve por pantalla; no hay ficheros de log.

## Funciones extra

### Retomar un backup que ya está en local
Si el script falla **después** de descargar (restore, update-all, un script de dev…),
no hace falta volver a pedir el dump a producción:

```bash
./odoo-copydb.sh miproyecto --from-local                 # el último backup local
./odoo-copydb.sh miproyecto --backup 2026-10-06_11-56_miproyecto   # uno concreto
./odoo-copydb.sh miproyecto --list-backups               # ver cuáles hay
./odoo-copydb.sh miproyecto --from-local --filestore     # y de paso el filestore
```
En este modo no se conecta al servidor (salvo que pidas `--filestore`) y no rota backups.
También sirve para **volver a un estado anterior** de la BBDD cuando quieras.

### Traer solo el filestore
Si ya tienes la BBDD y solo te falta (o quieres refrescar) el filestore, en cualquier momento:

```bash
./odoo-copydb.sh delete_v18 --only-filestore
./odoo-copydb.sh delete_v18 --only-filestore --dry-run    # ver origen y destino antes
```
Solo hace la etapa de filestore: no genera dump, no para ni arranca contenedores, no toca
la BBDD ni rota backups. Usa `REMOTE_FILESTORE` / `LOCAL_FILESTORE` del `.conf` (obligatorias
en este modo) y los mismos permisos sudo que con `--filestore`. El rsync usa `--delete`, así
que `LOCAL_FILESTORE` queda idéntico al del servidor. No se combina con `--from-local`,
`--backup` ni `--list-backups`.

### Limpiar la copia remota
`KEEP_REMOTE` controla cuántos backups del proyecto quedan en el servidor al terminar:
`1` (por defecto) deja el último; `0` borra todos, incluido el que acabas de generar
(comportamiento de los scripts antiguos). Igual con `KEEP_LOCAL` (mínimo 1) en tu máquina.
Solo se tocan ficheros `*_<proyecto>.tar.gz`, así que varios proyectos pueden compartir
la misma carpeta remota sin pisarse.

### Cuidar el servidor de producción
Con `DUMP_FORMAT="dir"`, `DUMP_JOBS` (por defecto **1**) son los procesos paralelos del `pg_dump` en producción.
Súbelo (`DUMP_JOBS=8`) solo en proyectos cuyo servidor lo aguante. El restore local usa
`RESTORE_JOBS` (por defecto 4), que no afecta a producción.

### Dos formatos de dump
- `DUMP_FORMAT="sql"` (por defecto): SQL plano + `psql`, como los scripts antiguos de did/penacruz.
  Un único proceso; `DUMP_JOBS`, `RESTORE_JOBS` y `COMPRESS_LEVEL` se ignoran.
- `DUMP_FORMAT="dir"`: `pg_dump -Fd -j` + `pg_restore -j`. Más rápido en BBDD grandes; es el
  único formato que usa `DUMP_JOBS`, `RESTORE_JOBS` y `COMPRESS_LEVEL`.

## Variables del `.conf`

Un `.conf` es un fichero bash con variables (`NOMBRE="valor"`; las listas, `POST_SCRIPTS=("a" "b")`).
`conf/_example.conf` las trae todas, en las mismas secciones y orden que estas tablas (ver
«Añadir un proyecto» para saber cuándo van comentadas y cuándo no).

Leyenda de la columna **Obligatoria**:

| Valor | Significado |
|---|---|
| **Sí** | Sin ella el script se detiene con un error que nombra la variable que falta. |
| **Con `--filestore`** | Solo se exige cuando traes el filestore; si no usas `--filestore` puede faltar. |
| **Una de** | Elige una forma de autenticar entre las marcadas (ver «Autenticación»). Si no pones ninguna, se usa el agente o las claves por defecto de `ssh`. |
| No | Opcional: si no la defines se usa el valor de la columna «Por defecto». |

### Proyecto y conexión al servidor

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `PROJECT_NAME` | **Sí** | — | Nombre del proyecto. Es el sufijo de los backups (`AAAA-MM-DD_HH-MM_<PROJECT_NAME>.tar.gz`) y lo que se usa para rotarlos. Solo letras, números, `_ . -`. | `"did_v18"` |
| `SSH_HOST` | **Sí** | — | IP o nombre del servidor de producción. | `"51.91.104.112"` |
| `SSH_USER` | **Sí** | — | Usuario SSH. | `"ubuntu"` |
| `SSH_PORT` | No | `22` | Puerto SSH. | `1022` |
| `SSH_PASS` | **Una de** | — | Password SSH (usa `sshpass`). | `"secreto"` |
| `SSH_KEY` | **Una de** | — | Clave privada. Tiene prioridad sobre el password. | `"~/.ssh/id_ed25519"` |
| `SSH_PASS_CMD` | **Una de** | — | Comando que imprime el password (para no guardarlo en el fichero). | `"pass show odoo/did"` |

### Docker (Doodba)

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `REMOTE_DOCKER_PATH` | **Sí** | — | Carpeta del proyecto en el servidor, donde está `prod.yaml`. | `"/opt/odoo/did_v18"` |
| `LOCAL_DOCKER_PATH` | **Sí** | — | Carpeta del proyecto en tu máquina, donde está `devel.yaml`. Debe existir. | `"/opt/odoo/did_v18"` |
| `REMOTE_COMPOSE_FILE` | No | `prod.yaml` | Fichero compose del servidor. Vacío (`""`) = no pasa `-f` y compose usa su fichero por defecto. | `"prod.yaml"` |
| `LOCAL_COMPOSE_FILE` | No | `devel.yaml` | Fichero compose local. | `"devel.yaml"` |
| `REMOTE_COMPOSE_BIN` | No | `docker compose` | Comando compose del servidor. | `"docker-compose"` |
| `LOCAL_COMPOSE_BIN` | No | `docker compose` | Comando compose local. | `"docker-compose"` |
| `REMOTE_SERVICE` | No | `odoo` | Servicio de compose que ejecuta `pg_dump`. | `"odoo"` |
| `LOCAL_SERVICE` | No | `odoo` | Servicio de compose que ejecuta restore, update y neutralize. | `"odoo"` |

### Base de datos

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `REMOTE_DB` | No | `prod` | BBDD de origen en el servidor. | `"prod"` |
| `LOCAL_DB` | No | `devel` | BBDD de destino. **Se borra y se recrea.** | `"devel"` |
| `DUMP_FORMAT` | No | `sql` | `sql`: SQL plano + `psql` (un proceso). `dir`: `pg_dump -Fd` + `pg_restore` (paralelo, más rápido en BBDD grandes). | `"dir"` |
| `PG_DUMP_OPTS` | No | vacío | Opciones extra para `pg_dump` (los dos formatos). | `"--no-owner"` |

Solo con `DUMP_FORMAT="dir"`:

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `DUMP_JOBS` | No | `1` | Procesos paralelos del `pg_dump` **en producción**. Súbelo solo si el servidor lo aguanta. Solo formato `dir`; con `sql` se ignora. | `8` |
| `RESTORE_JOBS` | No | `4` | Procesos paralelos del `pg_restore` en tu máquina. Solo con backups en formato `dir`; los `sql` se cargan con `psql` en un proceso y lo ignoran. | `8` |
| `COMPRESS_LEVEL` | No | `5` | Compresión de `pg_dump -Fd` (0-9). Solo formato `dir`; con `sql` se ignora. | `5` |
| `PG_RESTORE_OPTS` | No | vacío | Opciones extra para `pg_restore`. Los backups `sql` se cargan con `psql` y lo ignoran. | `"--no-owner"` |

### Backups

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `REMOTE_BACKUP_DIR` | **Sí** | — | Carpeta del servidor donde se genera el dump. Ruta **absoluta**; se crea con `mkdir -p`. | `"/home/ubuntu/backup-script"` |
| `KEEP_REMOTE` | No | `1` | Backups a conservar en el servidor. `0` los borra todos al terminar, incluido el recién creado. | `0` |
| `LOCAL_BACKUP_DIR` | **Sí** | — | Carpeta local donde se guardan los `.tar.gz`; se crea con `mkdir -p`. Admite `~` y `$HOME`. | `"$HOME/bbdd/did_v18"` |
| `KEEP_LOCAL` | No | `2` | Backups a conservar en tu máquina (mínimo 1). | `3` |
| `CHECK_SPACE` | No | `true` | Comprueba antes del dump que hay espacio libre (servidor y local). `--no-space-check` lo salta una vez. | `false` |

### Filestore (solo con `--filestore` / `--only-filestore`)

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `REMOTE_FILESTORE` | **Con `--filestore`** | — | Carpeta del filestore en el servidor. Con barra final: copia el **contenido**. | `"/var/lib/docker/volumes/did_v18_filestore/_data/filestore/prod/"` |
| `LOCAL_FILESTORE` | **Con `--filestore`** | — | Carpeta destino local. Se crea si no existe. Se sincroniza con `--delete`. | `"/var/lib/docker/volumes/did_v18_filestore/_data/filestore/devel"` |
| `REMOTE_RSYNC_SUDO` | No | `true` | Usa `sudo rsync` en el servidor (hace falta si está en `/var/lib/docker`). Requiere sudo **sin password** para el usuario SSH. | `false` |
| `LOCAL_RSYNC_SUDO` | No | `true` | Ejecuta el rsync local con `sudo` (te pide tu password, salvo que definas `LOCAL_SUDO_PASS`). | `true` |
| `LOCAL_SUDO_PASS` | No | vacío | Tu password de sudo **local**, que se pasa a `sudo -S` para que no pregunte. Vacío = sudo lo pide por terminal. Queda en texto plano. | `"secreto"` |

### Después de restaurar

Orden de ejecución: update-all → módulos → scripts → neutralize.

| Variable | Obligatoria | Por defecto | Qué hace | Ejemplo |
|---|---|---|---|---|
| `RUN_UPDATE` | No | `true` | Ejecuta `click-odoo-update --update-all`. `--no-update` lo salta una vez. | `false` |
| `POST_MODULES` | No | `()` | Módulos a instalar con `-i`. | `("web_environment_ribbon")` |
| `POST_SCRIPTS` | No | `()` | Scripts python que se ejecutan con `odoo shell`; ruta relativa a `LOCAL_DOCKER_PATH`. Si no existe, avisa y sigue. | `("scripts/dev_set_user_passwords.py")` |
| `NEUTRALIZE` | No | `true` | Ejecuta `odoo neutralize`, que solo existe desde Odoo 16 (desactiva crons, correo saliente…). `--no-neutralize` lo salta una vez. | `false` |

### Filestore y permisos (sudo)
En casi todos los proyectos el filestore está en un volumen de docker
(`/var/lib/docker/volumes/<carpeta>_filestore/_data/filestore/<bbdd>/`), que solo puede
leer/escribir root. Por eso los dos lados usan sudo por defecto:

- `REMOTE_RSYNC_SUDO=true` → `rsync --rsync-path="sudo rsync"`. El usuario SSH necesita
  **sudo sin password** en el servidor.
- `LOCAL_RSYNC_SUDO=true` → el rsync local corre con `sudo` (te pide tu password) y la
  carpeta destino se crea con `sudo mkdir -p`.

Para que no te pida el password local (por ejemplo, si lanzas el script y te vas), ponlo en
`LOCAL_SUDO_PASS`: se entrega a `sudo -S` por stdin. Queda en texto plano dentro del `.conf`
(que ya exige `chmod 600`). La alternativa sin password guardado es una regla `NOPASSWD` en
sudoers para `rsync` y `mkdir`.

Si el filestore remoto está en una carpeta normal del host que puede leer `SSH_USER` (p. ej.
`/opt/odoo/filestore/prod/`), pon `REMOTE_RSYNC_SUDO=false`. Escribe la barra final en
`REMOTE_FILESTORE`: copia el contenido de la carpeta.

## Autenticación

Orden de prioridad: `SSH_KEY` → `SSH_PASS` / `SSH_PASS_CMD` → agente/claves por defecto de `ssh`.
El password se entrega a `sshpass` por variable de entorno (no aparece en `ps`).
`StrictHostKeyChecking=accept-new`: acepta hosts nuevos pero avisa si cambia la clave
de uno conocido.

## Seguridad y advertencias

- Los `.conf` contienen passwords: viven en `~/.config/odoo-copydb/conf/` (fuera del repo,
  la carpeta se crea con permisos 700) y el script exige `chmod 600`. No los subas ni los
  incluyas en zips que compartas. `conf/*.conf` sigue en `.gitignore` por si acaso.
- Un `.conf` es código bash (se carga con `source`): lee los que te pasen otras personas.
- Es **destructivo en local** por diseño: borra y recrea `LOCAL_DB`, y con `--filestore`
  el rsync usa `--delete` sobre `LOCAL_FILESTORE`. Úsalo solo en entornos de desarrollo.
- Si el restore falla a medias, `LOCAL_DB` queda sin restaurar: relanza con `--from-local`.

## Mantenimiento: cómo está organizado el script

Una función por etapa (`space_check`, `remote_dump`, `fetch_archive`, `extract_archive`,
`local_restore`, `sync_filestore`, `post_restore`, `rotate_backups`) y un `main` corto que
las llama en orden. Para añadir un paso, escribe su función y llámala desde `main`.
Para probar cambios: `bash -n odoo-copydb.sh`, `shellcheck odoo-copydb.sh` y
`--dry-run` con un `.conf` de prueba.
