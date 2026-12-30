---
title: "Configuración de cámaras CHDK"
url: /guia/camaras/chdk/
translationKey: docs-cameras-chdk
docs_section: cameras
source: docs/users/setting-up-chdk-cams.qmd
---

## Qué es CHDK {#what-chdk-is}

[CHDK](https://chdk.fandom.com/wiki/CHDK) es un firmware que permite controlar una cámara compacta Canon por USB. En este equipo, el backend CHDK del equipo controla dos cámaras Canon A2500 mediante PTP/USB y la biblioteca `pychdk`.

CHDK no sustituye el firmware de la cámara. La cámara lo carga desde una tarjeta SD preparada para ello: la tarjeta contiene los archivos de arranque de CHDK, y la herramienta modifica su sector de arranque para que la cámara la reconozca como arrancable. Si insertas una tarjeta corriente, sin preparar, la cámara inicia su firmware habitual y no carga CHDK.

## Qué necesitas {#what-you-need}

- **Dos cámaras Canon A2500.** Captua se ha usado con cámaras A2500 que tienen el firmware 1.00A y CHDK 1.5.1. La herramienta de preparación de tarjetas (`tools/flash_chdk.py`) instala una versión posterior, CHDK 1.6.1-6315, que todavía no se ha probado con Captua. Desde diciembre de 2026, el archivo de esa versión ya no se puede descargar, así que con la herramienta solo puedes preparar tarjetas en un Mac que ya tenga una copia de ese archivo. La herramienta sirve solo para la A2500 con firmware 1.00A: no es un instalador general de CHDK para otros modelos Canon.
- **Dos tarjetas SD**, una por cámara, preparadas según las instrucciones de esta guía.
- **Un Mac** con una copia del repositorio [`pychdk`](https://github.com/UCSB-AMPLab/pychdk) en la etiqueta `v0.1.4`, para preparar las tarjetas. Esa es la versión que usa el backend, fijada en `backend/requirements.txt` y `backend/pixi.toml`. El repositorio de Captua no incluye `pychdk`. Instalarlo como paquete de Python, como hace el backend, tampoco incluye la herramienta de preparación: esta solo está en `tools/` dentro del repositorio y no forma parte del paquete. `tools/flash_chdk.py` solo funciona en macOS; usa `diskutil` del Mac para formatear y escribir la tarjeta.
- **Un cable USB** por cámara para conectarla al equipo.

## Indicarle a Captua qué cámaras tiene el equipo {#selecting-the-chdk-backend}

Esta página corresponde a Captua 0.1.0-beta y a las versiones siguientes. Un equipo con una versión anterior no tiene ni el código del backend CHDK ni la dependencia `pychdk`.

Desde Captua 0.3.0, el tipo de cámara no se fija en un archivo. Cada vez que se inicia, Captua decide qué tipo de cámara usar, en este orden:

1. el tipo que un administrador eligió en **Configuración › Cámaras**;
2. el valor de `CAMERA_BACKEND` en el archivo `.env` de la raíz del proyecto, si el archivo lo define con un tipo de cámara que Captua reconoce;
3. el tipo de las cámaras conectadas en ese momento, si todas son del mismo tipo;
4. el tipo que Captua usó la última vez que se inició.

Para usar cámaras CHDK, conéctalas e inicia sesión como administrador. Abre **Configuración › Cámaras** y, en "Tipo de cámara", elige "Cámaras Canon A2500 (CHDK)". También puedes elegir "Según las cámaras conectadas": así, en cada inicio, Captua usa el tipo de las cámaras que estén conectadas en ese momento. Si Captua pregunta "¿Reiniciar Captua?", presiona "Reiniciar Captua"; nadie podrá capturar durante alrededor de un minuto.

Si `.env` todavía tiene una línea `CAMERA_BACKEND` para otro tipo de cámara y nadie ha elegido un tipo en Configuración, Captua usa el valor del archivo. Elige el tipo en Configuración o borra esa línea.

Desde Captua 0.4.0, si `CAMERA_BACKEND` indica un tipo de cámara que Captua no reconoce, Captua ignora ese valor y decide como si la línea no existiera (pasos 3 y 4). Además, anota el valor en su registro y muestra un aviso en la pantalla de captura, en **Configuración › Cámaras**, en **Configuración › Diagnóstico** y en **Resumen**: "La configuración de instalación del equipo indica un tipo de cámara que Captua no reconoce ("<valor>"). Captua no usó ese valor y eligió el tipo de cámara de la misma manera que cuando no se indica ninguno." Un administrador ve el enlace "Elige el tipo de cámara en Configuración"; las demás personas ven "Avisa al administrador." Corrige o borra esa línea en `.env`. Antes de la versión 0.4.0, con un valor así Captua no arrancaba.

En un equipo con la versión 0.1.0-beta o la 0.2.0 de Captua, asegúrate de que el archivo `.env` incluya `CAMERA_BACKEND=chdk` y reinicia el servicio con `sudo systemctl restart dtk`.

## Preparar una tarjeta SD {#preparing-an-sd-card}

Prepara las tarjetas en un Mac con `tools/flash_chdk.py`, desde una copia del propio repositorio `pychdk`. La herramienta no está en el repositorio de Captua ni en la instalación de la dependencia de Python que usa el backend:

```bash
git clone https://github.com/UCSB-AMPLab/pychdk.git
cd pychdk
git checkout v0.1.4
python3 tools/flash_chdk.py
```

{{< callout type="warning" appearance="simple" >}}
Preparar una tarjeta **borra su contenido**. Antes de borrar nada, la herramienta pide confirmación y nombra el disco: "This will ERASE /dev/diskN (name, sizeGB) and everything on it. Continue? [y/N]". Revisa ese nombre antes de responder `y`. La herramienta muestra todos los discos extraíbles físicos, no solo las tarjetas SD, así que en la lista puede aparecer una unidad USB externa. Si desconectas antes los demás dispositivos de almacenamiento extraíble, la tarjeta queda como única opción.
{{< /callout >}}

La herramienta descarga la versión de CHDK y conserva una copia en caché, formatea la tarjeta, extrae en ella los archivos de arranque de CHDK y modifica el sector de arranque para que la cámara pueda arrancar desde la tarjeta. Después pregunta qué páginas fotografiará esa cámara: impares, pares, o si prefieres omitir la elección. Guarda la respuesta en la tarjeta. Al terminar, **bloquea la tarjeta** con el interruptor de protección contra escritura del borde antes de insertarla en la cámara.

Si vuelves a preparar una tarjeta que ya tenía una cámara asignada, la herramienta conserva la paridad y el identificador que tenía, aunque omitas la pregunta. Más abajo explicamos por qué importa.

## Paridad de las páginas, no posición en la mesa {#page-parity-not-a-side-of-the-table}

{{< callout type="important" appearance="simple" >}}
La tarjeta indica qué **páginas** fotografía la cámara, ODD (impares) o EVEN (pares), y no a qué lado de la mesa está la cámara. Son dos cosas distintas: normalmente EVEN corresponde al índice de cámara 0 y ODD al índice 1. El control para intercambiar las cámaras en la interfaz determina cuál ve la persona operadora a su izquierda; la tarjeta no decide eso. Un libro que lees de derecha a izquierda usa las mismas dos tarjetas: solo cambia la opción de intercambio de la interfaz.
{{< /callout >}}

Por tanto, una tarjeta corresponde a "la cámara que fotografía páginas pares" o a "la cámara que fotografía páginas impares", y no a "la cámara izquierda" o "la cámara derecha".

Una cámara con paridad en su tarjeta conserva el índice de esa paridad mientras ninguna otra cámara conectada declare la misma. Si dos cámaras comparten paridad, solo la primera que el backend encuentra en el bus conserva ese índice, y el backend bloquea la captura de ambas hasta que resuelvas el conflicto.

Una cámara sin paridad no tiene un índice propio: recibe el menor índice que ninguna paridad haya reservado. Cuando conectas otra cámara, el backend puede asignarle un índice distinto a la primera aunque funcione bien. Por eso conviene asignar las dos paridades antes de empezar.

Cuando dos cámaras comparten paridad, el backend bloquea ambas para captura. La primera que encuentra en el bus conserva el índice de esa paridad; la otra recibe el menor índice que ninguna paridad esté usando, aunque no corresponda a su tarjeta. No puede capturar desde allí y el backend no archiva imágenes bajo ese índice. El backend solo le asigna esa posición para que puedas dirigirle la reparación que explicamos más abajo. Un conflicto de identificadores sin conflicto de paridad no cambia ningún índice: solo bloquea la captura. Lee la paridad y el identificador reales de cada cámara en la lista de dispositivos, en lugar de deducirlos del índice.

## El identificador de la cámara {#the-cameras-identity}

Algunas de estas cámaras no proporcionan un número de serie USB, así que el equipo no siempre puede distinguir dos cámaras conectadas solo por la conexión USB. Para resolverlo, el archivo de la tarjeta que guarda la paridad también puede guardar un identificador corto: una cadena hexadecimal de 12 caracteres. La primera vez que asignas una paridad, se crea ese identificador: si la asignas en el banco de trabajo, lo crea `tools/flash_chdk.py`; si la asignas desde el equipo, lo crea Captua, como explicamos más abajo. El equipo usa este identificador para reconocer cada cámara después de desconectarla y volver a conectarla, y para recordar su configuración.

Cuando vuelves a preparar una tarjeta, la herramienta conserva el identificador en lugar de reemplazarlo. Por eso el equipo conserva la configuración registrada de la cámara después de volver a grabar la tarjeta.

## Conectar las cámaras {#connecting-the-cameras}

Conecta las dos cámaras al equipo por USB y enciéndelas.

{{< callout type="warning" appearance="simple" >}}
Si Captua no puede capturar con una cámara conectada (por ejemplo, porque las dos cámaras tienen la misma paridad), en **Resumen** la marca con "No se puede capturar" y te pide que presiones "Revisar cámaras" para ver el motivo.
{{< /callout >}}

Un administrador también puede consultar, con autenticación, la lista de dispositivos: `GET /cameras/devices`, la misma llamada que explicamos en "Asignar la paridad de una cámara". Cada cámara conectada debe aparecer con su modelo, su paridad (`odd` o `even`) y sin errores. Una cámara sin número de serie USB ni identificador propio muestra un error que indica que debes asignarle una paridad antes de capturar. Esto ocurre con estas cámaras compactas antes de la primera asignación. Asignar la paridad también crea su identificador.

Si acabas de volver a grabar una tarjeta o de cambiar una paridad manualmente, solicita otra búsqueda con `POST /cameras/rescan`, en lugar de usar el resultado de una consulta anterior. Esa búsqueda vuelve a leer la tarjeta de cada cámara conectada. Para solicitarla necesitas una sesión con el rol **Administrador** u **Operario**; para consultar la lista de dispositivos basta con cualquier sesión.

## Qué configura Captua en cada cámara {#what-captua-sets-on-each-camera}

Cada vez que Captua abre una cámara, la pone en modo ALT y en modo de disparo. Después:

1. desbloquea el enfoque, si la cámara lo tenía bloqueado;
2. lleva el zoom a la posición guardada para esa cámara, si hay una;
3. restablece el enfoque guardado para esa cámara, si se guardó con esa misma posición del zoom (si no hay un enfoque guardado, la cámara enfoca antes de cada foto);
4. ajusta el reloj de la cámara a la hora del equipo, si la diferencia es de más de 5 segundos;
5. pone la cámara en el modo P, desactiva el filtro ND (de densidad neutra) y el flash, y elige la calidad JPEG más alta y el tamaño de imagen más grande, 4608 × 3456 píxeles;
6. fija el balance de blancos y el ISO que un administrador haya elegido en "Exposición", en **Configuración › Cámaras**.

Después de fijar los ajustes de los pasos 5 y 6, Captua los lee en la cámara para comprobarlos. Si la cámara no acepta un ajuste, o si Captua lee un valor distinto del que fijó, Captua anota ese ajuste en el registro del backend y sigue capturando con el valor que tenga la cámara. Si es un ajuste del paso 5, Captua lo incluye también en `settings_unconfirmed`, en la lista de dispositivos (`GET /cameras/devices`).

### Exposición {#exposure}

Para estas cámaras, Captua ofrece dos listas en la sección "Exposición" de **Configuración › Cámaras**: "Balance de blancos" e "ISO". Solo los administradores ven esa sección. Captua muestra los nombres de los valores en inglés:

- **"Balance de blancos"**: "Auto" (automático), "Daylight" (luz de día), "Cloudy" (nublado), "Tungsten" (tungsteno), "Fluorescent" (fluorescente) y "Fluorescent H" (fluorescente H).
- **"ISO"**: "Auto", "100", "200", "400", "800" y "1600".

Las dos listas tienen también "Lo decide la cámara": con esa opción, Captua no cambia el valor. Captua solo puede llenar las listas después de abrir las cámaras; hasta entonces muestra "Captua todavía no ha leído las opciones de las cámaras. Abre la pantalla de captura y vuelve aquí."

Cuando presionas "Guardar", Captua fija los valores de inmediato en todas las cámaras abiertas, los lee en ellas para comprobarlos y muestra "Exposición guardada. Captua fijó estos valores en las cámaras que están abiertas." En las cámaras que no estén abiertas, Captua fija los valores cuando las abre. Debajo de las listas, Captua muestra cada cámara abierta con los valores que leyó en ella, y nombra los que no pudo fijar: "Captua no pudo fijar estos valores: …".

## Asignar la paridad de una cámara {#assigning-a-cameras-parity}

### Desde la pantalla de captura {#assigning-from-the-capture-screen}

Desde Captua 0.4.0, un administrador puede asignarle a una cámara su identificador desde la pantalla de captura. Si una cámara no tiene identificador, o si tiene el mismo que otra cámara conectada y no tiene número de serie USB, Captua muestra "Captua no puede identificar una de las cámaras" y no deja capturar a nadie.

Si iniciaste sesión como administrador, ves el botón "Asignarle un identificador a la cámara". Presiónalo. Captua escribe una paridad y un identificador en la tarjeta de esa cámara, vuelve a leer las cámaras y luego te pregunta qué página fotografía cada una. La paridad la elige Captua: la que ya está en la tarjeta, si ninguna otra cámara conectada la tiene; si no, par, y si no, impar. Quien no sea administrador ve "Avisa al administrador: tiene que configurar esta cámara para que Captua la pueda identificar. Mientras tanto, nadie puede capturar en este equipo."

- Si Captua no encuentra ninguna cámara a la que pueda asignarle un identificador, muestra "Captua no puede asignarle un identificador a la cámara desde esta pantalla." y los motivos posibles. Revisa que solo estén conectadas las dos cámaras del equipo y presiona "Reconectar cámaras".
- Si otra cámara conectada ya tiene ese identificador o esa página, Captua muestra "Captua no pudo escribir el identificador porque otra cámara ya tiene ese identificador o ya está asignada a la misma página. Presiona "Reconectar cámaras" y vuelve a intentarlo."
- Si Captua no puede escribir el identificador por cualquier otro motivo, muestra "Captua no pudo escribir el identificador en la tarjeta de la cámara. Revisa que la cámara esté encendida y conectada, y vuelve a intentarlo."

### Desde la API {#assigning-from-the-api}

Para elegir tú la paridad, por ejemplo para intercambiar las paridades de dos cámaras o para reparar una tarjeta clonada (consulta "Solución de problemas"), usa la API del equipo. Solo un administrador puede hacerlo.

{{< callout type="warning" appearance="simple" >}}
Iniciar sesión en la interfaz web habitual no autoriza esta operación. Si el navegador ya tiene una sesión en la interfaz web con la misma dirección, por ejemplo el navegador del equipo en `http://localhost`, el explorador interactivo de la API admite consultas de lectura con esa sesión, pero rechaza todos los cambios, incluida la asignación de paridad, con un error 403 y `"Missing X-Requested-With header"`, hasta que inicies sesión dentro del explorador como explicamos a continuación. Tampoco puedes acceder al explorador desde un portátil conectado únicamente a la red local del lugar: el puerto 8000 solo admite conexiones desde el propio equipo o mediante Tailscale. La API sí está disponible desde la red local a través de la ruta `/api/` de la interfaz, pero allí, igual que en el puerto 8000, la ruta de paridad solo acepta solicitudes de un administrador.
{{< /callout >}}

1. **Abre el explorador de la API**, en una dirección distinta de la interfaz habitual:
   - En el propio equipo: `http://localhost:8000/docs`.
   - Desde otro equipo mediante Tailscale: usa el nombre o la IP de Tailscale del equipo Captua, el puerto 8000 y la ruta `/docs`. No uses `localhost`: en una computadora remota, ese nombre apunta a esa computadora, no al equipo Captua. Ejemplo: `http://<nombre-o-IP-de-Tailscale-del-equipo>:8000/docs`.
2. **Inicia sesión como administrador dentro del explorador.** Completa todos los pasos. Si omites alguno, el equipo rechaza la asignación del paso 4 con 401 y `"Not authenticated"` si el navegador no tiene sesión, o con 403 y `"Missing X-Requested-With header"` si ya tiene una sesión, ya sea de la interfaz web o del inicio de sesión de este paso. Iniciar sesión aquí también reemplaza la sesión de la interfaz web en ese navegador, que queda abierta como administrador. Al terminar, presiona **Salir**.
   - Despliega `POST /auth/login`, presiona **Try it out**, introduce las credenciales del administrador y presiona **Execute**.
   - Copia el valor `access_token` del cuerpo de la respuesta.
   - Presiona el botón verde **Authorize**, cerca de la parte superior de la página, para abrir el cuadro de diálogo.
   - Pega el token en el campo y presiona **Authorize dentro del cuadro de diálogo** para enviarlo. Pegar el token no basta: debes presionar ese segundo botón para aplicarlo. Cierra el cuadro cuando confirme la autorización.
3. **Consulta la lista actual de dispositivos** con `GET /cameras/devices` e identifica la cámara que quieres cambiar mediante `index`, `hardware_id` y `location`, que incluye el puerto USB (por ejemplo, `USB usb:001,004`).
4. **Envía la asignación** a `POST /cameras/side/<camera index>`, con un cuerpo JSON de `{"side": "odd"}` o `{"side": "even"}`. Reemplaza `<camera index>` por el índice actual de la cámara.
5. **Vuelve a leer la respuesta:** contiene una lista completa de dispositivos tras una nueva búsqueda, no una sola fila actualizada. La cámara que acabas de cambiar suele pasar al otro índice. Identifica de nuevo todas las cámaras en esa lista antes de enviar otra asignación. No supongas que una cámara conserva el índice de hace un momento.

Esta operación vuelve a escribir la paridad y el identificador en la tarjeta de la cámara. El backend conserva el identificador que ya tenía la cámara. Crea uno nuevo en dos casos: si la cámara no tenía ninguno, o si no tiene número de serie USB y su tarjeta tiene el mismo identificador que otra cámara conectada.

El equipo no asigna a una cámara una paridad que otra cámara **conectada en ese momento** ya tenga. Por eso dos cámaras conectadas no pueden intercambiar paridades directamente: cualquier paridad que intentes asignar a una ya pertenece a la otra, y el equipo rechaza la solicitud. Ningún orden de esas solicitudes resuelve el problema. Para intercambiar las paridades:

1. Desconecta una de las dos cámaras.
2. Solicita otra búsqueda para que el equipo deje de contar la cámara desconectada.
3. Asigna la nueva paridad a la cámara que sigue conectada.
4. Vuelve a conectar la otra cámara, solicita otra búsqueda y asígnale la paridad que debe tener.

El equipo actualiza las dos tarjetas y deja una cámara para páginas impares y la otra para páginas pares.

## Solución de problemas {#troubleshooting}

{{< callout type="note" appearance="simple" >}}
Sigue este orden. La lista de cámaras puede mostrar los mismos síntomas para causas distintas, y empezar por la causa equivocada te hará perder tiempo.
{{< /callout >}}

**No aparece ninguna de las dos cámaras**

Confirma que configuraste el backend CHDK y que reiniciaste el servicio después del cambio. Un equipo configurado con `picamera2` no puede detectar estas cámaras USB: solo busca el sensor conectado a la Pi por cable plano. Con gPhoto2 no puedes sacar la misma conclusión, porque usa un protocolo general de fotografía por USB. Que aparezcan cámaras, o que no aparezca ninguna, no basta para identificar el backend. Comprueba qué tipo de cámara usa Captua: en **Configuración › Cámaras** debe estar elegido "Cámaras Canon A2500 (CHDK)" o, si nadie ha elegido un tipo allí, el archivo `.env` no debe indicar otro tipo de cámara. Si `.env` no indica ninguno, Captua usa el tipo de las cámaras que estén conectadas cuando se inicia.

**No aparece una cámara concreta y estás seguro de que preparaste bien su tarjeta**

Confirma que la cámara haya cargado CHDK. Una tarjeta sin preparar o mal preparada no impide que la cámara aparezca por USB; la cámara responde como una compacta Canon corriente, no como una cámara CHDK. El equipo no la reconocerá como CHDK en ninguno de esos casos. Revisa la tarjeta.

**Sigue sin aparecer y no encuentras la causa**

Consulta el registro del backend en `/var/log/captua/capture_service.log`. El backend omite de la lista las cámaras que no puede usar, sin mostrar allí la causa; el registro es el único lugar que la indica. El backend usa un mismo mensaje para todos los fallos al abrir una cámara. Lee el texto exacto:

- **No pudo abrirla y el mensaje indica un problema de permisos** (`access denied` o similar): revisa la regla udev, como explicamos más abajo.
- **No pudo abrirla y el mensaje indica que el dispositivo está ocupado o que otro proceso ya lo ha reservado:** revisa el proceso que tiene abierta la cámara, como explicamos más abajo.
- **No pudo abrirla y el mensaje indica otra cosa:** suele tratarse de un tiempo de espera agotado. El registro solo confirma el fallo al abrirla, no su causa. Que la cámara aún esté terminando de arrancar es una hipótesis, no un diagnóstico. Espera un momento y solicita otra búsqueda; un segundo intento puede funcionar. No interpretes el mensaje como un problema de permisos o de dispositivo ocupado si no dice eso. Si vuelve a fallar, anota el mensaje exacto y considera la causa pendiente de diagnóstico, en lugar de seguir suponiendo que basta con esperar.
- **Abrió la cámara, pero falló un paso posterior, normalmente la lectura de la tarjeta:** revisa la tarjeta o la conexión, no los permisos. Vuelve a insertar la tarjeta, comprueba que esté bloqueada y que no tenga daños, o prueba otra tarjeta o cable.

**El registro indica un problema de permisos al abrir la cámara y ya comprobaste la tarjeta y el backend**

Revisa la regla udev. Ejecuta `lsusb`: debe mostrar una línea `"Canon, Inc."` por cámara, igual que con gPhoto2. Si `lsusb` la detecta, la conexión física funciona y el problema es de permisos. No vuelvas a ejecutar todo el script de instalación: en un equipo sin conexión útil a la red, ese script detiene los servicios y luego intenta descargar y compilar componentes que necesitan red, aunque el problema solo afecte a las cámaras. Desde la raíz de la copia del proyecto (`/home/pi/captua`), ejecuta `sudo ./scripts/provision-chdk-usb.sh`. El script instala libusb (un equipo ya instalado ya la tiene) y la regla udev, añade el usuario del equipo al grupo y no toca nada más. Puedes ejecutarlo varias veces sin riesgo. Luego reinicia el backend con `sudo systemctl restart captua`. Al reiniciar el servicio, el backend usa la pertenencia actualizada del usuario del equipo a los grupos; no necesitas reiniciar todo el equipo.

**El registro indica que la cámara está ocupada o reservada**

Reiniciar el backend solo ayuda si el propio backend conserva una reserva de una ejecución anterior que no liberó la cámara correctamente. En ese caso, reiniciar `captua` la libera. Si otro proceso tiene la cámara, reiniciar `captua` no lo soluciona: ese proceso conserva la reserva y puede volver a tomar la cámara cuando la reconectes. Busca el proceso que la tiene abierta, por ejemplo comprobando los procesos activos o cuál tiene abierto el nodo del dispositivo, y detén ese proceso concreto.

**La cámara no aparece y `lsusb` tampoco la detecta**

Revisa el cable USB, la conexión y la alimentación de la cámara. El problema no es del software.

**Las dos cámaras rechazan la captura y una o ambas indican un conflicto**

Consulta tanto la paridad como el identificador de cada cámara en la lista de dispositivos. No supongas que el mensaje de error describe el único problema. La lista informa primero del conflicto de identificadores, incluso si la cámara también comparte paridad. Sin embargo, una solicitud de asignación comprueba primero la paridad y rechaza una paridad compartida antes de examinar el identificador. Resuelve primero el conflicto de paridad, aunque el mensaje no lo mencione.

**Paridad compartida, sin identificador compartido**

Asigna a una cámara la paridad que la otra no tiene.

**Paridad e identificador compartidos**

Es habitual tras clonar una tarjeta completa, porque la copia lleva la misma paridad y el mismo identificador. Si intentas asignar a una cámara la paridad que ya tiene, el equipo rechaza la solicitud por el conflicto de paridad antes de comprobar el identificador. Asigna a cualquiera de las dos la paridad contraria, que está libre. Así resuelves el conflicto de paridad y, si ninguna cámara proporciona un número de serie USB, el equipo crea también un identificador nuevo para esa cámara en la misma llamada. Esto resuelve ambos conflictos a la vez.

**Identificador compartido, sin paridad compartida**

Las cámaras tienen paridades distintas o ninguna tiene paridad. La solución depende del origen del identificador:

- **Ninguna cámara tiene número de serie USB:** basta con volver a asignar una paridad a una de ellas para que el equipo cree un identificador nuevo. Si ya tiene paridad, vuelve a asignarle la misma; no necesitas cambiar qué páginas fotografía. Si ninguna tiene paridad, como ocurre al clonar una tarjeta antes de asignarla por primera vez, elige la paridad que quieras para esa cámara. Cualquiera de las dos solicitudes funcionará porque ninguna cámara tiene todavía una paridad reservada.
- **Una cámara tiene número de serie USB y la tarjeta de la otra contiene ese mismo valor:** solo puedes reparar así la cámara cuyo identificador procede de la tarjeta. Al asignarle una paridad, la misma que tenía o una libre si no tenía ninguna, el equipo crea un identificador nuevo. La reasignación no puede reparar la cámara identificada por su número de serie USB: escribir en la tarjeta no cambia el número que proporciona la cámara.
- **Ambas cámaras proporcionan el mismo número de serie USB:** reasignar la paridad no resuelve el problema, porque escribir en una tarjeta no cambia un número de serie USB. Debes retirar una de las dos cámaras del equipo.

El mensaje de error de cada cámara indica a cuáles corresponden estas reparaciones. Sigue esa indicación y comprueba también el otro campo: el error visible puede no describir todos los problemas.
