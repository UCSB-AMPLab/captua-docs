---
title: "Actualizar un equipo"
url: /guia/instalacion/actualizar-un-equipo/
translationKey: docs-deployment-updating-a-unit
docs_section: deployment
source: docs/developers/updating_a_unit.qmd
---

***

Esta guía está dirigida a quien administra un equipo. Explica cómo actualizar a la versión actual un equipo que tiene una versión anterior a 0.1.0-beta, con los pasos que solo debes hacer una vez, en el orden necesario. Escribimos estos pasos para la actualización a 0.1.0-beta; por eso la guía la llama "la instalación de 0.1.0-beta". Sirven para cualquier equipo con una versión anterior a 0.1.0-beta, sea cual sea la versión que tenga `main`. Al final encontrarás una versión breve para un equipo nuevo.

Los comandos suponen una instalación con la configuración que incluye `scripts/captua.service`: el repositorio está en `/home/pi/captua` (`/home/pi/dtk` en versiones anteriores a 0.3.3) y el servicio usa la cuenta `pi`. Ejecútalos por SSH como `pi`.

En esta guía, las variables de configuración se llaman `CAPTUA_<X>`. Captua también lee los nombres anteriores, `DTK_<X>`. Desde 0.3.3, las variables de los archivos del equipo (`.env` y `/var/lib/captua/offsite.env`) llevan los nombres `CAPTUA_`. Si una variable está definida con los dos nombres, Captua usa la de `CAPTUA_`.

---

## 1. Antes de actualizar {#before-the-update}

### 1.1 Anotar la revisión actual {#note-the-current-revision}

```bash
git -C /home/pi/captua rev-parse HEAD
git -C /home/pi/captua submodule status
sudo cat /var/lib/captua/backups/last-deployed-SHA
```

`update.sh` registra como destino para la reversión el commit indicado en `last-deployed-SHA` y vuelve a él si la actualización falla. Con `--no-pull`, que usa la instalación de 0.1.0-beta (2.1), el script no inicia ni modifica nada si ese archivo no existe, está vacío o indica un commit que no está en el repositorio local. El repositorio ya contiene el código nuevo y no puede sustituir ese registro. En ese caso, antes del paso 2.1, escribe el commit que imprimió el primer comando:

```bash
echo <commit> | sudo tee /var/lib/dtk/backups/last-deployed-SHA
```

El directorio `/var/lib/captua/backups/` es exclusivo de `root`, con permisos 0700. Necesitas `sudo` para leer su contenido.

### 1.2 Comprobar el espacio libre {#check-free-space}

```bash
df -h / /var/lib/captua
```

`update.sh` vuelve a compilar la imagen del frontend, reinstala el entorno del backend y guarda una copia comprimida de la base de datos en `/var/lib/captua/backups/`. Conserva las cinco copias más recientes y elimina las anteriores.

### 1.3 La copia de seguridad de la base de datos {#the-database-backup}

No necesitas crear una copia manualmente. `update.sh` genera dos copias con `pg_dump` en `/var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz`. La primera es una prueba mientras el equipo todavía presta servicio: comprueba `pg_dump` y el espacio libre antes de interrumpir el funcionamiento.

El script genera la segunda después de detener el backend, de modo que incluya todos los datos guardados antes de la detención. Cuando verifica la segunda copia, elimina la de prueba. El script rechaza cualquier copia de menos de 100 bytes.

Las copias contienen los hashes de contraseña de todas las cuentas, así que el script las escribe con permisos 0600 en un directorio exclusivo de `root`. Para ver las copias que ya tiene el equipo:

```bash
sudo ls -lt /var/lib/captua/backups/
```

### 1.4 Detener cualquier temporizador provisional de carga {#stop-any-interim-upload-timer}

Algunos equipos tienen un temporizador de carga que alguien instaló manualmente antes de que el backend pudiera subir archivos. Estos temporizadores dependen de cada equipo y no forman parte del software.

Un temporizador de este tipo ejecuta un script hecho para ese equipo, que sube las imágenes al bucket y, a veces, también una copia diaria del catálogo que el propio script genera con `pg_dumpall`. Busca el temporizador y detenlo para que, después de actualizar, solo el backend escriba en el bucket:

```bash
systemctl list-timers --all
sudo systemctl disable --now <timer>.timer
```

Usa el nombre que muestre `list-timers` en tu equipo. No tenemos registrado el nombre del servicio que inicia el temporizador; `systemctl list-timers` lo muestra en la columna `ACTIVATES`. Si el servicio está en ejecución, espera a que termine antes del paso 2.

Si abandonas la actualización antes del paso 3, habilita de nuevo el temporizador para que el equipo siga subiendo archivos como antes:

```bash
sudo systemctl enable --now <timer>.timer
```

### 1.5 Fijar el nombre de Tailscale del equipo {#pin-the-units-tailscale-name}

La actualización cambia el nombre del equipo de `digitool` a `captua` (2.6) cuando apt puede acceder a sus repositorios. El alias que permite seguir usando `digitool.local` necesita `avahi-utils`, que instala la actualización. Si el equipo no tiene acceso a apt, conserva su nombre hasta una actualización que sí tenga acceso.

Tailscale toma el nombre del equipo del hostname, salvo que hayas fijado otro nombre. Si accedes al equipo por SSH con su nombre de Tailscale, el cambio de hostname también cambiaría su nombre en la red de Tailscale. Antes de actualizar, fija explícitamente el nombre que tiene ahora en esa red:

```bash
tailscale status --self
sudo tailscale set --hostname=<the unit's current Tailscale name>
```

El software no modifica Tailscale. Omite este paso si el equipo no usa Tailscale.

---

## 2. Ejecutar la actualización {#run-the-update}

### 2.1 Descargar primero el código de 0.1.0-beta {#put-the-0.1.0-code-on-disk-first}

Para instalar 0.1.0-beta, descarga el código nuevo y selecciona su revisión manualmente. Solo después ejecuta `update.sh` con `--no-pull`. Todos los equipos deben seguir este procedimiento para esta instalación. Bash lee el script del disco mientras lo ejecuta. Si `update.sh` descarga su propia actualización, esa ejecución conserva el manejo de errores de la copia anterior y no cuenta con ninguna de las protecciones del script nuevo.

Los equipos usan `main`, que solo cambia con las publicaciones de nuevas versiones. Si un equipo usa `dev`, cámbialo a `main` aquí, una sola vez. Como `pi`, ejecuta:

```bash
git -C /home/pi/dtk fetch origin
git -C /home/pi/dtk rev-parse --verify --quiet refs/heads/main
```

Comprueba que el commit de `last-deployed-SHA` (1.1) forme parte del historial de la versión:

```bash
git -C /home/pi/dtk merge-base --is-ancestor "$(sudo cat /var/lib/dtk/backups/last-deployed-SHA)" origin/main && echo ok
```

El comando debe imprimir `ok`. Si no lo hace, el equipo tiene código posterior a la versión publicada o código que esa versión no contiene. Detente y decide qué hacer con ese código antes de continuar. `update.sh --no-pull` comprueba que la revisión seleccionada descienda de `last-deployed-SHA`; no hace esa comprobación sobre `origin/main` (2.2).

Si el segundo comando del primer bloque no imprime nada, todavía no existe una rama `main` local. Créala con `origin/main` como rama remota de seguimiento:

```bash
git -C /home/pi/dtk checkout --track origin/main
```

Si imprime un commit, la rama `main` local ya existe. Selecciónala, actualízala hasta `origin/main` y configura su rama remota de seguimiento:

```bash
git -C /home/pi/dtk checkout main
git -C /home/pi/dtk merge --ff-only origin/main
git -C /home/pi/dtk branch --set-upstream-to=origin/main
```

Después, en ambos casos:

```bash
git -C /home/pi/dtk rev-parse --abbrev-ref --symbolic-full-name '@{u}'
git -C /home/pi/dtk submodule update --init --recursive
git -C /home/pi/dtk submodule status
git -C /home/pi/dtk status --porcelain --untracked-files=no
git -C /home/pi/dtk submodule foreach --quiet --recursive 'git status --porcelain --untracked-files=no'
```

- El primer comando debe imprimir `origin/main`. Las siguientes ejecuciones de `update.sh` descargan desde esa rama y rechazan la descarga si no hay una rama remota de seguimiento.
- Cada línea de `submodule status` debe empezar con un espacio: esto indica que cada submódulo está en la revisión fijada por el proyecto.
- Los dos últimos comandos no deben imprimir nada. Si la actualización falla, `update.sh` no restaura un repositorio que tenga archivos versionados modificados, y `rollback-update.sh` tampoco acepta uno. Por eso el árbol de trabajo debe estar limpio antes del paso 2.2.

Comprueba también que ningún archivo versionado tenga los indicadores `assume-unchanged` o `skip-worktree`, que ocultan cambios a `git status`. Ninguno de estos comandos debe imprimir nada:

```bash
git -C /home/pi/dtk ls-files -v | grep '^[a-zS] '
git -C /home/pi/dtk submodule foreach --quiet --recursive 'git ls-files -v | grep "^[a-zS] " || true'
```

`update.sh --no-pull` comprueba por su cuenta las revisiones fijadas de los submódulos, los indicadores, los archivos versionados modificados y la ascendencia. Si detecta un problema, rechaza la ejecución sin modificar nada (2.2). No comprueba la rama ni su rama remota de seguimiento. Las comprobaciones anteriores te permiten preparar el repositorio antes de ejecutarlo.

`checkout` rechaza una operación que sobrescribiría cambios locales. Guarda esos cambios aparte manualmente antes de continuar: `update.sh` solo lo hace cuando descarga código.

**Después de volver a una versión anterior a 0.1.0-beta:** la reversión restaura el `update.sh` de esa versión anterior. La próxima actualización debe seguir de nuevo este procedimiento: descarga el código, selecciona la revisión manualmente y ejecuta el nuevo `update.sh` con `--no-pull` (8.4). El procedimiento de "Actualizaciones posteriores" que aparece más abajo ejecutaría el script antiguo.

### 2.2 Ejecutar `update.sh` fuera de la sesión SSH {#run-update.sh-outside-the-ssh-session}

Comprueba que nadie capture imágenes mientras `update.sh` esté en ejecución: el script detiene el servicio durante el proceso. Solo puede haber una actualización o reversión en curso. Ambos scripts toman los bloqueos `/run/dtk-update.lock` y `/run/captua-update.lock`, y rechazan una segunda ejecución: el mensaje indica el identificador del proceso que tiene el bloqueo.

```bash
sudo systemd-run --unit=captua-deploy --collect /home/pi/dtk/scripts/update.sh --yes --no-pull
```

`--no-pull` indica que descargaste el código manualmente. La actualización todavía necesita acceso a apt para instalar `avahi-utils` y cambiar el nombre del equipo (2.6). Si el equipo no tiene ninguna conexión de red, añade `--offline`; el cambio de nombre quedará pendiente. La actualización a 0.3.3 es la excepción: necesita conexión a internet y no admite `--offline` (2.7).

Nunca ejecutes `update.sh` directamente dentro de una sesión SSH. Si pierdes la conexión, el shell envía SIGHUP al script y lo interrumpe a mitad del proceso. Con `systemd-run`, el script funciona en una unidad transitoria propia y continúa aunque pierdas la conexión.

Aquí necesitas `--yes`. `update.sh` pide confirmación cuando la actualización puede necesitar acceso a internet. Sin terminal y sin `--yes`, el script cancela la ejecución.

#### Cuando `--no-pull` rechaza la ejecución {#when---no-pull-refuses}

Con `--no-pull`, `update.sh` instala el código que tienes seleccionado en el repositorio, así que primero comprueba su estado. Cada rechazo ocurre antes de que el script modifique nada. Cada mensaje termina con los comandos para consultar y corregir el problema.

| El mensaje empieza por | Significado | Solución |
|---|---|---|
| `✗ --no-pull: a submodule is not on the commit HEAD records (<commit>),` / `or its staged pointer differs from it (or this could not be read).` | La revisión seleccionada de un submódulo, o su referencia en el área de preparación del superproyecto, no coincide con la referencia gitlink que registra `HEAD`. | Si la referencia está en el área de preparación, ejecuta `git -C /home/pi/dtk reset -q -- <submodule path>`. Después ejecuta `git -C /home/pi/dtk submodule update --init --recursive`. |
| `✗ --no-pull: tracked files are marked assume-unchanged or skip-worktree` | Un archivo versionado del superproyecto o de un submódulo tiene un indicador que oculta sus cambios. El mensaje enumera los archivos. | En el repositorio al que pertenezca cada archivo —el superproyecto o el submódulo con cuyo nombre empieza la ruta indicada—, ejecuta `git -C <repository> update-index --no-assume-unchanged --no-skip-worktree <file>`. Usa la ruta del archivo dentro de ese repositorio. Después revisa `git status --short`. |
| `✗ --no-pull: the checkout has modified tracked files (changed or staged),` | Hay un archivo versionado modificado o en el área de preparación, en el superproyecto o en un submódulo. | Guarda aparte lo que quieras conservar, crea un commit con esos cambios o descártalos. El mensaje incluye comandos `reset --hard HEAD` que descartan todos los cambios locales de archivos versionados. |
| `✗ --no-pull: the code checked out (<commit>) does not descend from the version` / `this unit last deployed (<commit>).`, or `✗ --no-pull: could not check whether the code checked out (<commit>)` / `descends from the version this unit last deployed (<commit>).` | La revisión seleccionada no desciende del commit de `last-deployed-SHA`, o Git no pudo comprobarlo. Instalarla podría poner código incompatible con las migraciones que ya tiene la base de datos de la versión desplegada. | Para volver a una versión anterior, usa el procedimiento de reversión del paso 8. Para instalar una versión nueva, selecciona un commit cuyo historial contenga el commit desplegado. |

Todos los rechazos incluyen `Nothing has been changed.` El script muestra sus comandos de Git con el prefijo `sudo -u pi`; si ya usas la cuenta `pi`, omite ese prefijo. El cuarto rechazo muestra `sudo /home/pi/dtk/scripts/rollback-update.sh`.

**Actualizaciones posteriores, desde 0.1.x**

Una vez instalado 0.1.0-beta, el disco ya contiene el script nuevo. Entonces puedes usar el procedimiento habitual: `sudo systemd-run --unit=captua-deploy --collect /home/pi/captua/scripts/update.sh --yes`.

El script descarga `main` y la actualiza mediante un avance directo (fast-forward). Esto solo vale mientras el repositorio tenga 0.1.0-beta o una versión posterior. Si vuelves a una versión anterior a 0.1.0-beta, el disco vuelve a contener el script antiguo y la siguiente actualización debe seguir el paso 2.1: descarga y selecciona el código manualmente, y después ejecuta el nuevo `update.sh` con `--no-pull` (8.4).

### 2.3 Qué hace `update.sh` {#what-update.sh-does}

En este orden:

1. Registra la versión en ejecución: el último commit desplegado, la imagen del frontend, que conserva con una etiqueta `pre-update-<timestamp>`, y el archivo `pixi.lock` del backend. Si la actualización falla, restaura esos componentes.
2. Solo cuando no usas `--no-pull`, en actualizaciones posteriores: descarga la rama remota de seguimiento, actualiza la rama local mediante un avance directo y sincroniza los submódulos. Rechaza una rama que no admita ese avance directo. Antes de restablecer archivos versionados con cambios locales, guarda una copia en `/var/lib/captua/local-mods-<timestamp>/`. Nunca elimina archivos sin seguimiento.
3. Vuelve a compilar la imagen del frontend y ejecuta `pixi install --locked` para el backend. Los contenedores y el backend siguen funcionando, aunque el disco ya contiene el código y el entorno de pixi nuevos.
4. Ejecuta `provision-chdk-usb.sh`, `provision-rclone.sh --advisory` y `provision-hostname.sh --prepare --advisory`. El segundo instala la versión fijada de rclone si hace falta y conserva lo que ya registra `offsite.env`. Con `--advisory` nunca escribe una clave de lectura. El tercero instala lo necesario para cambiar el nombre del equipo (2.6).
5. Genera la copia de prueba de la base de datos mientras el equipo presta servicio (1.3) y registra el destino de reversión en `/var/lib/captua/backups/pre-update-SHA`.
6. Detiene `captua`, comprueba que no quede ningún proceso del backend y cambia el nombre de un equipo `digitool` a `captua` (2.6).
7. Inicia solo la base de datos y genera la copia con el backend detenido.
8. Escribe el registro sin resolver (7.3), aplica las migraciones con `pixi run db-upgrade` y detiene la base de datos.
9. Inicia `captua` y espera hasta 300 segundos a que el backend responda a `/health`.
10. Escribe el commit nuevo en `last-deployed-SHA`, elimina el registro sin resolver y vuelve a iniciar el quiosco (2.6).

En un equipo que todavía tiene los nombres provisionales, la actualización a 0.3.3 primero cambia sus nombres a `captua` (2.7), en cuanto el disco contiene el código nuevo y antes de los demás pasos.

El paso 7 explica qué hace `update.sh` si alguno de estos pasos falla.

Desde 0.4.0, nginx también sirve la página de actualización mientras Captua está detenido. Antes de detener `captua` (paso 6), `update.sh` copia a `/run/captua-nginx-page` la página de actualización instalada, y el contenedor de nginx monta esa carpeta en modo de solo lectura. Mientras la página esté allí y ningún servicio responda detrás de nginx, nginx responde a una solicitud de página con la página de actualización, y a una solicitud bajo `/api`, con 503 y `{"status":"unavailable","detail":"Captua is stopped for an update."}`. `update.sh` elimina la página cuando el backend responde a `/health` (paso 9) o cuando el script termina de cualquier otra forma. `rollback-update.sh` hace lo mismo. La actualización a 0.4.0 es la excepción: mientras Captua está detenido, sigue en funcionamiento el nginx de 0.3.3, que no tiene esa carpeta, y quien abra Captua ve el error de puerta de enlace de nginx.

### 2.4 Seguir el progreso {#follow-it}

```bash
journalctl -u captua-deploy -f
```

El script ha terminado cuando imprime `Update complete!` o uno de sus mensajes de error. Con `--collect`, systemd elimina la unidad transitoria al terminar el script; aun así, `journalctl -u captua-deploy` permite leer su registro.

El script solo imprime `Update complete!` después de que el backend haya respondido a `/health`, en el paso 9 anterior. Revisa también los mensajes de arranque:

```bash
curl -s http://localhost:8000/health
journalctl -u captua --since "15 min ago" | grep -E "Volume layout:|Cannot start|Traceback"
```

Desde 0.4.0, cuando el proceso del backend termina por una señal fatal, como ocurre con un fallo en una biblioteca de cámara, Python escribe en el registro de eventos la traza de pila de cada hilo. Léela con `journalctl -u captua`. `start.sh` activa esta opción (`PYTHONFAULTHANDLER=1`) a partir de la actualización. `scripts/captua.service` también la activa, pero ese cambio solo se aplica al archivo de unidad de systemd ya instalado cuando se vuelve a ejecutar `install-service.sh`.

`/health` responde `{"status":"ok"}` solo cuando el backend ha terminado de arrancar. A través de nginx, la misma ruta es `http://localhost/api/health`. Los mensajes `Cannot start: database schema is out of date` o `Cannot start: the database is unreachable` indican que el backend rechazó el inicio del servicio. Para las líneas `Volume layout:`, consulta 3.4.

### 2.5 Comprobar que todavía no haya cargas {#check-that-nothing-uploads-yet}

Al arrancar, el backend solo activa sus tareas programadas de carga cuando tiene tanto `CAPTUA_OFFSITE_REMOTE` como un `CAPTUA_OFFSITE_TENANT` válido. Un equipo que aún no has preparado para 0.1.0-beta no tiene tenant y, por tanto, no sube nada. Compruébalo antes del paso 3 con la solicitud de 6.3: `images.enabled` debe ser `false`.

Si es `true`, el proceso de carga usa el nombre del archivo en el disco como clave de cada objeto. Una imagen que ya copiaste al bucket con un nombre del contrato tendría otra carga bajo una segunda clave; después, `adopt-map` rechazaría su entrada con `key_differs`. Si `offsite.env` ya registra un destino remoto y un tenant, crea el archivo de suspensión de cargas (4.0) antes del paso 2. Así, el backend mantendrá suspendidas las cargas desde el reinicio de la actualización. En `offsite.env`, las dos claves aparecen con sus nombres `DTK_`:

```bash
sudo grep -E '^DTK_OFFSITE_(REMOTE|TENANT)=' /var/lib/dtk/offsite.env
```

### 2.6 El nombre del equipo: de digitool a captua {#the-unit-name-digitool-becomes-captua}

Desde 0.1.0-beta, todos los equipos tienen el nombre `captua` y responden en `http://captua.local`. El navegador llama a la API en `/api`, en el mismo origen que la página, a través de nginx. Por eso también puedes abrir el equipo por su dirección IP o por cualquier otro nombre que apunte a él. El quiosco abre `http://localhost` en lugar de `http://localhost:3000`.

`update.sh` solo cambia el nombre si el hostname es exactamente `digitool` y `.env` contiene `HOST_IP=digitool.local`. Si alguien asignó otro nombre manualmente, el script lo conserva. `scripts/provision-hostname.sh` realiza el trabajo en dos llamadas:

- Antes de detener el servicio, con `--prepare`: instala `avahi-utils` mediante apt si falta, el script de alias `/usr/local/sbin/captua-mdns-alias`, su unidad `captua-mdns-alias.service`, el script de respuesta a eventos de NetworkManager `/etc/NetworkManager/dispatcher.d/90-captua-mdns-alias` y el archivo adicional de configuración `/etc/systemd/system/captua.service.d/hostname-repair.conf`. También intenta usar apt con `--no-pull`, así que la instalación de 0.1.0-beta (2.1) cambia el nombre si el equipo tiene acceso a apt. Solo `update.sh --no-pull --offline` omite apt. Si no puede instalar `avahi-utils`, el registro indica `The rename to captua waits for avahi-utils`: el equipo conserva `digitool` hasta una actualización con acceso a apt y la actualización continúa.
- Con `captua` detenido, con `--switch`: escribe `127.0.1.1 captua digitool` en `/etc/hosts`, ejecuta `hostnamectl set-hostname captua`, reinicia `avahi-daemon` e inicia `captua-mdns-alias`, que mantiene la respuesta de `digitool.local`. La versión 0.2.0 todavía instala el alias; ninguna versión lo ha retirado. Después comprueba que `captua.local` y `digitool.local` resuelvan a una dirección del propio equipo. Si alguno no responde o apunta a otro dispositivo, restaura el nombre, `/etc/hosts`, avahi y el alias, y conserva `.env` sin cambios. Si ambos apuntan al equipo, establece `HOST_IP=captua.local` en `.env` y añade `http://captua.local` a `CORS_ORIGINS`, conservando `http://digitool.local`.

Ninguna de las dos llamadas puede hacer fallar la actualización. Si el cambio de nombre no termina, el script imprime `⚠ The rename to captua did not finish` y el equipo sigue funcionando como `digitool`.

Si un corte de corriente interrumpe el cambio de nombre, el siguiente arranque de `captua` ejecuta `provision-hostname.sh --repair` mediante el archivo adicional de configuración. Si el hostname ya había cambiado, el script vuelve a escribir `127.0.1.1 captua digitool`, inicia el alias y comprueba ambos nombres. Si ambos apuntan al equipo, termina de actualizar `.env` y registra el cambio como completo. Si `captua.local` apunta a otro dispositivo, deshace el cambio. Si los nombres aún no responden, por ejemplo porque no hay red al arrancar, termina de actualizar `.env` y deja el registro pendiente para el próximo arranque.

Si el hostname sigue siendo `digitool`, el script deshace el cambio. Si alguien asignó otro nombre manualmente con `--name`, conserva ese nombre y elimina el registro. Al deshacer el cambio, solo restaura `/etc/hosts` cuando el hostname vuelve a ser `digitool`; si `hostnamectl` falla, conserva el estado para que el siguiente arranque vuelva a intentarlo. El script también termina de reparar un equipo llamado `captua` cuyo `.env` aún contiene `HOST_IP=digitool.local`, independientemente del estado del registro. La reparación elimina además los archivos temporales que un corte de corriente puede dejar junto a `.env`, `/etc/hosts` y el registro.

Una actualización fallida y una reversión restauran el código, pero conservan el nombre. El código anterior a 0.1.0-beta funciona con él: su frontend llama a `http://${HOST_IP}/api`, ahora `http://captua.local/api`, y `CORS_ORIGINS` incluye ambos nombres. Así, una página abierta en `digitool.local` puede llamar a la API.

Cuando la versión nueva responde a `/health`, `update.sh` termina el proceso `cage` del quiosco, únicamente el de `pi`, y el inicio automático de sesión de tty1 vuelve a lanzarlo con el `start-kiosk.sh` nuevo en `http://localhost`. Ese es un origen nuevo para el navegador, así que el quiosco pide iniciar sesión una vez. `update.sh --resolve-forward` (7.4) vuelve a lanzar el quiosco del mismo modo después de iniciar `captua`; una reversión lo abre en la dirección de la versión restaurada.

El bloqueo del perfil de Chromium, `~/.config/chromium/SingletonLock`, registra el hostname con el que Chromium lo creó, y Chromium rechaza un perfil bloqueado con otro nombre. El cambio de nombre actualiza el bloqueo del quiosco en ejecución a `captua`; si deshace el cambio, lo devuelve a `digitool`. Así, el siguiente Chromium puede usar el perfil con el `start-kiosk.sh` que haya en el disco después de una actualización, restauración o reversión. El script obtiene el usuario del quiosco del inicio automático de sesión de tty1 que configura `install-kiosk-service.sh`. Antes de iniciar Chromium, el `start-kiosk.sh` de 0.1.0-beta también elimina `SingletonLock`, `SingletonCookie` y `SingletonSocket`, salvo que siga activo un Chromium de `pi`.

Dos equipos de la misma red llamados `digitool` no pueden adoptar ambos el nombre `captua`: la comprobación del segundo detecta que el primero responde como `captua.local` y deshace el cambio. Asigna al segundo un nombre propio manualmente, como explica la solución de problemas de [Preparación y distribución de tarjetas SD](/guia/instalacion/tarjetas-sd/). La actualización conservará ese nombre.

---

### 2.7 La actualización a 0.3.3: el nombre reemplaza al nombre provisional {#the-update-to-0.3.3}

Hasta 0.3.2, el servicio, las carpetas y las variables de configuración de un equipo tenían un nombre provisional, `dtk`. Con la primera actualización a 0.3.3 pasan a llamarse `captua`:

| Antes de 0.3.3 | Desde 0.3.3 |
|---|---|
| el servicio `dtk` | `captua` |
| `/home/pi/dtk` | `/home/pi/captua` |
| `/var/lib/dtk` | `/var/lib/captua` |
| `/etc/dtk`, `/var/log/dtk` | `/etc/captua`, `/var/log/captua` |
| variables con nombre `DTK_…` | `CAPTUA_…` |

En un equipo que todavía tiene 0.3.2 o una versión anterior, ejecuta los comandos de esta página con los nombres de la columna de la izquierda.

**Antes de ejecutarla**

- El equipo necesita conexión a internet: la actualización vuelve a instalar el entorno del backend en la carpeta nueva.
- Nadie debe estar capturando. Captua queda detenido durante unos minutos.

**Ejecútala** como cualquier otra actualización (2.2 o "Actualizaciones posteriores"), desde `/home/pi/dtk`. Es el último comando que ejecutas con ese nombre.

**Qué hace la actualización.** Cambia todos los nombres sin mover nada y sin copiar ninguna imagen. Registra cada paso en `/var/lib/captua-rename`. Cuando termina de cambiar los nombres, imprime `The unit carries the captua names.` y sigue con los pasos de 2.3.

**Si el script rechaza la actualización.** El script lo comprueba todo antes de hacer el primer cambio, así que, si la rechaza, el equipo queda como estaba. El mensaje indica el motivo:

- el repositorio tiene archivos modificados o la revisión seleccionada no es la instalada;
- quedó sin terminar un cambio de nombre de un proyecto, una adopción de capturas o un traslado de volúmenes;
- las variables de configuración indican una carpeta de datos distinta de la estándar;
- el equipo no tiene conexión a internet, o el comando incluye `--offline`.

**Si la actualización queda a medias.** Vuelve a ejecutar el mismo comando desde la carpeta que exista, `/home/pi/dtk` o `/home/pi/captua`. El script retoma la actualización en el paso en que quedó.

**Después.** Reinicia Captua con `sudo systemctl restart captua` y consulta su registro de eventos con `journalctl -u captua`.

---

### 2.8 La actualización a 0.5.0: de colección a volumen {#the-update-to-0.5.0}

Hasta 0.4.x, lo que la interfaz llama volumen se llamaba colección en la base de datos y en la API. Desde 0.5.0, también allí se llama volumen.

**Qué cambia la actualización.** La actualización cambia el nombre de la tabla `collections` a `volumes` y el de siete columnas: en esa tabla, `parent_collection_id` pasa a llamarse `parent_volume_id`, y en las seis tablas que hacen referencia a un volumen, `collection_id` pasa a llamarse `volume_id`. Del mismo modo, cambia el nombre de la secuencia de la tabla y el de las restricciones y los índices que llevan el nombre de la tabla o de esas columnas. Además, elimina la columna `collection_type`: si un volumen tenía un valor en esa columna, la actualización lo conserva en los metadatos archivísticos del volumen, con la clave `collection_type`. Aparte de ese valor, la actualización no reescribe ningún dato guardado: las entradas que ya estaban en **Actividad del sistema**, los manifiestos que Captua envía a Fisqua y los metadatos archivísticos de los volúmenes conservan la palabra "collection" donde aparezca.

**Ejecútala** como cualquier otra actualización (2.2 o "Actualizaciones posteriores"). No necesita ningún paso adicional.

**Si la migración rechaza la actualización.** Antes de cambiar nada, la migración compara los objetos de la base de datos cuyo nombre contiene `collection` con los que crean las versiones anteriores. Si no coinciden, se detiene con este mensaje, seguido de la lista de diferencias:

```text
Cannot upgrade: the database's objects named after a collection are not the ones this revision expects, so it changes nothing. Differences:
```

La migración se ejecuta en una sola transacción, así que, después de un rechazo, la base de datos queda como estaba. Luego `update.sh` restaura la versión anterior y la inicia, como indica 7.1. Guarda la línea que contiene `Differences:`. Este comando la muestra:

```bash
journalctl -u captua-deploy | grep 'Differences:'
```

La migración también rechaza la actualización cuando en los metadatos archivísticos de algún volumen no se puede guardar el valor de `collection_type`. En ese caso, el mensaje empieza por `Cannot upgrade: collection_type is to be kept in archival_metadata before it is dropped` e indica esos volúmenes. Como dice el mensaje, corrige esas filas y vuelve a ejecutar la actualización.

**Después.**

- **Una página abierta desde antes de la actualización no puede guardar nada.** El backend rechaza cualquier cambio enviado desde una página de otra versión y responde con un mensaje en inglés, seguido de su traducción al español:

  ```text
  Esta página es de una versión anterior de Captua, así que no se cambió nada. Recarga la página y vuelve a intentarlo.
  ```

  Recarga la página.
- **Marcadores y enlaces.** Una dirección de la página de un volumen bajo `/dashboard/projects/<project>/collections/<volume>/` se redirige a la misma página bajo `/dashboard/projects/<project>/volumes/<volume>/`. La pantalla de captura y **Por recapturar** todavía aceptan un volumen indicado con `?collectionId=`. Las dos formas antiguas se mantienen hasta 0.6.0.
- **Scripts que llaman a la API.** Las rutas de volúmenes de la API están bajo `/volumes`, y una solicitud a `/collections` recibe `404`. Hasta 0.6.0, el backend rechaza con `400`, sin escribir nada, una solicitud que lleve `collection_id`, `parent_collection_id` o `target_collection_id` como parámetro de consulta, o `collection_id`, `parent_collection_id` o `collection_type` en el nivel superior de un cuerpo JSON. También rechaza con `400` cualquier solicitud que pueda cambiar algo (cualquier método salvo `GET`, `HEAD` y `OPTIONS`), excepto las de inicio y cierre de sesión, si su encabezado `X-Captua-Interface-Version` no indica la versión que ejecuta el backend. El backend indica esa versión en el encabezado `X-Captua-Backend-Version` de cada respuesta. Modifica los scripts propios que llamen a la API ([referencia de la API](/docs/developers/api-reference/)).
- **Exportaciones.** Una exportación nueva se llama `volume_<id>_<timestamp>.zip`. Las exportaciones hechas antes de la actualización, llamadas `collection_<id>_<timestamp>.zip`, se pueden seguir descargando, y Captua también las elimina cuando borra las exportaciones antiguas. En una exportación nueva, `metadata.json` tiene la versión 4 del esquema: el objeto que describe el volumen se llama `volume` y no tiene `collection_type`.

## 3. Asignar a cada volumen su raíz y reiniciar {#give-each-volume-its-stem-then-restart}

### 3.1 Asignar las raíces {#set-the-stems}

En la interfaz, abre el proyecto, edita cada volumen con **Editar volumen** y completa el campo **RAÍZ**. Estas son las reglas:

- Letras minúsculas y dígitos unidos por guiones simples, con un máximo de 27 caracteres.
- La raíz debe coincidir con el código de referencia del volumen en Fisqua. El backend rechaza una raíz distinta del código registrado. En **Editar volumen**, el mensaje es `La raíz tiene que coincidir con el código de referencia del volumen en Fisqua: usa "<code>" en lugar de "<stem>".` Una solicitud `PATCH` al volumen recibe `409` con `The reference code '<code>' is not the file name stem '<stem>'; a volume's reference code is its file name stem.` Una importación rechaza ese elemento con `filename_stem_differs_from_reference_code` ("The filenameStem is not the same as the referenceCode.") y continúa con el resto.
- Debe ser única en el equipo y no coincidir con el nombre del directorio de un proyecto.
- El backend la rechaza mientras `<projects root>/<stem>/` contenga archivos ajenos al volumen.
- Puedes asignar en cualquier momento una raíz a un volumen que no la tiene, incluso después de capturar imágenes. Una vez que el volumen tiene raíz y capturas, no puedes cambiarla ni borrarla.

En un volumen que ya tiene imágenes, la raíz queda fija en cuanto la guardas. Antes de guardar, compara cada raíz con el código de referencia del volumen en Fisqua.

Asignar una raíz no mueve ningún archivo. El backend escribe inmediatamente las capturas nuevas de ese volumen en `<stem>/captures/`. No captures en un volumen con mapa de nombres hasta completar sus operaciones `adopt-map` y `raise-capture-counter` (5.1, 5.3): antes de ellas, el backend podría asignar a una captura un número que ya existe en el bucket.

### 3.2 Previsualizar el traslado, opcional {#preview-the-move-optional}

`python -m app.core.volume_layout --dry-run` imprime en JSON qué movería el siguiente arranque, sin escribir nada. Necesita la base de datos activa y el backend detenido. Detén `captua`, inicia solo la base de datos, ejecuta el comando y vuelve a detener la base de datos. Comprueba este procedimiento en el equipo de pruebas:

```bash
sudo systemctl stop captua
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml up -d db
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml exec -T db pg_isready
cd /home/pi/captua/backend
pixi run python -m app.core.volume_layout --dry-run > ~/volume-layout-dry-run.json
sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml down --remove-orphans
```

Repite `pg_isready` hasta que indique que el servidor acepta conexiones. El comando de simulación termina con `1` si `failed` no está vacío y con `2` si rechaza la operación porque hay un diario de operaciones que no puede completar. No vuelvas a iniciar `captua` aquí; lo harás en 3.3.

### 3.3 Reiniciar para que el backend mueva los archivos {#restart-so-the-backend-moves-the-files}

```bash
sudo systemctl restart captua
```

No reinicies hasta comprobar todas las raíces. A partir de este arranque, los archivos de cada volumen con raíz estarán en `<stem>/`, y una reversión ya no devolverá el equipo a un estado utilizable (8.3).

En cada arranque, antes de prestar servicio, el backend mueve los archivos existentes de cada volumen con raíz desde la estructura basada en nombres a `<stem>/captures/`, `<stem>/previews/` y `<stem>/thumbnails/`. Trabaja un volumen a la vez, mediante un diario de operaciones en `/var/lib/captua/volume-layout.journal`, y completa cualquier lote interrumpido en el siguiente arranque. Una vez que todos los volúmenes con raíz están en su lugar, no mueve nada.

Si un volumen ya tenía raíz antes de la actualización, el backend ya movió sus archivos cuando `update.sh` lo inició.

### 3.4 Leer las líneas `Volume layout:` {#read-the-volume-layout-lines}

```bash
journalctl -u captua --since "15 min ago" | grep "Volume layout:"
```

El backend solo escribe la línea de resumen cuando movió o adoptó archivos, o completó una operación pendiente. Si reinicias después de asignar raíces a volúmenes con archivos y no aparece esa línea, revisa el resultado.

| Línea | Significado |
|---|---|
| `moved N image(s) and pointed M row(s) at files already in volume directories under <root>` | El resumen. `M` cuenta las filas cuya ruta anterior ya no existía y cuyo archivo apareció en `captures/` con el sha256 registrado al capturar. |
| `image N not moved, left at <path>: <error>` | El backend no pudo mover el archivo. Conservó el archivo y su fila sin cambios y continuó con la siguiente imagen. La fila sigue fuera de lugar, así que volverá a intentarlo en el próximo arranque. |
| `image N not moved (<reason>): <path>` | El plan omitió la imagen. Los motivos aparecen más abajo. |
| `<dir> already holds what is not volume N's, so its files are not moved there: [...]` | `<stem>/` contiene entradas ajenas a todas las imágenes del volumen. El backend no mueve ningún archivo del volumen hasta que retires esas entradas. |
| `<root>/<stem> or one of its directories resolves outside the projects root <root>; ...` | Un enlace dentro de `<stem>/` apunta fuera del directorio raíz de proyectos. El backend no mueve nada de ese volumen. |
| `sidecar not yet beside its master, still at <path>` | El backend movió el original RAW, pero no su vista previa. Vuelve a intentar moverla en cada arranque. |
| `file no record references, left where it is: <path>` | Ninguna fila hace referencia a ese archivo, que está en un directorio de volumen o en uno del que el backend retiró archivos. Ningún proceso lo elimina. Dentro de `<stem>/`, bloquea traslados posteriores del volumen con `stem_dir_occupied` hasta que lo retires. |
| `temporary file of an interrupted write, left where it is: <path>` | El backend deja el archivo en su lugar; no bloquea el traslado. |
| `generated thumbnail no row references, left where it is: <path>` | El backend deja la miniatura en su lugar; no bloquea el traslado. |
| `no capture checksum is held for image N at <path>; no relocation record is written for its move to <path>` | El backend movió el archivo, pero el manifiesto no contiene su suma de comprobación, así que no registra allí el cambio de nombre. |
| `no manifest holds a capture record for capture(s) [...] of volume N` | El manifiesto del volumen carece de registros de captura que tampoco figuran en otros manifiestos. |
| `copied N missing record(s) into volume N's manifest` | El backend copió desde otros manifiestos los registros de captura que faltaban. |
| `completing the interrupted batch of volume N` | El backend completó un lote interrumpido por un fallo o un corte de corriente. |
| `not run, the projects root is not usable: ...` | El backend no movió nada y sigue prestando servicio. |
| `refusing to serve` | El diario de operaciones indica otro directorio raíz de proyectos, o el backend no puede leer el diario o la lista de archivos auxiliares. El backend no inicia el servicio hasta que resuelvas el problema. Si indica otro directorio raíz, vuelve a activar ese almacenamiento y reinicia. |
| `failed` | Un error inesperado. El backend presta servicio salvo que el fallo haya dejado un diario de operaciones pendiente. |

Motivos para omitir una imagen:

| Motivo | Significado |
|---|---|
| `stem_dir_occupied` | `<stem>/` contiene archivos ajenos al volumen; consulta la tabla anterior. |
| `stem_dir_is_project_tree` | `<stem>/` es un directorio de proyecto activo. |
| `stem_dir_outside_projects_root` | `<stem>/` apunta fuera del directorio raíz de proyectos. |
| `no_stem` | La raíz guardada no es válida. |
| `outside_storage`, `outside_projects_root` | La ruta de la fila está fuera del directorio raíz de proyectos activo. Los archivos cargados antes de esta estructura en `/var/lib/captua/uploads/` permanecen allí y reciben estos motivos. |
| `missing` | El archivo de la fila no existe y ningún archivo de `captures/` coincide con el sha256 registrado al capturar. |
| `row_changed` | La fila cambió mientras el backend preparaba el traslado. |

El registro de systemd también contiene mensajes de nivel INFO, como el de archivos liberados cuyas referencias ahora apuntan a sus nombres nuevos. Desde el backend `aa0a10a` (#134), el backend envía a stderr los mensajes INFO de sus registradores `app.*` y `capture.*`; systemd los registra con el formato `<LEVEL> <logger>: <message>` (`app/core/logging_setup.py`). `CAPTUA_LOG_LEVEL` establece el nivel, con `INFO` como valor predeterminado.

---

## 4. Preparar la copia externa sin reiniciar {#provision-the-offsite-copy-without-restarting}

### 4.0 Crear el archivo de suspensión de cargas {#create-the-upload-hold}

Mientras exista `/var/lib/captua/offsite-hold`, el equipo no envía nada a la copia externa:

- El backend no sube ni enumera imágenes. Si ya hay una carga en curso, la detiene después del objeto que está procesando.
- El backend no genera copias del catálogo.
- El backend rechaza la liberación de un volumen de la tarjeta. La simulación de liberación y la restauración siguen disponibles.

El backend comprueba la existencia del archivo al empezar cada ejecución. Crearlo o eliminarlo afecta a la siguiente ejecución sin necesidad de reiniciar. La suspensión también continúa después de reinicios por fallos, reinicios del equipo o cortes de corriente. Los comandos del paso 5 no consultan ese archivo. Solo importa que exista. Puedes cambiar su ruta con `CAPTUA_OFFSITE_HOLD_FILE`. `GET /system/catalogue-backup` informa de él mediante `held` y `hold_file`. La suspensión también afecta al envío a Fisqua y a la consulta de su estado: ambos responden "held" al empezar, sin llamar a Fisqua ni crear un manifiesto (9.3).

Crea el archivo antes de preparar la copia externa, o antes del paso 2 si `offsite.env` ya registra un destino remoto y un tenant (2.5):

```bash
sudo touch /var/lib/captua/offsite-hold
```

Elimínalo como último paso, en 6.2.

### 4.1 El archivo de claves {#the-key-file}

Usa un editor para guardar las credenciales del equipo en un archivo que solo pueda leer `root`:

```bash
sudo install -m 0600 /dev/null /root/captua-offsite-key
sudo nano /root/captua-offsite-key
```

Incluye estas líneas:

```text
KEY_ID=...
APP_KEY=...
BUCKET=...
READ_KEY_ID=...
READ_APP_KEY=...
```

`provision-rclone.sh` muestra el mismo archivo como un heredoc (`sudo sh -c 'cat > /root/captua-offsite-key' <<'END'`). Si lo escribes en un shell interactivo, el historial guarda las líneas del heredoc, incluidas las claves. Usar un editor evita incluirlas en el historial.

| Clave | Qué contiene |
|---|---|
| `KEY_ID`, `APP_KEY` | La clave de escritura del equipo, `captua-<n>-write`, con `listBuckets`, `listFiles` y `writeFiles`. No tiene `readFiles` ni `deleteFiles`, así que alguien que robe el equipo no puede descargar ni borrar el archivo remoto. |
| `BUCKET` | El bucket del equipo; consulta la tabla siguiente. |
| `READ_KEY_ID`, `READ_APP_KEY` | Opcionales. La clave de lectura del equipo, `captua-<n>-read`, con `listBuckets`, `listFiles` y `readFiles`. Debe ser distinta de la clave de escritura. Sin ella, no puedes restaurar un volumen liberado. |

Ambas claves limitan el acceso al bucket del equipo y al prefijo de su tenant. `provision-rclone.sh` solo exige `writeFiles` y `listFiles` para la clave de escritura, y `listFiles` y `readFiles` para la de lectura. Las claves emitidas para 0.1.0-beta también incluyen `listBuckets`, como las claves provisionales anteriores. Probamos cada clave de 0.1.0-beta desde una estación de trabajo con la herramienta `b2`: permitió la autenticación y la consulta de su prefijo de tenant, y rechazó el acceso fuera de él. Todavía no hemos usado esas claves con rclone en un equipo ni probado una clave sin `listBuckets`. Falta comprobar si rclone necesita ese permiso. El archivo tiene permisos 0600 y pertenece a `root`.

Para la conexión con Fisqua, el mismo archivo contiene `FISQUA_TOKEN=<token>`, el token que Fisqua emitió para este equipo: exactamente 64 caracteres hexadecimales en minúsculas (9.2).

#### Equipos y tenants {#units-and-tenants}

Cada equipo tiene su propio tenant y su propio par de claves, y varios equipos pueden compartir un bucket. Quien administra el almacenamiento de la copia externa registra estos datos para cada equipo:

| Equipo | Tenant (`--tenant`) | Bucket (`BUCKET`) | Claves |
|---|---|---|---|
| `captua-<n>` | `<tenant>` | `<bucket>` | `captua-<n>-write`, `captua-<n>-read` |

Nunca incluyas un identificador de clave ni una clave de aplicación en un registro, una incidencia o esta guía.

Nunca pases una clave como asignación delante de `sudo`: formará parte de la línea de comandos de sudo, que cualquier usuario local puede leer en `/proc/<pid>/cmdline`.

### 4.2 Ejecutar el script de preparación {#run-the-provisioning-script}

```bash
sudo CAPTUA_OFFSITE_KEY_FILE=/root/captua-offsite-key \
    /home/pi/captua/scripts/provision-rclone.sh \
    --tenant <tenant> \
    --dump-recipient <age-recipient>
```

- `--tenant` es el prefijo de las claves de todos los objetos del equipo y su identificador en la URL de Fisqua. El script exige entre 1 y 63 caracteres: letras minúsculas, dígitos y guiones simples. Debe empezar por una letra y no terminar con un guion. Rechaza `platform`, `www`, `api`, `admin` y `app`. Para reemplazar un tenant ya registrado, también necesitas `--change-tenant`.
- `--dump-recipient` es la clave pública de age con la que Captua cifra las copias del catálogo: `age1` seguido de 58 caracteres. Todos los equipos usan el mismo destinatario; te lo da quien guarda la clave privada correspondiente. El script rechaza una clave privada. Nunca guardes la clave privada en el equipo.
- `--fisqua-env production` o `--fisqua-env staging` activa la conexión con Fisqua, con `FISQUA_TOKEN` en el archivo de claves (9.2).
- En ejecuciones posteriores que no indiquen esos valores, el script conserva el tenant, el destinatario de las copias, el entorno de Fisqua y su token. Esto incluye la ejecución de cada actualización.

Antes de probar el bucket, el script comprueba que `api.backblazeb2.com` responda. Cuenta cualquier respuesta HTTP, incluso un estado de error. Solo omite las pruebas cuando no puede establecer la conexión, y entonces lo indica. Las pruebas verifican las credenciales: el script enumera el prefijo del tenant una vez con la clave de escritura y, si esta ejecución escribió una clave de lectura, otra vez con ella. Una consulta fallida imprime una advertencia y no detiene la ejecución. Sin tenant registrado, la prueba de escritura enumera el bucket y el script omite la de lectura.

El script escribe la configuración de rclone en `/var/lib/captua/rclone.conf`, con el destino remoto de carga y `[b2read]` cuando proporcionas una clave de lectura, y escribe completo `/var/lib/captua/offsite.env`. Ambos archivos tienen permisos 0600 y pertenecen a `pi`. Nunca reemplaza una credencial existente. No inicia, detiene ni reinicia `captua`.

Si indica `/var/lib/captua/rclone.conf already exists and was NOT replaced`, el script no usó las credenciales ni escribió `offsite.env`. No registró nada, incluidos el tenant y el destinatario. Resuélvelo antes del paso 5: el script muestra el comando para mover el archivo aparte. Después vuelve a ejecutar el comando de 4.2 con `--tenant` y `--dump-recipient`. La línea de repetición que muestra el script omite ambos valores, y todavía no están registrados.

Cuando la ejecución termine correctamente, elimina el archivo de claves:

```bash
sudo rm /root/captua-offsite-key
```

### 4.3 Comprobar los valores registrados {#check-what-was-recorded}

```bash
sudo sed 's/^CAPTUA_FISQUA_TOKEN=.*/CAPTUA_FISQUA_TOKEN=(not shown)/' /var/lib/captua/offsite.env
```

`sed` imprime el archivo con el token de Fisqua reemplazado para que no aparezca en pantalla. En el archivo, las claves llevan los nombres `CAPTUA_`. Contiene `CAPTUA_RCLONE_BIN`, `CAPTUA_OFFSITE_REMOTE`, `CAPTUA_OFFSITE_TENANT` y `CAPTUA_OFFSITE_DUMP_RECIPIENT`; `CAPTUA_OFFSITE_READ_REMOTE` si proporcionaste una clave de lectura; `CAPTUA_RCLONE_CONFIG` si la ejecución estableció la ruta de configuración de rclone; y `CAPTUA_FISQUA_TOKEN` y `CAPTUA_FISQUA_ENV` si el equipo tiene conexión con Fisqua (9.2).

### 4.4 Por qué todavía no hay cargas {#why-nothing-uploads-yet}

El backend lee `.env` y `/var/lib/captua/offsite.env` una sola vez, al crear su configuración durante la importación. Un valor de `offsite.env` tiene prioridad sobre el mismo valor de `.env`. El backend inicia las tareas programadas de cargas y copias al arrancar. Por eso el proceso activo conserva la configuración con la que arrancó, todavía sin tenant, y no sube nada hasta el reinicio del paso 6.

Cada comando del paso 5 es un proceso nuevo que crea su configuración al empezar y lee el `offsite.env` nuevo. Por eso el paso 5 puede consultar el bucket y registrar claves antes de la primera carga.

Si un fallo, un reinicio o un corte de corriente reinicia el backend antes del paso 6, el proceso nuevo lee el tenant. El archivo de suspensión (4.0) impide que suba archivos en ese caso.

### 4.5 Ancho de banda para la copia externa {#offsite-bandwidth}

El backend aplica un único límite de ancho de banda a las cargas de imágenes, las cargas de copias del catálogo y la restauración de archivos liberados: `CAPTUA_OFFSITE_BWLIMIT`, que pasa a rclone como `--bwlimit`. No limita las consultas del bucket ni las llamadas a Fisqua. El valor predeterminado es `750k`, aproximadamente 750 KB/s; falta comprobar la unidad que interpreta rclone. Ese valor ya funciona en un equipo con una conexión de unos 12 Mbit/s. Para otro lugar, mide la velocidad de subida en Mbit/s, divide entre 8 para obtener MB/s y usa aproximadamente la mitad: una conexión de unos 25 Mbit/s da unos 3 MB/s, y la mitad es `1.5M`.

Configúralo en `/home/pi/captua/.env`, con el nombre `CAPTUA_`, como las demás variables de los archivos del equipo; `provision-rclone.sh` no escribe ese valor:

```bash
CAPTUA_OFFSITE_BWLIMIT=1.5M
```

El backend lo lee al arrancar. Durante una actualización, configúralo antes del paso 6; el reinicio de 6.1 lo aplicará. Fuera de una actualización, reinicia `captua` con `sudo systemctl restart captua`.

### 4.6 Desde Configuración, sin terminal (desde 0.4.0) {#from-settings}

Desde 0.4.0, en lugar de seguir los pasos 4.1 a 4.3, un administrador puede escribir la configuración de la copia externa en **Configuración › Copia externa**, en el panel "Configuración de la copia externa". Esta vía no sigue el orden de esta guía:

- Mientras exista el archivo de suspensión de cargas (4.0), Captua no guarda la configuración y muestra "La copia externa está en pausa en este equipo. Guarda la configuración cuando se reanude."
- Después de guardar, Captua reinicia el backend, que entonces lee la configuración nueva (4.4).
- Captua no escribe ninguna clave de lectura ni ningún token de Fisqua. A un equipo vinculado con Fisqua, Fisqua le envía la configuración (9.2), y en ese equipo Captua no permite guardarla.

En ese panel, Captua muestra el bucket, el tenant ("Carpeta de la institución"), el ID de la clave y la clave pública del catálogo que están guardados. Nunca muestra la clave de aplicación. Hay dos formas de escribir la configuración:

- **Desde una memoria USB.** Presiona "Descargar la plantilla" y llénala en un computador. Guárdala con el nombre `captua-offsite.txt` directamente en una memoria USB con formato FAT32 o exFAT, fuera de cualquier carpeta. Conecta la memoria al equipo y móntala en **Configuración › Almacenamiento**. Elígela en "Memoria USB" y presiona "Importar desde una memoria USB". El archivo tiene exactamente una línea `KEY=value` para cada uno de estos valores: `BUCKET_NAME`, `APPLICATION_KEY_ID`, `APPLICATION_KEY`, `TENANT` y `CATALOGUE_PUBLIC_KEY`. Se admiten líneas en blanco y líneas que empiezan por `#`. El archivo no puede ocupar más de 4096 bytes. Captua no importa un archivo que después no podría borrar de la memoria. Cuando la configuración queda guardada, Captua borra el archivo y lo indica. Si no puede borrarlo, muestra "Captua no pudo borrar el archivo de la memoria. Bórralo tú antes de sacar la memoria del equipo."
- **A mano.** Presiona "Escribir a mano", llena "Bucket", "ID de la clave", "Clave de aplicación", "Carpeta de la institución (TENANT)" y "Clave pública del catálogo", y presiona "Comprobar y guardar".

Captua comprueba cada valor con la misma regla que le aplica `provision-rclone.sh` y rechaza cualquier valor que contenga una clave privada de age. Antes de escribir nada, lista el contenido de `<bucket>/<tenant>` con las claves que recibió. Después ejecuta `provision-rclone.sh` como `pi`, comprueba que con la configuración que quedó guardada en el equipo se puede listar el contenido del bucket y reinicia el backend. Todo esto puede tardar varios minutos. Mientras tanto, Captua muestra "Comprobando el bucket…". Al terminar, Captua muestra "Configuración guardada. Captua se está reiniciando para empezar a usarla." o "El equipo ya tiene esta configuración. Captua no cambió nada."

Captua no guarda la configuración, e indica el motivo, en estos casos:

- el equipo está vinculado con Fisqua;
- el tenant es distinto del que ya está registrado en este equipo. El tenant no se puede cambiar desde aquí;
- el ID de la clave es distinto del que está guardado, salvo que esté marcada la casilla "Reemplazar la clave guardada";
- hay en curso una captura, una tarea de la copia externa o una vinculación con Fisqua;
- existe el archivo de suspensión de cargas;
- primero hay que reiniciar el equipo, porque Captua ya ejecutó `provision-rclone.sh` en un intento anterior.

Captua no incluye la clave de aplicación en ninguna respuesta, registro ni entrada de auditoría. Captua anota cada intento de guardar en el registro del sistema como `offsite_settings_saved` o `offsite_settings_refused`.

---

## 5. Comandos que debes ejecutar una sola vez {#one-time-commands}

Ejecuta cada comando primero sin `--apply`: así no escribe nada y muestra el informe en JSON. Después ejecútalo con `--apply`. Usa la cuenta `pi` y ejecútalos desde `backend/`, donde el backend encuentra `../.env`:

```bash
cd /home/pi/captua/backend
pixi run python -m app.core.image_upload <command> ... [--apply]
```

Códigos de salida: `0` con el informe; `2` con `error: <reason>`, o con las instrucciones de uso si escribiste mal el comando; `1` con un traceback de Python para cualquier otro fallo. La base de datos debe estar en funcionamiento, así que deja `captua` en ejecución.

Los informes pueden ser largos. Envía cada uno a un archivo y léelo allí:

```bash
pixi run python -m app.core.image_upload adopt-map /path/to/map.json > ~/adopt-map-<stem>-dry.json
```

`adopt`, `adopt-map` y `backfill-preview-digests` calculan los hashes de los archivos de la tarjeta tanto en la simulación como con `--apply`. Por eso ambas ejecuciones tardan si el volumen es grande, y una desconexión de SSH las interrumpe. Con `systemd-run` continúan aunque pierdas la conexión. Envía el informe a un archivo cuyo contenido cada ejecución reemplaza, y los errores al registro de systemd (comprueba esta forma de ejecución en el equipo de pruebas):

```bash
sudo systemd-run --unit=captua-adopt --collect --uid=pi \
    --working-directory=/home/pi/captua/backend \
    --property=StandardOutput=truncate:/home/pi/adopt-map-<stem>.json \
    --property=StandardError=journal \
    /home/pi/.pixi/bin/pixi run python -m app.core.image_upload adopt-map /path/to/map.json --apply
journalctl -u captua-adopt -f
```

### 5.1 `adopt-map`, una vez por cada mapa de cambio de nombres {#adopt-map-once-per-rename-map}

Solo si alguien copió las imágenes del archivo al bucket con los nombres del contrato. El mapa de cambio de nombres es el archivo JSON del contrato 1.1 que enumera, para un volumen, la clave de destino de cada captura y vista previa copiada.

```bash
pixi run python -m app.core.image_upload adopt-map /path/to/map.json
pixi run python -m app.core.image_upload adopt-map /path/to/map.json --apply
```

El comando registra cada entrada que supera todas las comprobaciones como la clave fija y verificada de su imagen, sin subir ningún archivo, tanto si el archivo todavía está en la tarjeta como si no. Si una entrada falla alguna comprobación, el comando la incluye en `refused` con el motivo y no registra nada para ella.

El comando rechaza todo el mapa, muestra `error: <reason>` y no escribe nada cuando:

- no puede leer el archivo, o el archivo no es JSON, o no contiene un objeto JSON;
- los valores de `contract`, `version` o `kind` no son, respectivamente, `fisqua-captua-exchange`, `1.1` y `rename-map`;
- falta el objeto `volume` o `destination`, o `entries` no es una lista;
- ningún volumen del equipo coincide tanto con `volume.captuaCollectionId` como con `volume.stem` del mapa;
- `CAPTUA_OFFSITE_REMOTE` no tiene un valor definido, no tiene el formato `<remote>:<bucket>` o su bucket no coincide con `destination.bucket`;
- `destination.root` no es un prefijo de clave;
- `CAPTUA_OFFSITE_TENANT` no tiene un valor definido, tiene un valor inválido o no coincide con el primer segmento de `destination.root`;
- la solicitud para listar el bucket no obtiene respuesta.

Lee `refused` y `refused_counts` en la simulación. Resuelve cada entrada rechazada cuya imagen todavía esté en la tarjeta antes de que el backend empiece a subir archivos en el paso 6: de lo contrario, el componente de carga subiría ese archivo con una segunda clave, su nombre en el disco. Aplica todos los mapas antes del paso 5.2 para que `adopt` no registre una clave a la que un mapa da otro nombre.

### 5.2 `adopt <prefix>`, para objetos que no figuran en un mapa {#adopt-prefix-for-objects-not-in-a-map}

```bash
pixi run python -m app.core.image_upload adopt <prefix>
pixi run python -m app.core.image_upload adopt <prefix> --apply
```

`<prefix>` es relativo a `CAPTUA_OFFSITE_REMOTE`. El comando lista ese prefijo, calcula el hash de cada imagen que aún no tiene clave y pertenece a un volumen con raíz, y registra un objeto de la lista como clave de la imagen cuando exactamente un objeto tiene el mismo SHA1. El comando informa de las coincidencias ambiguas y las claves que ya tienen asignación, sin registrarlas. Solo busca coincidencias para archivos que todavía están en la tarjeta.

El comando no comprueba el tenant, pero debes darle un prefijo dentro del tenant (`<tenant>/...`). Al liberar espacio, el backend lista el directorio de cada clave y no lista nada fuera del prefijo del tenant. Por eso nunca puedes liberar un volumen con una clave adoptada fuera de ese prefijo.

### 5.3 `raise-capture-counter <stem> <counterAfter>` {#raise-capture-counter-stem-counterafter}

Para cada volumen cuyo mapa haya asignado números de captura fuera del equipo, aumenta el contador hasta el valor `volume.counterAfter` del mapa. Así la próxima captura usa el número siguiente:

```bash
pixi run python -m app.core.image_upload raise-capture-counter <stem> <counterAfter>
pixi run python -m app.core.image_upload raise-capture-counter <stem> <counterAfter> --apply
```

El contador nunca disminuye: el comando rechaza cualquier valor inferior al actual.

### 5.4 `mark-freed <stem>` {#mark-freed-stem}

Para cada volumen cuyos archivos hayas retirado de la tarjeta manualmente:

```bash
pixi run python -m app.core.image_upload mark-freed <stem>
pixi run python -m app.core.image_upload mark-freed <stem> --apply
```

El comando marca como liberado cada archivo ausente cuyo objeto verificado aparece con el mismo SHA1 en una lista nueva del bucket. No borra nada. Si el archivo está ausente y el bucket no permite comprobar su existencia, el comando lo incluye en `unaccounted` y no lo marca.

Ejecuta el comando solo con el almacenamiento del volumen montado en la raíz activa de proyectos. El comando considera ausente un archivo cuando no está en su ruta. Por eso interpreta como completamente ausente un volumen de una unidad externa que no está montada.

### 5.5 `backfill-preview-digests <stem>` {#backfill-preview-digests-stem}

Para cada volumen con archivos maestros RAW:

```bash
pixi run python -m app.core.image_upload backfill-preview-digests <stem>
pixi run python -m app.core.image_upload backfill-preview-digests <stem> --apply
```

El comando registra el sha256 de cada vista previa RAW capturada antes de que el registro de captura incluyera las vistas previas. Para ello, añade un registro `preview_digest` al archivo `metadata/manifest.jsonl` del volumen. Al liberar espacio, el backend rechaza una vista previa sin hash (`no_preview_digest`), así que ejecuta este comando antes de liberar espacio por primera vez. El comando calcula el hash a partir del archivo de la tarjeta: si retiraste una vista previa antes de registrar su hash, el comando la muestra como `missing` (o `freed`) y no puede completar ese registro.

---

## 6. Reiniciar y comprobar {#restart-and-check}

### 6.1 Reiniciar {#restart}

```bash
sudo systemctl restart captua
```

El backend ahora lee el tenant e inicia las dos tareas programadas. Desde la versión 0.3.0, estas tareas no envían nada hasta que el modo del equipo lo permita (6.2a). El backend ejecuta cada una por primera vez `CAPTUA_OFFSITE_BACKUP_DELAY` segundos después del inicio (300 de forma predeterminada), y de nuevo `CAPTUA_OFFSITE_BACKUP_INTERVAL` segundos después de que termine cada ejecución (1800 de forma predeterminada).

### 6.2 Retirar la suspensión {#remove-the-hold}

Como último paso, retira la suspensión que creaste en 4.0:

```bash
sudo rm /var/lib/captua/offsite-hold
```

El backend empieza a subir archivos en la siguiente ejecución programada, sin necesidad de reiniciarlo.

### 6.2a Fijar el modo del equipo (desde la versión 0.3.0) {#set-the-units-mode}

Este paso corresponde a la versión 0.3.0 y a las posteriores. La versión 0.2.0 no tiene modo del equipo.

Desde esa versión, cada equipo funciona en uno de tres modos: "Solo en el escáner", en el que nada sale del equipo; "Solo copia externa", en el que Captua copia las imágenes y el catálogo al bucket; y "Fisqua", que añade la conexión con Fisqua. El backend fija el modo una sola vez, en el primer arranque de esa versión, según lo que esté configurado en ese momento: "Fisqua" si la conexión con Fisqua está configurada, "Solo copia externa" si lo está la copia externa, y "Solo en el escáner" en cualquier otro caso. En esta guía, el arranque de la actualización (2.2) ocurre antes de que prepares la copia externa (paso 4). Por eso, en la mayoría de los equipos, el backend fija "Solo en el escáner", y el equipo sigue en ese modo después del reinicio de 6.1: el backend no sube nada ni envía nada a Fisqua. Si el `offsite.env` del equipo ya registra un destino remoto y un tenant (2.5), en ese arranque el backend fija "Solo copia externa", o "Fisqua" si la conexión con Fisqua está configurada; en ese caso, solo el archivo de suspensión (4.0) impide las cargas. El backend también fija "Solo en el escáner" en un equipo nuevo o en una tarjeta que arrancaste antes de preparar su copia externa.

Después de 6.2, abre **Configuración › Este equipo** con una cuenta de administrador (hasta 0.3.3, **Modo del equipo**) y elige "Solo copia externa" o "Fisqua". Captua rechaza el cambio, e indica qué falta, en cualquiera de estos casos:

- no está configurada la copia externa de las imágenes o la del catálogo (con su destinatario de age)
- solo para pasar a "Fisqua": no está configurada la conexión con Fisqua, existe el archivo de suspensión de cargas, Captua no logra comunicarse con Fisqua, o Fisqua no acepta el cambio

Antes de pasar a "Fisqua", Captua le comunica el cambio a Fisqua.

Captua guarda solo en el equipo todos los volúmenes creados en el modo "Solo en el escáner": no sube sus imágenes a la copia externa ni envía sus manifiestos a Fisqua. Cuando cambias el equipo de "Solo en el escáner" a otro modo y hay volúmenes de ese tipo, elige en **Volúmenes que Captua guarda solo en este equipo** entre **Incluirlos** y **Seguir guardándolos aquí**. Captua no cambia el modo hasta que elijas.

Con el modo ya fijado, la comprobación de 6.3 también exige que `mode_allows` e `images.mode_allows` tengan el valor `true` y, en un equipo con conexión con Fisqua, `fisqua.mode_allows` también.

### 6.3 Comprobar {#check}

- **El indicador de recepción de cada volumen.** En la página del volumen, la línea de copia externa muestra `Copia externa en curso: N de M archivos verificados, P pendientes` durante la carga, y `Copia externa completa: N de N archivos verificados` cuando el backend ha verificado todos los objetos. `N archivos requieren atención` indica que el backend rechazó objetos: el bucket contiene un archivo diferente en esa clave (`remote_differs`), o el sha256 del archivo no coincide con el de su registro de captura (`fixity`). El backend no vuelve a intentar la carga de un objeto rechazado. `GET /volumes/{id}/offsite` devuelve los mismos recuentos.
- **El estado de la copia externa del equipo.** La sección **Copia externa** de la página **Configuración** y el indicador de la página **Resumen** consultan `GET /system/catalogue-backup`. Desde el equipo:

  ```bash
  read -rs -p "Password: " PW; echo
  TOKEN=$(PW="$PW" python3 -c 'import json,os; print(json.dumps({"username": "<admin>", "password": os.environ["PW"]}))' \
    | curl -s -X POST http://localhost:8000/auth/login -H "Content-Type: application/json" -d @- \
    | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')
  unset PW
  curl -s http://localhost:8000/system/catalogue-backup -H "Authorization: Bearer $TOKEN"
  ```

  `read -rs` evita que la contraseña aparezca en la pantalla y en el historial del shell. El cuerpo de la solicitud pasa por una tubería, así que la contraseña nunca aparece en una línea de comandos.

  `held` tiene el valor `false`; `enabled` e `images.enabled` tienen el valor `true`; desde la versión 0.3.0, también `mode_allows` e `images.mode_allows` (6.2a); `images.misconfigured` tiene el valor `null`; el backend completa `last_verified_at` después de verificar la primera copia de la base de datos. Esta respuesta no indica si falta el destinatario de cifrado de esa copia o si es inválido: `enabled` conserva el valor `true` y `last_verified_at` no avanza, y cada ejecución escribe `catalogue_backup_failed` en el registro del sistema.

### 6.4 Liberar primero un solo volumen {#free-one-volume-first}

No liberes nada hasta que el backend haya verificado una copia del catálogo: `last_verified_at` en 6.3 debe tener un valor distinto de `null`. Después elige un volumen cuya línea de copia externa muestre `Copia externa completa`. Con una cuenta de administrador, ábrelo, elige **Espacio en la tarjeta** y luego **Liberar espacio en la tarjeta**. Captua primero solicita al backend la simulación (`GET /volumes/{id}/offsite/free`) y enumera en el cuadro de diálogo lo que liberaría y cada archivo que dejaría en la tarjeta, con el motivo. La simulación no modifica nada. Confirma con **Liberar espacio** solo cuando esa lista corresponda a lo que esperas.

Antes de retirar cualquier archivo, el backend vuelve a calcular el SHA1 de cada uno y después vuelve a listar el bucket, una vez por cada directorio de clave. El backend deja en la tarjeta cualquier archivo que falle una de las dos comprobaciones y lo incluye en la lista con un motivo. Las miniaturas permanecen, así que puedes seguir explorando el volumen. Un administrador puede recuperar un archivo liberado con **Restaurar en la tarjeta**; para ello necesita la clave de lectura de 4.1.

---


## 7. Si `update.sh` falla {#if-update.sh-fails}

### 7.1 Qué hace `update.sh` cuando ocurre un fallo {#what-update.sh-does-on-a-failure}

- **Antes de detener el servicio.** El script restaura el código del repositorio, los submódulos, la imagen del frontend y el entorno de pixi a la versión que todavía está en ejecución, y no reinicia el servicio. El script aún no ha modificado la base de datos.
- **Después de detener el servicio, antes de iniciar la versión nueva.** El script restaura el código y las revisiones fijadas de los submódulos, la imagen del frontend y el entorno de pixi. Si había empezado una migración, restaura la base de datos exclusivamente a partir de la copia que creó con el backend detenido. Después inicia la versión anterior y solo informa que está en funcionamiento cuando el backend responde en `/health`. Cuando ninguna rama remota contiene el commit nuevo, el script lo conserva en una rama local `failed-update/<timestamp>`.
- **Después de iniciar la versión nueva.** El script no restaura nada automáticamente: la versión nueva puede haber guardado datos. El script detiene `captua`, deja el equipo detenido con el código nuevo y la base de datos migrada, escribe el registro sin resolver y muestra el comando de reversión con la advertencia de que esa operación descarta todo lo escrito después de la copia.

Para reinstalar el entorno anterior de pixi, el equipo necesita acceso al registro de conda si la actualización cambió `pixi.lock`, salvo que la caché de pixi todavía contenga todos los paquetes. El script avisa cuando no puede reinstalarlo.

Después de una restauración, la rama local apunta al commit anterior y los submódulos tienen las revisiones fijadas por ese commit. En la instalación de 0.1.0-beta, esto deja `main` apuntando al commit que el equipo usaba antes. Antes de volver a intentarlo, haz que apunte otra vez a `origin/main` y selecciona las revisiones de los submódulos que fija ese commit, porque `update.sh --no-pull` no las sincroniza:

```bash
git -C /home/pi/dtk checkout -B main origin/main
git -C /home/pi/dtk submodule update --init --recursive
git -C /home/pi/dtk submodule status
```

Cada línea de `submodule status` debe empezar con un espacio. Después comprueba el árbol de trabajo como indica 2.1 antes de ejecutar otra vez el paso 2.2.

### 7.2 Una instalación fallida de 0.1.0-beta {#a-failed-0.1.0-install}

`update.sh` puede dejar un registro sin resolver (7.3) aunque el disco ya tenga el código anterior: cuando no pudo restaurar la base de datos, rechazó la restauración o solo restauró parte del código. Si el `update.sh` del disco es anterior al mecanismo de ese registro, como ocurre con la versión anterior a 0.1.0-beta, no rechazaría la ejecución. En ese caso, y solo en ese caso, el script muestra `DO NOT RUN scripts/update.sh ON THIS UNIT UNTIL THE ROLLBACK HAS SUCCEEDED`. Ejecuta únicamente el comando de reversión registrado, mediante `systemd-run` como indica 7.3.

### 7.3 El registro sin resolver {#the-unresolved-record}

Cuando una actualización no puede dejar el código y la base de datos en estados compatibles, `update.sh` escribe `/var/lib/captua/backups/unresolved-deployment` y crea el archivo indicador `/etc/captua/unresolved-deployment`. Un archivo de configuración complementaria de systemd, `/etc/systemd/system/captua.service.d/unresolved.conf`, establece `ConditionPathExists=!/etc/captua/unresolved-deployment` como condición de inicio de `captua`. Por eso systemd no inicia `captua` mientras exista el indicador, tanto al reiniciar el servicio como al reiniciar el equipo. `install-service.sh` instala esa configuración complementaria, y `update.sh` también la instala cada vez que escribe un registro.

Mientras exista el indicador, `sudo systemctl restart captua` termina con el código `0` y no inicia `captua`; `systemctl status captua` muestra la condición de inicio como incumplida.

Mientras exista el registro, `update.sh` rechaza la ejecución. Muestra el registro, su antigüedad y si `captua` ha arrancado después de que el script escribiera el registro, e indica cómo continuar.

```bash
sudo cat /var/lib/captua/backups/unresolved-deployment
```

| `kind` | Qué ocurrió | Qué debes hacer |
|---|---|---|
| `started-failed` | `update.sh` inició la versión nueva y después falló. El código corresponde a la versión nueva y la base de datos tiene las migraciones para ella. | Ejecuta el comando de reversión registrado, que devuelve el código y la base de datos a la versión anterior y descarta todo lo escrito después de la copia, o, cuando hayas corregido la causa, ejecuta `update.sh --resolve-forward` (7.4). En la primera instalación de 0.1.0-beta, una vez que el backend ha movido archivos a `<stem>/captures/`, la comprobación de raíces rechaza la reversión (8.0a); usa `--resolve-forward`. |
| `migrated-not-restored` | `update.sh` falló después del inicio de la migración y no restauró el código anterior, o solo restauró una parte. La base de datos puede tener una migración completa o parcial. | Ejecuta el comando de reversión registrado después de resolver lo que impidió restaurar el código; o usa `--resolve-forward` si el código corresponde exactamente al commit fallido y la base de datos está en la última revisión de migraciones de ese código. |
| `restore-failed` | El script eliminó la base de datos para restaurarla, y la carga de la copia falló o sufrió una interrupción. La base de datos puede estar vacía o parcialmente restaurada. Una reversión interrumpida después de eliminar la base de datos también escribe este tipo de registro. | Ejecuta únicamente el comando de reversión registrado. `--resolve-forward` rechaza este tipo. |
| `restore-refused` | `update.sh` falló después de la migración y rechazó la restauración antes de eliminar nada (había un backend en ejecución o el script no pudo instalar la protección de inicio). El código ya corresponde al commit anterior; la base de datos conserva el estado que dejó la migración. | Ejecuta únicamente el comando de reversión registrado. `--resolve-forward` rechaza este tipo. |

El registro indica el comando de reversión en su línea `rollback-command`, que empieza con `sudo`. Ejecútalo mediante `systemd-run`, igual que `update.sh`: omite el `sudo` inicial y añade `sudo systemd-run --unit=captua-rollback --collect` delante del resto. La reversión solo ignora SIGHUP a partir del paso de la base de datos, así que una desconexión de SSH puede interrumpirla antes. Por ejemplo:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /var/lib/captua/rollback-update.sh --project-root=/home/pi/captua --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
journalctl -u captua-rollback -f
```

Una reversión exitosa elimina el registro y el indicador. Si la reversión rechaza la ejecución porque el repositorio tiene archivos modificados, deja primero el árbol de trabajo sin modificaciones.

**Un indicador sin registro.** `update.sh` rechaza la ejecución y `captua` no arranca. Averigua qué versión tiene el código y si la base de datos corresponde a ella (consulta la salida de la ejecución fallida y `systemctl status captua`). Cuando ambos coincidan, elimina el indicador: `sudo rm /etc/captua/unresolved-deployment`.

### 7.4 `update.sh --resolve-forward [--no-start]`

Usa esta opción para conservar la versión que falló cuando hayas corregido la causa y prefieras conservar lo que guardó. Usa la reversión (paso 8) para volver a la versión anterior.

```bash
sudo systemd-run --unit=captua-deploy --collect /home/pi/captua/scripts/update.sh --resolve-forward
```

El script no cambia nada hasta que todas las comprobaciones den un resultado correcto:

- `HEAD` coincide exactamente con `failed-commit` del registro;
- ningún archivo versionado tiene modificaciones;
- cada submódulo tiene su revisión fijada, y los commits seleccionados de los submódulos y cualquier referencia en el área de preparación coinciden con las referencias gitlink que registra `HEAD`;
- `captua` y todos los procesos del backend están detenidos;
- con solo el contenedor de la base de datos en funcionamiento, `alembic_version` de la base de datos coincide con la última revisión de migraciones del código seleccionado del backend.

Después el script escribe el commit en `last-deployed-SHA`, elimina el registro y el indicador, inicia `captua`, espera la respuesta de `/health` y vuelve a iniciar el quiosco (2.6). Con `--no-start` registra la versión y deja el equipo detenido, para que después puedas instalar un commit corregido mediante una actualización habitual. Rechaza los tipos `restore-failed` y `restore-refused`, y rechaza la ejecución cuando no existe un registro.

---

## 8. Reversión {#rollback}

### 8.0 Antes de volver a una versión anterior {#before-you-roll-back}

Si existe `/var/lib/captua/backups/unresolved-deployment`, ejecuta el comando de reversión que indica el registro, mediante `systemd-run` como en 7.3: la reversión rechaza cualquier otro commit o copia mientras exista el registro. En caso contrario:

```bash
sudo ls -lt /var/lib/captua/backups/
sudo cat /var/lib/captua/backups/pre-update-SHA
journalctl -u captua-deploy | grep -A1 "Backing up the database with the backend stopped, to:"
```

El último comando muestra la copia que esta actualización creó con el backend detenido. Comprueba que figure en la lista y que `pre-update-SHA` indique el commit que contenía `last-deployed-SHA` en 1.1, o el que escribiste allí en ese paso. Indica esa copia en la línea de comandos en lugar de confiar en que la más reciente sea la correcta:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /home/pi/captua/scripts/rollback-update.sh --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
journalctl -u captua-rollback -f
```

Necesitas `--yes` por el mismo motivo que en 2.2: sin terminal, el script cancela la ejecución al pedir confirmación. Con `--yes` elimina y restaura la base de datos sin preguntar. La reversión toma el mismo bloqueo que `update.sh` (2.2).

Si una interrupción detiene la reversión a mitad del proceso, vuelve a ejecutarla desde la copia que conserva fuera del repositorio:

```bash
sudo systemd-run --unit=captua-rollback --collect \
    /var/lib/captua/rollback-update.sh --project-root=/home/pi/captua --yes /var/lib/captua/backups/pre-update-<YYYYmmdd-HHMMSS>.sql.gz
```

Desde 0.4.0, el script de reversión instala por sí mismo el entorno de pixi para el archivo de bloqueo restaurado, antes de iniciar `captua` (8.1); para cualquier paquete que no esté en la caché de pixi, esto necesita conexión a la red. Desde 0.5.0, si la reversión no puede restaurar la imagen del frontend registrada para la versión restaurada, compila la imagen a partir del código restaurado, y para eso necesita acceso al registro de npm (8.1). Con un script de reversión anterior a 0.4.0, en el primer inicio después de la reversión, `start.sh` ejecuta `pixi run start`, que puede reinstalar el entorno de pixi para el archivo de bloqueo restaurado; esto necesita conexión a la red.

### 8.0a La comprobación de raíces {#a-the-stem-guard}

Antes de cambiar nada, el script comprueba si el catálogo restaurado apuntaría a archivos ausentes:

- Lee todas las rutas de imágenes de la copia y busca cada archivo en el disco. Resuelve una ruta relativa a partir de `/home/pi/captua/backend`, igual que el backend. No cuenta un archivo maestro cuyo espacio ya liberaste gracias a la copia externa. Cualquier volumen con una imagen ausente está en riesgo.
- Consulta en la base de datos actual los volúmenes con raíz y solo cuenta aquellos cuyo directorio de raíz existe. Busca bajo el directorio raíz de proyectos que indica `/var/lib/captua/storage-override.json` y bajo el predeterminado (`PROJECTS_ROOT`, o `<CAPTUA_DATA_DIR>/projects`); resuelve un directorio relativo a partir de `/home/pi/captua/backend`, igual que el backend. Un volumen con un directorio de raíz que no figura en la copia está en riesgo: desaparecería del catálogo y sus archivos quedarían en el directorio.
- Si el script no puede leer las filas de imágenes o registros de la copia, incluye en la lista todos los volúmenes con un directorio de raíz, y el mensaje aclara que algunos pueden estar a salvo.

Si algún volumen está en riesgo, el script rechaza la ejecución sin cambiar nada y escribe la lista en `/var/lib/captua/backups/rollback-stems-at-risk`, que pertenece a root y tiene permisos 0600. El archivo empieza con líneas de encabezado `#` (la copia, si aceptaste la pérdida y cómo comprobó el script la copia), seguidas de una tabla separada por tabulaciones con las columnas `id`, `name`, `filename_stem`, `images_missing`, `images_total` y `example`. El mensaje empieza así:

```text
✗ Restoring this backup may cut volumes off from their files:
```

Y termina así:

```text
  Nothing has been changed. To roll back anyway, accepting this, run the
  same command again with --accept-lost-stems.
```

Con `--accept-lost-stems`, el script continúa, registra `accepted: yes` en la lista y añade `lost-stems-accepted:` con la ruta de la lista al registro que escribe antes de eliminar la base de datos.

El propio script inicia el contenedor de la base de datos si no está en funcionamiento. Rechaza la ejecución si ese inicio falla o si falla una consulta: `✗ Could not check the current database for volumes with a stem directory`. Restablece el acceso a la base de datos y vuelve a ejecutarlo: inicia `captua` o, si el indicador de actualización sin resolver impide iniciar `captua`, inicia solo el contenedor de la base de datos (`sudo docker compose -f /home/pi/captua/docker-compose.yml -f /home/pi/captua/docker-compose.pi.yml up -d db`). Hay tres estados que no causan rechazo: una base de datos inexistente, como la que deja una restauración interrumpida, no contiene ningún volumen; una base de datos sin tabla de volúmenes y sin versión de esquema (`alembic_version`) tampoco contiene ninguno; y un esquema anterior a las raíces no tiene directorios de raíz. En los tres casos, el script sigue comprobando las imágenes de la propia copia. Desde 0.5.0, el script busca la tabla de volúmenes con sus dos nombres: `volumes` desde 0.5.0 y `collections` en las versiones anteriores.

Desde 0.5.0, si la base de datos tiene versión de esquema, pero no tiene tabla `volumes` ni tabla `collections`, el script rechaza la ejecución sin cambiar nada:

```text
✗ The current database has a schema version (alembic_version) but neither
  a volumes nor a collections table, so this script cannot tell which
  volumes the restore would cut off from their files. The rollback is
  refused with nothing changed. Check the database by hand before running
  this again.
```

Un script de reversión anterior a 0.5.0 trata esa base de datos como si no tuviera tabla de volúmenes.

**La primera instalación de 0.1.0-beta.** Cuando 0.1.0-beta ya ha arrancado y ha movido archivos a `<stem>/captures/` (3.3 y, para volúmenes que ya tenían raíz, el inicio al final de `update.sh`), la copia anterior a la actualización indica las rutas antiguas de esos archivos. Una reversión a esa copia dejaría los volúmenes sin acceso a sus archivos, así que la comprobación rechaza la ejecución. Después de una actualización fallida con un registro de tipo `started-failed`, usa `update.sh --resolve-forward` (7.4) en lugar de una reversión. Un registro de tipo `migrated-not-restored` significa que la versión nueva nunca arrancó, así que no movió ningún archivo. Después de una actualización exitosa, instala una versión corregida mediante una actualización habitual.

Todavía no existe ningún comando para recuperar un volumen después de aceptar su pérdida. Tenemos previsto un comando `restore-stem` para después de 0.1.0-beta.

### 8.1 Qué restaura {#what-it-restores}

1. El script comprueba que el árbol de trabajo esté limpio, que los submódulos tengan sus revisiones fijadas y que el repositorio contenga el commit anterior a la actualización. Si alguna comprobación falla, termina sin detener el equipo. Conserva una copia de sí mismo en `/var/lib/captua/rollback-update.sh`.
2. Detiene `captua`.
3. Selecciona el commit de `/var/lib/captua/backups/pre-update-SHA` y sincroniza los submódulos con las revisiones fijadas por ese commit. Si no hay un commit registrado, deja el código tal como está.
4. Elimina la base de datos y restaura la copia `pre-update-*.sql.gz` más reciente o la que indicaste en la línea de comandos.
5. Desde 0.5.0, cierra todas las sesiones. Cada cuenta tiene un número de versión de sesión (`users.token_version`), y el backend rechaza una sesión cuyo número no sea el actual de la cuenta. La base de datos restaurada contiene los números de la copia, así que el backend podría volver a aceptar una sesión de antes de la reversión. El script sube ese número en todas las cuentas por encima de cualquier valor que pueda llevar una de esas sesiones, y por eso todas las personas tienen que volver a iniciar sesión. Una base de datos restaurada de una versión anterior a 0.3.1 no tiene ese número, y el script deja sus sesiones como están. En el resumen, el script informa de este paso con una de estas tres líneas:

   ```text
   Sign-in:   everyone has been signed out; every session from before the rollback is ended
   Sign-in:   everyone has been signed out, but sessions from before the rollback may still be valid (see above)
   Sign-in:   sessions NOT ended; sessions from before the rollback may still be valid (see above)
   ```

   La segunda indica que el script no pudo leer los números que tenía la base de datos antes de la restauración. Una sesión de antes de esta reversión solo sigue siendo válida si, en una reversión anterior en este equipo, el script le asignó a la cuenta el mismo número que le asigna esta reversión. Si en este equipo ya se hizo una reversión, ejecuta la instrucción SQL que aparece en la advertencia después de que el script termine la reversión. La tercera indica que la base de datos restaurada no tiene ese número o que el cambio falló. Si el cambio falló, el script imprime una advertencia antes del resumen: pide a cada persona que cierre sesión o ejecuta la instrucción SQL que aparece en la advertencia después de que el script termine la reversión.
6. Desde 0.5.0, elimina archivos creados para la base de datos que reemplazó. Con la base de datos restaurada, las próximas imágenes y los próximos volúmenes reciben los identificadores que ya se habían asignado después de la copia. Sin este paso, Captua mostraría en una imagen nueva la vista previa reducida de la imagen anterior que tuvo el mismo identificador, y ofrecería en un volumen nuevo la exportación del volumen anterior con el mismo identificador. El script vacía `<projects root>/.captua-full-size/`, que contiene archivos en tamaño completo descargados de la copia externa para imágenes de la base de datos reemplazada; se pueden volver a descargar. Elimina cada vista previa reducida, `<stem>/thumbnails/img<N>_1600.jpg`, cuyo `N` sea mayor que el último identificador de imagen de la base de datos restaurada, y cada exportación, `volume_<N>_*.zip` o `collection_<N>_*.zip`, cuyo `N` sea mayor que el último identificador de volumen de esa base de datos. Imprime:

   ```text
   ✓ Removed the full-size files fetched before the restore from <directory>.
   ✓ Removed <n> reduced preview(s) of images whose ids the restored database has not given yet (above <id>).
   ✓ Removed <n> export(s) of volumes whose ids the restored database has not given yet (above <id>).
   ```

   Si el script no puede leer uno de esos últimos identificadores, no elimina nada de ese tipo y lo indica. Si no puede leer un directorio raíz de proyectos, por ejemplo porque está desconectado el disco que indica `/var/lib/captua/storage-override.json`, nombra ese directorio y no elimina nada allí. Cuando vuelvas a tener acceso al directorio, elimina a mano las vistas previas reducidas que indica el mensaje. Si el script no puede eliminar un archivo, lo indica y sigue con la reversión.
7. Restaura la imagen del frontend registrada para la versión restaurada, si el registro la identifica y el equipo todavía la tiene. Desde 0.5.0, si no puede restaurarla y el script restauró el código, compila la imagen del frontend a partir del código restaurado, como hace `update.sh`. La compilación necesita acceso al registro de npm; si falla, el script deja la imagen como está.
8. Si el script restauró el código, ejecuta `pixi install --locked` para el `backend/pixi.lock` restaurado, como hace `update.sh`, salvo que el registro de la actualización muestre que el archivo de bloqueo restaurado es el mismo que instaló la actualización. Esto necesita conexión a la red para cualquier paquete que no esté en la caché de pixi. Un script de reversión de 0.4.x solo ejecuta la instalación si el registro muestra que los dos archivos de bloqueo son distintos.
9. Elimina el registro y el indicador de actualización sin resolver, inicia `captua`, vuelve a iniciar el quiosco y espera hasta 300 segundos a que el backend responda a `/health`. Después informa, componente por componente, si el entorno de pixi y la imagen del frontend corresponden a la versión restaurada.

En el resumen, para el entorno de pixi, el script escribe `corresponds to the restored version (installed again for the restored backend/pixi.lock)` después del paso 8, o `does NOT correspond: the install for the restored backend/pixi.lock failed; it needs the network when packages are missing from pixi's cache.`, seguido del comando que hay que ejecutar. Para el frontend escribe `corresponds to the restored version (the running frontend image is the one recorded when <commit> was deployed)` si restauró la imagen en el paso 7, y `corresponds to the restored version (built again from the restored code)` si la compiló. Si la compilación falla, la línea empieza por `UNKNOWN:`, contiene `the build from the restored code failed, and it needs the npm registry` y va seguida del comando que debes ejecutar cuando el equipo tenga acceso al registro de npm. Con un script de reversión anterior a 0.5.0, si no consta qué imagen del frontend servía la versión restaurada, para el frontend escribe `no record of which image was serving when <commit> was deployed; the image was left as it is.`. Desde 0.5.0, ese texto solo va después de `UNKNOWN:`, cuando además falló la compilación.

No modifica `/var/lib/captua/offsite.env`, la configuración de rclone ni el bucket, ni el nombre del equipo (2.6), `.env`, `/etc/hosts` o avahi. De los archivos que Captua guarda para sus volúmenes, solo elimina los que indica el paso 6, y solo desde 0.5.0; un script de reversión anterior a 0.5.0 no elimina ninguno. La reversión de 0.3.3 es la excepción: sí modifica `.env` y `offsite.env` (8.5).

**Aparta `offsite.env` antes de revertir a una versión anterior después del paso 4.** Los backends desde `ba1688e` (16 de octubre de 2026) hasta `2dda6ac` (24 de octubre de 2026), sin incluir este último, leen `offsite.env` pero no cifran la copia del catálogo, así que la suben en texto plano. Ninguna versión publicada tiene este problema (0.0.0-pre.3 es anterior a ese intervalo); sí lo tienen las revisiones del superproyecto en dev desde `60f05b1` (17 de octubre) hasta `f429ef7` (24 de octubre). Si vuelves a una versión de ese intervalo y dejas `offsite.env` en su lugar, el backend sube el catálogo en texto plano:

```bash
sudo mv /var/lib/captua/offsite.env /var/lib/captua/offsite.env.aside
```

### 8.2 Qué pierde {#what-it-loses}

Todo lo escrito en la base de datos después de la copia: capturas (sus archivos permanecen en la tarjeta, pero ninguna fila los referencia), raíces asignadas en el paso 3, claves registradas por `adopt-map` y `adopt` en el paso 5, aumentos del contador, cargas registradas en el paso 6 y el estado de los archivos liberados.

Nunca vuelvas a una versión anterior después de liberar un volumen. Los archivos liberados ya no están en la tarjeta, la base de datos restaurada los indica como presentes y ya no contiene los registros que permitirían a un administrador recuperarlos desde el bucket.

La base de datos restaurada tampoco contiene las fotos de la tarjeta de color tomadas después de la copia, y sus archivos siguen en la carpeta de calibración del volumen, `<stem>/calibration/` dentro del directorio raíz de proyectos. En un volumen en el que se tomó o se repitió un grupo de fotos de la tarjeta de color después de la copia, un archivo de esa carpeta puede no tener fila en la base de datos restaurada, o tener una fila creada para una foto anterior. Antes de 0.5.0, Captua numera el grupo siguiente a partir de la base de datos y puede reemplazar un archivo que ya está en el disco. La reversión no hace coincidir la carpeta con la base de datos: revisa la carpeta de calibración del volumen antes de tomar allí el grupo siguiente. Desde 0.5.0, el script de reversión lo advierte en sus últimas líneas y, si la versión restaurada es una versión publicada anterior a 0.5.0, indica cuál es.

### 8.3 Cuándo es seguro {#when-it-is-safe}

El momento más sencillo es antes del paso 3. Hasta entonces, el backend solo ha movido archivos de volúmenes que tenían raíz antes de la actualización; en un equipo donde ningún volumen tenía raíz, no ha movido nada.

No vuelvas a una versión anterior después del reinicio de 3.3. A partir de ese momento, los archivos de cada volumen al que asignaste una raíz están en `<stem>/` y las filas restauradas indican sus rutas antiguas. La versión anterior no puede encontrar los archivos trasladados y ningún proceso los devuelve a su lugar. La comprobación de raíces (8.0a) rechaza una reversión de ese tipo.

### 8.4 La próxima actualización {#the-next-update}

La reversión escribe el commit restaurado en `last-deployed-SHA` y mueve la rama local a ese commit. El `update.sh` del disco corresponde entonces a la versión restaurada, no a 0.1.0-beta, así que la próxima actualización repite la instalación de 0.1.0-beta:

1. 2.1: devuelve `main` a `origin/main` (`git -C /home/pi/dtk checkout -B main origin/main`), sincroniza los submódulos y comprueba el árbol de trabajo.
2. Si apartaste `offsite.env` (8.1), crea la suspensión y devuelve `offsite.env` a su lugar:

   ```bash
   sudo touch /var/lib/dtk/offsite-hold
   sudo mv /var/lib/dtk/offsite.env.aside /var/lib/dtk/offsite.env
   ```

   Deja `offsite.env` aparte solo mientras esté en ejecución el backend restaurado de una versión del intervalo que sube copias en texto plano.
3. 2.2, con `--no-pull`.
4. Repite los pasos 3 a 6: la reversión descartó todo lo escrito después de la copia (8.2).

Cuando vuelves a actualizar el equipo a 0.1.0-beta, el backend mueve archivos al arrancar:

- Para un volumen cuya raíz figura en la base de datos restaurada, el backend hace que una fila cuya ruta antigua ya no existe apunte al archivo del mismo nombre en `<stem>/captures/` si el sha256 del archivo coincide con la suma de comprobación registrada durante la captura. Informa de un archivo sin esa suma de comprobación como `missing`.
- La comprobación de raíces (8.0a) rechaza una reversión que dejaría un volumen sin acceso a sus archivos. Después de aceptar una reversión con `--accept-lost-stems`, el backend rechaza una nueva asignación de una raíz perdida mientras `<stem>/` contenga archivos que ninguna fila del volumen referencia. Todavía no existe ningún comando para recuperar un volumen después de aceptar su pérdida; tenemos previsto `restore-stem` para después de 0.1.0-beta.

---


### 8.5 Revertir 0.3.3 {#rolling-0.3.3-back}

Una reversión de 0.3.3 a 0.3.2 también restablece los nombres provisionales: al terminar, el servicio vuelve a llamarse `dtk` y las carpetas son `/home/pi/dtk` y `/var/lib/dtk`.

- **Necesita conexión a internet.** El script vuelve a instalar el entorno de 0.3.2 y, antes de hacer el primer cambio, comprueba que los servidores de paquetes respondan.
- **Solo sirve para una actualización que terminó.** Si la actualización a 0.3.3 quedó a medias, primero vuelve a ejecutarla para que termine (2.7).
- **Ejecuta** `/home/pi/captua/scripts/rollback-update.sh` como se indica en 8.0, con el nombre de la copia de la base de datos que está en `/var/lib/captua/backups/`.
- **Además de lo que enumera 8.1,** esta reversión devuelve a sus nombres `DTK_…` las variables de `.env` y `offsite.env`, y restablece el rol de la base de datos que tenía el equipo.
- **Si la reversión queda a medias,** vuelve a ejecutar la copia que el script conserva de sí mismo en la carpeta de datos, con el nombre que esa carpeta tenga en ese momento: `/var/lib/captua/rollback-update.sh` o `/var/lib/dtk/rollback-update.sh`. Al detenerse, el script imprime el comando exacto.
- **Lo que se pierde** es lo que enumera 8.2: las capturas hechas con 0.3.3 no están en el catálogo restaurado, aunque sus imágenes siguen en el equipo.

Después de la reversión, la siguiente actualización a 0.3.3 vuelve a cambiar los nombres desde el principio.

---

### 8.6 Revertir 0.5.0 {#rolling-0.5.0-back}

Una reversión de 0.5.0 a 0.4.x restaura la base de datos tal como está en la copia que hizo la actualización, con la tabla `collections` (2.8).

- **Ejecútala** como se indica en 8.0. El script de reversión de 0.5.0 lee tanto una copia hecha con 0.4.x, donde la tabla se llama `collections`, como una base de datos de 0.5.0, donde se llama `volumes`.
- **Todas las personas vuelven a iniciar sesión.** La reversión cierra todas las sesiones (8.1, paso 5). Después de la reversión, cierra y vuelve a abrir el navegador del equipo. Todas las personas tendrán que volver a iniciar sesión. En una página de 0.5.0 abierta en otro dispositivo, Captua no usa ninguna respuesta del backend de 0.4.x y pide recargar la página.
- **Una limitación.** Si haces dos reversiones y eliminas una cuenta entre una y otra, una sesión abierta con esa cuenta antes de que la eliminaras puede volver a ser válida después de la segunda reversión, hasta que venza, como máximo ocho horas después de su último uso. Solo puede volver a ser válida si haces la segunda reversión menos de ocho horas después de eliminar la cuenta. Pide a esa persona que cierre sesión.
- **Lo que queda en el equipo.** Una exportación hecha con 0.5.0 (`volume_<id>_<timestamp>.zip`) de un volumen que está en la copia se queda en el disco. Captua 0.4.x no la muestra en la lista; Captua 0.5.0 vuelve a mostrarla después de la siguiente actualización. La reversión elimina las exportaciones de los volúmenes que no están en la copia (8.1, paso 6).
- **Tarjetas de color.** En un volumen en el que se tomó o se repitió un grupo de fotos de la tarjeta de color después de la copia, revisa la carpeta de calibración del volumen antes de tomar allí el grupo siguiente: Captua 0.4.x numera el grupo siguiente a partir de la base de datos y puede reemplazar un archivo que ya está en el disco (8.2).
- **La próxima actualización** a 0.5.0 es una actualización habitual (2.2 o "Actualizaciones posteriores").

## 9. Fisqua {#fisqua}

### 9.1 Cuándo está activo el enlace {#when-the-link-is-on}

El backend envía a Fisqua el manifiesto de captura de cada volumen enviado a revisión y consulta a Fisqua el estado del volumen cuando la configuración cumple las tres condiciones siguientes:

- `CAPTUA_FISQUA_ENV` tiene el valor `production` o `staging`. Producción llama a `https://<tenant>.fisqua.org`; staging llama a `https://<tenant>.staging.fisqua.org`.
- `CAPTUA_FISQUA_TOKEN` contiene 64 caracteres hexadecimales en minúsculas.
- `CAPTUA_OFFSITE_TENANT` contiene un tenant válido.

De lo contrario, el backend no envía nada y, al arrancar, escribe en el registro `INFO app.core.fisqua_outbox: Fisqua is not configured; no status poll started`.

El backend solo envía manifiestos cuando `CAPTUA_OFFSITE_REMOTE` también tiene un valor definido: el ciclo de envío forma parte de la tarea programada de carga de imágenes, que el backend solo inicia si tiene un destino remoto y un tenant válido. Con tenant pero sin destino remoto, el backend pone manifiestos en cola y nunca los envía.

Desde la versión 0.3.0, el enlace solo funciona mientras el equipo está en modo "Fisqua" (6.2a). En cualquier otro modo, el backend no envía nada a Fisqua ni le consulta el estado de los volúmenes.

El backend lee esta configuración al arrancar. Durante una actualización, define los valores antes del paso 6 y el reinicio de 6.1 los aplica; fuera de una actualización, aplica cualquier cambio con `sudo systemctl restart captua`. Todas las llamadas usan HTTPS y el token del equipo. El backend nunca escribe el token en los registros, lo almacena ni lo devuelve; en el equipo, `offsite.env` lo contiene, y el archivo de claves también lo contiene hasta que lo elimines.

El número de versión está en el archivo `VERSION` de la raíz del repositorio. El backend lo envía en cada manifiesto como `systemVersion`: `<release>` cuando el repositorio tiene seleccionado el commit con la etiqueta `<release>`; en cualquier otro caso, `<release>+g<first 12 characters of the backend commit>`. El backend lee la etiqueta de los archivos de Git del superproyecto sin ejecutar git: si solo puede encontrar una etiqueta dentro de un archivo pack, o en `packed-refs` sin la línea que resuelve por completo el destino de la etiqueta, considera que no hay etiqueta y la versión incluye `+g…` incluso en el commit etiquetado (compruébalo en un equipo de pruebas).

### 9.2 Preparar la configuración {#provisioning}

Añade el token al archivo de claves de 4.1 e indica el entorno en 4.2:

```text
FISQUA_TOKEN=<64 lowercase hexadecimal characters>
```

```bash
sudo CAPTUA_OFFSITE_KEY_FILE=/root/captua-offsite-key \
    /home/pi/captua/scripts/provision-rclone.sh \
    --tenant <tenant> \
    --dump-recipient <age-recipient> \
    --fisqua-env production
```

- En un equipo que ya configuraste en 4.2, el archivo de claves puede contener solo la línea `FISQUA_TOKEN`, porque allí eliminaste el original. El script conserva entonces el destino remoto registrado y su credencial, y vuelve a escribir `offsite.env` con el token y el entorno.
- El script lee el token exclusivamente del archivo de claves, rechaza cualquier token que no tenga 64 caracteres hexadecimales en minúsculas sin mostrarlo y lo rechaza cuando no indicas un tenant o un entorno y tampoco hay uno registrado.
- Escribe `CAPTUA_FISQUA_TOKEN` y `CAPTUA_FISQUA_ENV` en `offsite.env`. Conserva ambos valores en las ejecuciones posteriores en las que no los indiques. Si cambias cualquiera de los dos, aplica el cambio y muestra una nota.
- Con `--advisory`, como lo ejecuta `update.sh`, el script no toma el token.
- El script no hace ninguna llamada a Fisqua. El backend detecta un token incorrecto en la primera llamada: Fisqua responde `401` y el backend detiene los envíos y las consultas de estado (9.4). El backend solo hace su primera llamada a Fisqua cuando ha verificado por completo la copia externa del primer volumen enviado a revisión. Por eso un token incorrecto puede pasar inadvertido durante horas o días después de preparar la configuración.

El backend lee `offsite.env` al arrancar. Durante una actualización, ejecuta el script antes del paso 6 y el reinicio de 6.1 aplica los cambios. Fuera de una actualización, reinicia captua. Elimina el archivo de claves después de ejecutar el script:

```bash
sudo rm /root/captua-offsite-key
```

Fuera de una actualización, reinicia también captua:

```bash
sudo systemctl restart captua
```

### 9.3 Qué ocurre cuando envías un volumen a revisión {#what-a-handover-does}

Cuando una persona operadora envía un volumen a revisión, el backend pone en cola su manifiesto de captura en la misma transacción y después activa la tarea programada de carga de imágenes. Así el backend inicia una carga de inmediato, en lugar de esperar a que termine el intervalo. Después de cada ejecución de carga de imágenes, el backend ejecuta un ciclo de envío:

1. El backend mantiene en cola el manifiesto hasta completar la recepción del volumen: todos los objetos del volumen deben estar verificados en el bucket.
2. Después construye el manifiesto con un identificador fijo y lo envía en ese mismo ciclo.
3. A partir de la respuesta de Fisqua, marca el manifiesto como entregado o rechazado. Tras un fallo transitorio, el siguiente intento queda programado para después de `CAPTUA_FISQUA_RETRY_BASE` segundos (300). La espera duplica su duración con cada fallo posterior, hasta un máximo de `CAPTUA_FISQUA_RETRY_MAX` (6 horas), y nunca termina antes del momento que indique `Retry-After` de Fisqua. El backend envía el manifiesto en el primer ciclo de envío posterior a ese momento. Ejecuta un ciclo de envío después de cada ejecución de carga de imágenes, y ejecuta estas cargas cada `CAPTUA_OFFSITE_BACKUP_INTERVAL` (30 minutos de forma predeterminada), o de inmediato cuando un envío a revisión activa la tarea programada. El backend sigue reintentando sin límite de intentos.

El backend rechaza de inmediato, sin enviarlo, un volumen cuyo código de referencia registrado no coincida con su raíz, con el problema `reference_code_differs`. Si el componente que construye el manifiesto rechaza un volumen, el backend lo rechaza con los problemas que indica ese componente. Al retirar un volumen de revisión, el backend retira sus manifiestos aún no enviados y no envía nada a Fisqua. Un nuevo envío a revisión reemplaza los manifiestos del volumen que aún no ha enviado. Mientras exista la suspensión (4.0), el backend no construye ni envía ningún manifiesto.

En una prueba, con el límite predeterminado de `750k` (4.5), el backend empezó la carga 2 segundos después del envío a revisión, verificó los 12 objetos del volumen en 5 minutos y 43 segundos, y envió el manifiesto 0,08 segundos después de la última verificación. Después de retirar el volumen de revisión y enviarlo de nuevo, Fisqua registró el manifiesto nuevo en menos de 3 segundos.

El backend consulta por primera vez a Fisqua el estado de sus volúmenes `CAPTUA_OFFSITE_BACKUP_DELAY` segundos (300) después del inicio y después cada diez minutos (`CAPTUA_FISQUA_POLL_INTERVAL`, 600). Consulta un volumen mientras Fisqua no haya indicado un estado final para su manifiesto enviado más reciente y mientras Fisqua ofrezca un conjunto de decisiones del volumen que el backend aún no haya leído (9.5). Los estados finales son `published`, `refused` y `superseded`.

### 9.4 La página del volumen {#the-volume-page}

En la barra superior de la vista del volumen, debajo de la línea de copia externa, una línea muestra la entrega a Fisqua del manifiesto más reciente del volumen que no tenga un reemplazo posterior ni haya sido retirado. Cuando hay más información (una detención por configuración, un incidente, problemas, notas o envíos anteriores), puedes seleccionar la línea para abrir un panel. Los textos de la línea son los siguientes:

| Texto | Significado |
|---|---|
| `Todavía no se ha enviado a Fisqua` | El backend no tiene ningún manifiesto en cola para el volumen, o todos tienen reemplazos posteriores o han sido retirados. |
| `Captua lo enviará a Fisqua cuando la copia externa esté completa` | El manifiesto está en cola; el volumen todavía no tiene recepción completa. |
| `Captua está enviando el manifiesto de captura a Fisqua` | El manifiesto está construido y espera el siguiente ciclo de envío (`ready`), o el backend lo está enviando (`sending`). Durante una detención por configuración debida a `token`, `not_found` o `redirect`, la línea conserva este texto y el panel muestra la advertencia. |
| `Captua no pudo enviar el manifiesto de captura a Fisqua; lo intentará de nuevo <cuándo>` | Ocurrió un fallo transitorio; el backend vuelve a intentar el envío. |
| `No se envió a Fisqua: Captua no puede generar el manifiesto de captura` | El equipo rechazó el manifiesto; la lista indica los problemas. |
| `Fisqua rechazó el manifiesto de captura` | Fisqua rechazó el manifiesto e indicó sus problemas. |
| `Enviado a Fisqua; a la espera de que Fisqua informe el estado` | El manifiesto está entregado; todavía no hay un estado. |

La lista `Envíos anteriores (<n>)` del panel muestra los otros manifiestos del volumen con los mismos textos. Dos textos solo aparecen allí: `No se envió: el volumen se volvió a enviar a revisión y el nuevo envío lo reemplazó` para un manifiesto con un reemplazo posterior y `No se envió: el volumen se retiró de revisión` para uno retirado.

Cuando Fisqua responde, la línea muestra su estado, desde `Fisqua recibió el volumen` hasta `Publicado en Fisqua`, o `Fisqua todavía no tiene registro de este volumen` (normalmente el manifiesto no llegó; el backend sigue consultando). El panel enumera los problemas y las notas de Fisqua, y antepone `Mensaje de Fisqua: ` al texto de Fisqua. Captua redacta por su cuenta los textos de cuatro reglas: `unlisted-object` y `missing-object` (cuando Fisqua identifica el objeto), `bad-request` y `payload-too-large`. `Fisqua no encontró en la copia externa algunos archivos que Captua ya había verificado allí. Avisa al administrador: tiene que revisar la copia externa y averiguar qué pasó con ellos. Abajo aparece la lista de los archivos que faltan.` indica un incidente: comprueba en el bucket las claves enumeradas.

**Detenciones por configuración.** El backend detiene los envíos y las consultas de estado de todo el equipo cuando Fisqua responde `401` o `403` (motivo `token`), `404` (`not_found`) o cualquier redirección (`redirect`). Un `404` con la regla `no-decisions` al leer decisiones no causa una detención (9.5). El backend también detiene estas operaciones ante un `400` cuyos problemas indiquen que Fisqua no puede leer los manifiestos que escribe este software (reglas `version`, `envelope` o `shape`, motivo `version`); el rechazo de ese manifiesto es definitivo. El registro muestra:

```text
ERROR app.core.fisqua_outbox: Fisqua answered HTTP <status> (<reason>) for this unit's configuration (fingerprint <8 hex>); sending and polling stop until CAPTUA_FISQUA_ENV, CAPTUA_FISQUA_BASE_URL or CAPTUA_FISQUA_TOKEN is changed
```

Para el motivo `version`, el backend escribe en cambio esta línea; `<seconds>` es `CAPTUA_FISQUA_RETRY_MAX` (21600 de forma predeterminada):

```text
ERROR app.core.fisqua_outbox: Fisqua answered HTTP 400 (version) for this unit's manifests (fingerprint <8 hex>); sending and polling stop until the software is updated, or until a retest every <seconds> s finds that Fisqua reads its manifests
```

La página del volumen y la página **Configuración** indican el motivo. Para una detención por token muestran `Fisqua no acepta el token configurado en este equipo, así que Captua dejó de enviarle volúmenes y de consultar en qué estado están. Avisa al administrador: tiene que corregir CAPTUA_FISQUA_TOKEN y reiniciar Captua.` Para el motivo `version` muestran `Fisqua no puede leer los manifiestos de captura de esta versión de Captua, así que Captua dejó de enviarle volúmenes y de consultar en qué estado están. Avisa al administrador: tiene que actualizar Captua, o pedir que actualicen Fisqua.`

El backend conserva la detención en `/var/lib/captua/fisqua-config-error.json`, incluso después de reiniciar. La elimina cuando cambia el entorno, el tenant (a través de la URL base que construye a partir de él, salvo que `CAPTUA_FISQUA_BASE_URL` tenga un valor definido), `CAPTUA_FISQUA_BASE_URL`, el token o el código instalado; entonces el registro muestra `INFO app.core.fisqua_outbox: The Fisqua configuration was changed since Fisqua refused it; sending resumes`. El backend lee `offsite.env` al arrancar: durante una actualización, el reinicio de 6.1 aplica cualquier cambio de ese archivo; fuera de una actualización, aplícalo con `sudo systemctl restart captua`. Una actualización que cambie el commit del backend o la versión publicada también elimina una detención por token; si el token sigue siendo incorrecto, la siguiente llamada del backend vuelve a detener estas operaciones en el equipo. El backend también elimina una detención por versión después de una prueba de compatibilidad cuyo manifiesto Fisqua pueda leer (más abajo).

**La detención por versión.** Mientras dure, el backend no construye ningún manifiesto salvo el que envía una prueba de compatibilidad (más abajo). El backend vuelve a poner en espera de construcción los manifiestos que ya había construido, pero no había enviado cuando llegó el rechazo, para construirlos de nuevo con identificadores nuevos. Por eso su línea muestra `Captua lo enviará a Fisqua cuando la copia externa esté completa`. Para esta detención, el código instalado consiste en el commit del backend y la versión que indica `VERSION`: una actualización que cambie cualquiera de los dos elimina la detención, y una que no cambie ninguno la conserva. Cuando el backend no puede leer su commit, elimina la detención en cada reinicio. Un cambio de entorno, tenant, URL base o token también la elimina, al igual que una prueba de compatibilidad cuyo manifiesto Fisqua pueda leer (más abajo). Cuando desaparece la detención, el backend vuelve a enviar a revisión cada volumen cuyo manifiesto más reciente tenga un rechazo por versión, con un identificador de manifiesto nuevo, siempre que ninguno de sus registros esté en estado `captured`, y escribe `INFO app.core.fisqua_outbox: Volume <id> handed to Fisqua again under a new manifest id after a version refusal`.

**La prueba de compatibilidad.** Mientras dure una detención por versión, el backend envía un manifiesto cada `CAPTUA_FISQUA_RETRY_MAX` segundos (21600, seis horas), contados desde el momento en que registró la detención o desde la última prueba, el que sea posterior. Envía la primera prueba seis horas después de registrar la detención. Envía la prueba en el primer ciclo de envío posterior a ese momento y ejecuta un ciclo de envío después de cada ejecución de carga de imágenes (9.3). La prueba necesita un volumen enviado a revisión y con recepción completa de la copia externa: el backend toma, del más antiguo al más reciente, un manifiesto pendiente de construcción o construido pero nunca enviado, o un volumen cuyo manifiesto más reciente tenga un rechazo por versión y ninguno de cuyos registros esté en estado `captured`; en este último caso, vuelve a enviarlo a revisión con un identificador de manifiesto nuevo. Si no hay un volumen así o no quedan llamadas en el límite por minuto, el backend no envía nada y vuelve a intentarlo en el siguiente ciclo de envío. La acción posterior del backend depende de la respuesta de Fisqua:

- Fisqua acepta el manifiesto o lo rechaza por su contenido en lugar de su versión: el backend elimina la detención. En el mismo ciclo vuelve a enviar a revisión cada volumen cuyo manifiesto más reciente tenga un rechazo por versión, y después construye y envía los manifiestos pendientes, dentro del límite por ciclo.
- Fisqua vuelve a rechazarlo por versión: el backend registra de nuevo la detención con la hora de este rechazo, así que la próxima prueba corresponde a un intervalo después.
- El envío tiene un fallo transitorio: la detención continúa. El backend envía el mismo manifiesto con el mismo identificador en la siguiente prueba, nunca antes del momento que indique `Retry-After` de Fisqua.
- Fisqua responde con un error de configuración (`token`, `not_found` o `redirect`): esa detención reemplaza la detención por versión. El backend no hace pruebas para ella; la conserva hasta que cambie la configuración o el código instalado (más arriba).

Cuando Fisqua admita los manifiestos que escribe este software, el backend reanuda los envíos en un plazo de seis horas más la espera hasta el siguiente ciclo de envío, sin que tengas que intervenir en el equipo, siempre que exista algún volumen enviado a revisión y con recepción completa de la copia externa y ninguno de sus registros esté en estado `captured`. De lo contrario, conserva la detención hasta que exista un volumen así, o hasta que una actualización o un cambio de configuración la elimine. El backend no hace ninguna prueba mientras exista la suspensión de cargas remotas (4.0). No necesitas eliminar `/var/lib/captua/fisqua-config-error.json` manualmente. Cuando una actualización o un cambio de configuración elimina la detención, el backend vuelve a construir, con el código nuevo y con identificadores de manifiesto nuevos, los manifiestos que construyeron las pruebas y que nunca llegaron a enviar, y el manifiesto de la última prueba cuando el backend perdió su respuesta o su envío falló.

La tarjeta **Copia externa** de la página **Configuración** tiene una sección **Fisqua** con el entorno, el último envío y la última consulta de estado. `GET /system/catalogue-backup` devuelve lo mismo dentro de `fisqua`: `configured`, `token_invalid`, `environment`, `config_error`, `held`, `last_send` y `last_poll`.


### 9.5 Las decisiones de Fisqua {#fisquas-decisions}

Cuando Fisqua ha decidido sobre los registros de un volumen, la consulta de estado lee y aplica las decisiones, exclusivamente para el envío a revisión actual del volumen:

- Un registro aprobado pasa a `approved`; un registro rechazado pasa a `rejected`, con el motivo y la nota de Fisqua. En ambos casos, el backend registra como revisor `Fisqua: <decidedBy>`, o `Fisqua` cuando Fisqua no identifica a nadie. La decisión de Fisqua reemplaza cualquier decisión local.
- El conjunto de decisiones de Fisqua reemplaza la corrección de rotación de cada imagen actual de los registros a los que se aplica: si el conjunto no indica una corrección para una imagen, esa imagen pierde cualquier corrección local. El backend no modifica ningún archivo.
- El backend omite los casos siguientes y los informa, sin cambiar nada en el registro afectado: un registro que no pertenece al volumen, un registro en estado `captured` (alguien retiró el volumen de revisión o repitió la captura del registro), un registro cuyas imágenes actuales no coinciden con las que enumeraba el manifiesto objeto de la decisión (`images_changed`), una decisión que no sea de aprobación ni de rechazo (`invalid_decision`), y un rechazo que Captua no admitiría si se hiciera en el equipo (`note_too_long`, un motivo que no figure en la lista, `other` sin nota).
- El backend no aplica los conjuntos de decisiones de manifiestos anteriores, y deja pendiente un conjunto mientras Fisqua no haya recibido un envío a revisión más reciente del volumen.
- Cuando el estado de Fisqua indica que hay un conjunto de decisiones, pero Fisqua responde con `404` y la regla `no-decisions` cuando el backend lo lee, el backend no aplica nada, escribe `INFO app.core.fisqua_outbox: Fisqua has no decisions to give for volume <id> yet; read again at the next poll` y vuelve a leer el conjunto en la siguiente consulta de estado. El enlace sigue activo. Cualquier otro `404` causa una detención por configuración (9.4).

Desde la versión 0.3.0, el backend también aplica estas decisiones:

- Un registro excluido, es decir, uno que según Fisqua no es una página del volumen, pasa a `excluded`, y el backend registra el revisor de la misma forma: el backend no registra ningún rechazo y no cambia ninguna imagen. El backend omite una exclusión que traiga un motivo o rotaciones.
- Una decisión `missing_page`, con `side` igual a `left` o `right`, marca que a un registro capturado con dos cámaras le falta esa página; si el registro tiene una imagen actual de ese lado, esa imagen deja de ser la actual. Un registro en revisión o aprobado vuelve a `captured`, y el backend vuelve a abrir un registro cerrado. El backend omite un registro capturado con una sola cámara (`missing_page_single_record`).
- Un conjunto también puede traer solicitudes de tipo `missing_opening`: por cada una, el backend añade pares de páginas vacíos después del registro que indica la solicitud (uno, o el número que indica `count`, de 1 a 50). El backend omite una solicitud que ya aplicó.
- El backend vuelve a enviar el volumen a revisión cuando se cumplen estas condiciones: al aplicar el conjunto, marcó una página faltante o añadió un par de páginas vacío; el volumen ya se había enviado a revisión; y ningún registro está pendiente de recaptura ni en estado `captured`, salvo los que todavía tienen una página faltante sin resolver.
- Las correcciones de rotación solo se aplican a registros aprobados o rechazados, y `invalid_decision` cubre cualquier decisión distinta de `approved`, `rejected`, `excluded` o `missing_page`.

### 9.6 Las líneas del registro {#the-journal-lines}

El backend escribe una línea por cada ejecución que haya realizado alguna acción, con el formato `<LEVEL> <logger>: <message>`:

```text
INFO app.core.image_upload: Image upload run done: uploaded=<n> already_present=<n> unverified=<n> refused=<n> conflicts=<n> skipped=<n>
INFO app.core.fisqua_outbox: Fisqua outbox pass done: promoted=<n> not_exportable=<n> delivered=<n> refused=<n> failed=<n> waiting=<n>
INFO app.core.fisqua_outbox: Fisqua accepted manifest <manifest id> of volume <id>: <state>
INFO app.core.fisqua_outbox: Fisqua status poll done: asked=<n> calls=<n> answered=<n> changed=<n> recovered=<n> decisions_fetched=<n> decisions_applied=<n> decisions_stale=<n>
INFO app.core.fisqua_decisions: Fisqua decisions <id> applied to volume <id>: approved=<n> rejected=<n> unchanged=<n> skipped=<n> rotations=<n> rotations_skipped=<n>
INFO app.core.fisqua_outbox: Fisqua has no decisions to give for volume <id> yet; read again at the next poll
```

Desde la versión 0.3.0, la línea de las decisiones incluye más recuentos:

```text
INFO app.core.fisqua_decisions: Fisqua decisions <id> applied to volume <id>: approved=<n> rejected=<n> excluded=<n> unchanged=<n> skipped=<n> rotations=<n> rotations_skipped=<n> missing_pages=<n> placeholders=<n> requests_skipped=<n> reopened=<n>
```

Durante una detención por versión (9.4), el backend escribe una línea cuando envía cada prueba de compatibilidad y otra para su resultado; `<seconds>` es `CAPTUA_FISQUA_RETRY_MAX`:

```text
INFO app.core.fisqua_outbox: Fisqua version stop retest: sending manifest <manifest id> of volume <id>
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> accepted; the stop is cleared and sending resumes
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> refused for its content, not its version; the stop is cleared and sending resumes
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> refused again for version; the stop holds and the next retest is in <seconds> s
INFO app.core.fisqua_outbox: Fisqua version stop retest: sending manifest <manifest id> failed; the stop holds and the next retest is in <seconds> s
INFO app.core.fisqua_outbox: Fisqua version stop retest: manifest <manifest id> was answered with a configuration error (<reason>); that stop replaces the version stop
INFO app.core.fisqua_outbox: Fisqua retest manifest of outbox row <row id> is built again under the updated software
```

Antes de la línea de una prueba que Fisqua vuelve a rechazar por versión, el backend también escribe `Fisqua refused manifest <id> of volume <id>` y la línea `ERROR` de la detención por versión (9.4); antes de la línea de una prueba fallida, escribe `Sending manifest <id> of volume <id> to Fisqua failed (attempt <n>): <error>`. Después de un envío fallido, la siguiente prueba espera hasta el momento que indique `Retry-After` de Fisqua si es posterior a `<seconds>`. El backend escribe la última línea en el primer ciclo de envío posterior a que una actualización o un cambio de configuración haya eliminado la detención, para el manifiesto de la última prueba cuando el backend perdió su respuesta o su envío falló.

La línea de aceptación termina con `no state given` cuando la respuesta de Fisqua no indica ningún estado.

La palabra que sigue a `run`, `pass` o `poll` indica cómo terminó la ejecución. Los niveles son los siguientes:

- El backend registra una ejecución de carga de imágenes con nivel `WARNING` cuando rechazó un objeto o terminó en `aborted` o `failed`; conserva el nivel `INFO` para `done`, `stopped` y `held`.
- Registra un ciclo de envío con nivel `WARNING` cuando rechazó un manifiesto o falló su envío, o cuando terminó en `error` o `config_error`; conserva el nivel `INFO` para `done`, `stopped` y `rate_limited`. Un ciclo que encuentra una detención ya registrada no escribe una línea de resumen, salvo que una prueba lleve al backend a eliminar una detención por versión durante ese ciclo; el backend escribe las líneas propias de la prueba.
- Registra una consulta de estado con nivel `WARNING` cuando terminó en `error`, o en `cooling_down` después de un `Retry-After` al leer decisiones; conserva el nivel `INFO` para `done` y `rate_limited`. Una consulta que encuentra un error de configuración, o un `Retry-After` al leer el estado, no escribe una línea de resumen.

Los fallos tienen sus propias líneas: `Sending manifest <id> of volume <id> to Fisqua failed (attempt <n>): <error>`, `Fisqua refused manifest <id> of volume <id>`, `Fisqua manifest <id> for volume <id> is not exportable: <rules>`, `Asking Fisqua for the status of <n> volume(s) failed: <error>`, `Reading Fisqua's decisions for volume <id> failed: <error>`.

### 9.7 Cuando no llega nada a Fisqua {#when-nothing-arrives-in-fisqua}

1. `GET /system/catalogue-backup` (6.3): `fisqua.configured` debe tener el valor `true` y, desde la versión 0.3.0, también `fisqua.mode_allows` (6.2a). Si `token_invalid` tiene el valor `true`, el token no contiene 64 caracteres hexadecimales en minúsculas. Si `configured` tiene el valor `false` y `token_invalid` tiene el valor `false`, comprueba que `offsite.env` contenga `CAPTUA_FISQUA_TOKEN` (el comando de 4.3 lo muestra como `(not shown)`), y comprueba allí `CAPTUA_FISQUA_ENV` y `CAPTUA_OFFSITE_TENANT`. Durante una actualización, introduce cualquier cambio antes del paso 6 y el reinicio de 6.1 lo aplica; fuera de una actualización, reinicia captua con `sudo systemctl restart captua`. Si `config_error` tiene un valor, consulta las detenciones por configuración de 9.4. Para el motivo `version`, el backend hace una prueba de compatibilidad cada seis horas sin que tengas que intervenir en el equipo, siempre que exista algún volumen enviado a revisión y con recepción completa de la copia externa y ninguno de sus registros esté en estado `captured`; de lo contrario, conserva la detención hasta que exista un volumen así, o hasta que una actualización o un cambio de configuración la elimine. El backend no hace ninguna prueba mientras exista la suspensión. `config_error.at` es la hora en que el backend registró la detención por última vez; una prueba que Fisqua rechaza por versión renueva esa hora. `config_error.retest_at` es la hora de la última prueba cuyo envío falló (`null` en cualquier otro caso). Ambas horas corresponden a UTC y aparecen sin desplazamiento horario. La siguiente prueba corresponde a seis horas después de la más reciente de las dos. Si `held` tiene el valor `true` y ya terminaste el paso 5, retira la suspensión (6.2); durante una actualización, déjala.
2. La línea del volumen en 9.4. `Captua lo enviará a Fisqua cuando la copia externa esté completa` indica que la carga aún no ha verificado todos los objetos: lee la línea de copia externa del volumen y las líneas `Image upload run`.
3. El registro: `journalctl -u captua --since "1 hour ago" | grep -E "Fisqua|Image upload run"`.
4. El backend vuelve a consultar cada diez minutos un volumen entregado para el que la línea muestra `Fisqua todavía no tiene registro de este volumen`, y no reenvía nada por su cuenta. Para enviarlo de nuevo, retira el volumen de revisión y vuelve a enviarlo a revisión: el backend pone en cola un manifiesto nuevo con un identificador nuevo y lo envía cuando el volumen tiene recepción completa. El backend solo pone en cola un manifiesto nuevo mientras algunos registros del volumen estén en revisión; al retirar el volumen de revisión, devuelve únicamente esos registros al estado `captured`, y no pone nada en cola para un envío a revisión que no tenga ningún registro en estado `captured`.

## 10. Comprobaciones después de una actualización {#checks-after-an-update}

Ejecuta estas comprobaciones en un equipo de pruebas después de cada actualización y en un equipo en uso después de actualizarlo:

```bash
curl -s http://localhost:8000/health
sudo cat /var/lib/captua/backups/last-deployed-SHA
git -C /home/pi/captua rev-parse HEAD
cat /home/pi/captua/VERSION
git -C /home/pi/captua submodule status
sudo ls /var/lib/captua/backups/unresolved-deployment /etc/captua/unresolved-deployment
systemctl cat captua | grep ConditionPathExists
sudo /home/pi/captua/scripts/check-stack-health.sh
journalctl -u captua --since "15 min ago" | grep -E "Volume layout:|Cannot start|Traceback|offsite uploads are on hold|Fisqua"
hostname
getent hosts captua.local digitool.local
grep -E '^(HOST_IP|CORS_ORIGINS)=' /home/pi/captua/.env
systemctl is-enabled captua-mdns-alias; systemctl is-active captua-mdns-alias
sudo cat /etc/captua/hostname-switch
```

- `/health` responde `{"status":"ok"}`.
- `VERSION` indica la versión instalada. `last-deployed-SHA` y `HEAD` indican el mismo commit, y cada línea de `submodule status` empieza con un espacio (en su revisión fijada).
- No existe ninguno de los dos archivos de actualización sin resolver (`ls` informa de que ambos están ausentes).
- La salida incluye `ConditionPathExists=!/etc/captua/unresolved-deployment` de la configuración complementaria.
- `check-stack-health.sh` informa de que la base de datos funciona correctamente y el puerto 5432 escucha en el equipo, en cualquier dirección, y de que el frontend y nginx están en ejecución.
- El registro no contiene `Cannot start` ni `Traceback`; interpreta cualquier línea `Volume layout:` como indica 3.4. `offsite uploads are on hold` aparece en cada ejecución mientras exista la suspensión.
- `GET /system/catalogue-backup` (6.3) indica para `held` el valor esperado según el punto del procedimiento y, en un equipo con el enlace, `fisqua.configured` tiene el valor `true` y no hay `config_error`. Desde la versión 0.3.0, una vez fijado el modo (6.2a), `mode_allows`, `images.mode_allows` y, en un equipo con el enlace, `fisqua.mode_allows` tienen el valor `true`.
- En un equipo con el enlace, el registro no contiene ninguna línea `Fisqua answered HTTP` desde el reinicio. La línea `Fisqua accepted manifest` (9.6) solo aparece después de que un volumen enviado a revisión tenga recepción completa de su copia externa; una línea `Fisqua outbox pass` también puede informar de un volumen rechazado por no ser exportable. Ninguna de las dos aparece mientras exista la suspensión.
- En un volumen enviado a revisión después de la actualización, la línea de Fisqua debajo de la línea de copia externa muestra `Enviado a Fisqua; a la espera de que Fisqua informe el estado` o un estado de Fisqua (9.4).
- En un equipo cuyo nombre cambió desde `digitool`: `hostname` imprime `captua`; `getent` imprime una dirección para ambos nombres; `HOST_IP=captua.local` y `CORS_ORIGINS` incluye `http://captua.local` y `http://digitool.local`; `captua-mdns-alias` tiene los estados `enabled` y `active`; `/etc/captua/hostname-switch` contiene `state=done`. Desde otra computadora de la misma red, `http://captua.local`, `http://digitool.local` y la dirección IP del equipo permiten abrir la aplicación e iniciar sesión. En un equipo que conservó su nombre, el registro de la actualización indica el motivo (2.6).

---

## Un equipo nuevo {#a-new-unit}

1. Prepara la tarjeta con `sudo ./scripts/setup.sh`, que asigna el nombre `captua` (`sudo CAPTUA_HOSTNAME=captua-2 ./scripts/setup.sh` para un segundo equipo en un mismo lugar), y después con `sudo ./scripts/install-service.sh`, que también instala la configuración complementaria para las actualizaciones sin resolver (consulta [Preparación y distribución de tarjetas SD](/guia/instalacion/tarjetas-sd/)).
2. Escribe el archivo de claves y ejecuta `provision-rclone.sh` con `--tenant` y `--dump-recipient` como indica el paso 4. Para un equipo con el enlace a Fisqua, añade `--fisqua-env` y una línea `FISQUA_TOKEN` en el archivo de claves (9.2). Desde 0.4.0, en un equipo sin el enlace a Fisqua, un administrador puede escribir en cambio la configuración de la copia externa en **Configuración › Copia externa** (4.6).
3. Inicia o reinicia `captua` y comprueba el resultado como indica 6.3. Desde la versión 0.3.0, si encendiste el equipo antes del paso 2, fija primero su modo (6.2a).

Debes asignar la raíz a un volumen nuevo al crearlo, así que el paso 3 no corresponde. Como el bucket no contiene nada anterior al equipo, el paso 5 tampoco corresponde.
