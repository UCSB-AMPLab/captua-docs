---
title: "Configuración de cámaras compatibles con gphoto2"
url: "/guia/camaras/gphoto2/"
translationKey: "docs-cameras-gphoto2"
docs_section: "cameras"
source: "docs/users/setting-up-gphoto2-cams.qmd"
---

{{< callout type="note" title="Lista de cámaras compatibles con gphoto2" appearance="simple" collapse="true" >}}
Consulta la lista completa de cámaras compatibles con gphoto2 en la [página oficial de compatibilidad](http://gphoto.org/proj/libgphoto2/support.php).

Para funcionar plenamente con Captua, las cámaras deben ofrecer todas estas funciones: captura de imágenes (Image Capture), disparo remoto (Trigger Capture), vista en vivo (Live View) y configuración (Configuration).
{{< /callout >}}

## Conectar las cámaras a la Raspberry Pi {#connect-the-cameras-to-the-raspberry-pi}

Requisitos: dos cables USB 2.0 tipo A a mini-B de cinco pines, con transmisión de **datos**.

{{< callout type="warning" appearance="simple" >}}
Muchos cables mini-B actuales solo sirven para cargar y no tienen líneas de datos. Un cable de estos no provoca ninguna reacción visible en la cámara ni genera mensajes en la Pi: la cámara nunca aparece. Dos cables nuevos fallaron así durante las pruebas de hardware (uno produjo un `error -71` intermitente en `dmesg` y luego dejó de emitir señales). Usa cables que hayas comprobado que transmiten datos, conecta bien ambos extremos y verifica la conexión con `lsusb` (más abajo) antes de buscar otra causa.
{{< /callout >}}

Conexiones:

- En la cámara, conecta el cable al puerto central, marcado con el símbolo USB.
- En la Raspberry Pi, conéctalo a cualquier puerto USB-A, preferiblemente uno azul USB 3.0.

{{< media id="cannon-eos-rebelt7-usb4cam" >}}

{{< media id="cannon-eos-rebelt7-usb2rpi" >}}

## Verificar la conexión {#verify-the-connection}

Con ambas cámaras conectadas y **encendidas**, ejecuta en la Pi:

```bash
lsusb                 # Debe aparecer una línea "Canon, Inc." por cámara
gphoto2 --auto-detect  # Deben aparecer ambas cámaras
```

Si falta una cámara, vuelve a conectar ambos extremos del cable, apaga la cámara y vuelve a encenderla. Revisa `dmesg | tail`: un `error -71` repetido indica un cable defectuoso o un conector mal ajustado; si una cámara encendida no produce ninguna señal, el cable podría servir solo para cargar.

## Indicarle a Captua qué cámaras tiene el equipo {#select-the-gphoto2-backend}

A partir de la versión 0.3.0, Captua decide qué tipo de cámara usar cada vez que se inicia: el tipo que un administrador eligió en **Configuración › Cámaras**; si nadie eligió uno, el valor de `CAMERA_BACKEND` en `.env`, cuando indica un tipo de cámara que Captua reconoce; si no está definido, el tipo de las cámaras conectadas en ese momento, y, si no, el tipo que usó la última vez que se inició.

Para usar cámaras réflex Canon, conéctalas e inicia sesión como administrador. Abre **Configuración › Cámaras** y, en "Tipo de cámara", elige "Cámaras DSLR de Canon" o "Según las cámaras conectadas". Si Captua pregunta "¿Reiniciar Captua?", presiona "Reiniciar Captua".

Si no ves las cámaras en Captua aunque `gphoto2 --auto-detect` muestre las dos, comprueba que el archivo `.env` no tenga una línea `CAMERA_BACKEND` para otro tipo de cámara, y que el tipo elegido en **Configuración › Cámaras** sea el de las cámaras conectadas.

En un equipo con una versión de Captua anterior a la 0.3.0, asegúrate de que el archivo `.env` incluya `CAMERA_BACKEND=gphoto2` y reinicia el servicio con `sudo systemctl restart dtk`.

Desde Captua 0.4.0, si el valor de `CAMERA_BACKEND` no corresponde a ningún tipo de cámara que Captua reconozca, Captua lo ignora y elige el tipo como si la línea no existiera. Además, anota el valor en su registro y lo muestra en un aviso en la pantalla de captura, en **Configuración › Cámaras**, en **Configuración › Diagnóstico** y en **Resumen**: "La configuración de instalación del equipo indica un tipo de cámara que Captua no reconoce ("<valor>"). Captua no usó ese valor y eligió el tipo de cámara de la misma manera que cuando no se indica ninguno." Corrige o borra esa línea en `.env`. Antes de la versión 0.4.0, con un valor así Captua no arrancaba.

## Distinguir las dos cámaras {#telling-the-two-cameras-apart}

Captua identifica cada cámara réflex Canon por su número de serie. Si no puede leer el número de serie de una de ellas, Captua muestra "Captua no puede identificar una de las cámaras" en la pantalla de captura, con este mensaje: "Captua identifica estas cámaras por su número de serie y no pudo leer el de una de ellas. Apaga y vuelve a encender esa cámara, revisa que el cable USB esté bien conectado y luego presiona "Reconectar cámaras". Mientras tanto, nadie puede capturar en este equipo."

## Canon EOS Rebel T7 {#canon-eos-rebel-t7}

- Selecciona el enfoque manual: pon el interruptor del lente en **MF** (Manual Focus). Desde Captua 0.4.0, antes de cada captura Captua lee el modo de enfoque de cada cámara y no captura mientras un lente esté en AF, salvo que la persona que está en el equipo presione "Capturar de todos modos" (consulta [Iniciar la jornada](/guia/operacion/iniciar-la-jornada/#check-the-focus-canon-dslr-cameras)).

{{< media id="cannon-eos-rebelt7-lensmf" >}}

- Selecciona el modo manual: gira el dial de modos a **M** (Manual).

{{< media id="cannon-eos-rebelt7-mode" >}}

- Cierra el flash integrado: si la cámara levanta el flash al encenderla, bájalo hasta cerrarlo.

{{< media id="cannon-eos-rebelt7-flash" >}}

- Configura el apagado automático: en el menú de la cámara, busca **Auto power off** y selecciona **15 minutos**.

{{< media id="cannon-eos-rebelt7-config-menu" >}}

{{< callout type="caution" appearance="simple" >}}
El software abre una sesión con la cámara al solicitar la primera vista previa, captura o lectura de configuración después de encenderla. En ese momento intenta desactivar **Auto power off** para impedir que la cámara entre en reposo durante la sesión; el software nunca apaga la cámara. Antes de abrir esa sesión, la cámara aplica su propia configuración: si estuvo inactiva antes de la primera vista previa del día, podría haber abandonado ya el bus USB. El software no restablece **Auto power off** al cerrar la sesión. Por eso, cada vez que se detiene el servicio o la Raspberry Pi, y no solo después de una falla, la cámara puede seguir encendida hasta que la apagues manualmente. Si el menú de la cámara muestra luego **Auto power off** desactivado, vuelve a seleccionar **15 minutos**.
{{< /callout >}}

{{< callout type="important" appearance="simple" >}}
Cuando la cámara ejecuta el apagado automático, **abandona por completo el bus USB**: `lsusb` deja de mostrarla y el software no puede reactivarla. La interfaz muestra una cámara en ese estado como desconectada. Para recuperarla, **presiona el disparador hasta la mitad**, espera unos segundos a que vuelva a aparecer en el bus USB y presiona **Reconectar cámaras** en la interfaz, en el panel de cámaras de **Resumen** o en los controles de vista previa. El mismo procedimiento permite recuperar una cámara cuyo cable USB acabas de reconectar. Tenlo en cuenta antes de desconectar componentes o reiniciar servicios.
{{< /callout >}}

## Exposición y balance de blancos {#exposure-and-white-balance}

Un administrador elige un solo valor de exposición para las dos cámaras en **Configuración › Cámaras**, en la sección "Exposición". Solo los administradores ven esa sección. En ella, Captua ofrece cuatro listas: "Balance de blancos", "ISO", "Velocidad de obturación" y "Apertura". Cada una empieza con "Lo decide la cámara" y sigue con los valores que ofrecen todas las cámaras abiertas. Captua muestra cada valor con el nombre que le da la cámara. Si eliges "Lo decide la cámara", Captua no cambia ese valor. Si las cámaras ya no ofrecen el valor guardado, Captua lo deja en la lista, pero no permite volver a guardarlo: elige otro. Captua solo puede llenar las listas después de abrir las cámaras; hasta entonces muestra "Captua todavía no ha leído las opciones de las cámaras. Abre la pantalla de captura y vuelve aquí."

Los valores que ofrece una cámara dependen de su dial de modos. Con el dial en M, la cámara ofrece todas las velocidades de obturación y todas las aperturas; en P, ofrece una sola velocidad y una sola apertura. Pon en M el dial de las dos cámaras antes de elegir los valores. Cada vez que Captua muestra la sección, vuelve a leer los valores que ofrecen las cámaras abiertas que no estén en uso.

Cuando presionas "Guardar", Captua fija los valores en las cámaras abiertas, los lee en ellas para comprobarlos y muestra "Exposición guardada. Captua fijó estos valores en las cámaras que están abiertas." En las cámaras que no estén abiertas, Captua fija los valores cuando las abre. Debajo de las listas, Captua muestra cada cámara abierta con los valores que leyó en ella, los ajustes que no coinciden con lo elegido para el equipo ("No coincide con lo elegido para el equipo: …") y los valores que no pudo fijar ("Captua no pudo fijar estos valores: …").

Si hay al menos un valor elegido, Captua vuelve a leer la exposición de la cámara antes de cada captura. Si alguien cambió uno de esos valores con el dial o en el menú de la cámara, Captua lo vuelve a fijar antes de tomar la foto y lo registra en **Configuración › Diagnóstico**, en "Actividad del sistema", con el mensaje "La exposición se cambió en una cámara y Captua volvió a fijar en ella los valores elegidos para el equipo (…)." Si la cámara no acepta el valor, Captua toma la foto con el que tenga la cámara y registra "La exposición se cambió en una cámara y Captua no pudo volver a fijar en ella los valores elegidos para el equipo (…)."

## Formato de captura {#capture-format}

Cada cámara tiene un formato de captura, "JPEG" o "RAW+JPEG". Lo eliges en "Formato", en la sección "Ajustes básicos" del panel "Controles de cámara", en la pantalla de captura. Si eliges "RAW+JPEG", Captua muestra este texto debajo de la opción: "La cámara guarda un archivo RAW (CR2) con un JPEG adentro. Captua extrae ese JPEG para mostrarlo." Captua guarda el formato de cada cámara según su número de serie y lo configura en la cámara cuando la abre. Si Captua abre una cámara que no tiene un formato guardado y en el menú de la cámara está elegido JPEG grande (L) o RAW, Captua guarda ese formato para ella.

Antes de cada captura, recaptura o foto de la tarjeta de color, Captua configura la cámara en el formato guardado para ella. Si la cámara no acepta el formato, Captua no captura nada (consulta [Cuando Captua no hace la captura](/guia/operacion/capturar/#when-captua-does-not-capture)). Cambia el formato siempre desde Captua. Si lo cambias en el menú de la cámara mientras Captua la tiene abierta, la siguiente captura puede quedar en ese otro formato. En ese caso, Captua conserva la imagen, registra la diferencia en **Configuración › Diagnóstico**, en "Actividad del sistema", y, antes de la próxima captura, vuelve a configurar la cámara en el formato guardado.

## Archivos de registro de la cámara para las capturas fallidas {#camera-log-files-for-failed-captures}

Desde Captua 0.4.0, Captua conserva, para cada posición de cámara, las últimas 2000 líneas que libgphoto2 escribe en su registro, cada una recortada a 256 caracteres. Cuando Captua no logra hacer una captura, por un error o porque se agotó el tiempo de espera, escribe las líneas de esa posición en un archivo de la carpeta `camera-logs/`, dentro de la carpeta de registros de captura (`CAPTUA_LOG_DIR`). Con la configuración predeterminada, la ruta es `/var/log/captua/camera-logs/`. Captua escribe cada falla en un archivo aparte, cuyo nombre empieza por `capture-failure-…`. El propietario y el grupo pueden leerlo (permisos 0640). Captua conserva como máximo 20 de estos archivos y 16 MiB en total, y borra primero los más antiguos.

Esta función está activada por defecto. Para desactivarla, define `CAPTUA_CAMERA_LOG_LINES=false` en `.env` y reinicia Captua. A partir de ese momento, Captua no conserva ni escribe nada.
