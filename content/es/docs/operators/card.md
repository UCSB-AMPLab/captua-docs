---
title: "Captua — Guía rápida de uso"
url: "/guia/operacion/tarjeta/"
translationKey: "docs-operators-card"
linkTitle: "Guía rápida de uso"
docs_section: "operators"
toc: false
---

Guía de una página para quienes operan el equipo de digitalización. Imprímela y déjala junto al equipo.

## Apagar y reiniciar el equipo {#shutting-down-and-restarting-the-scanner}

1. Si hay una captura en curso, espera a que Captua la termine.
2. Abre el menú de usuario. En cualquier pantalla con barra lateral, como **Resumen** o **Proyectos**, presiona tu nombre de usuario, abajo en la barra lateral; si la barra está contraída, presiona el cuadro con las dos primeras letras de tu nombre. En la pantalla de captura y en la del volumen, presiona el círculo con esas letras, arriba a la derecha.
3. Presiona "Apagar el equipo" y, en la confirmación, "Sí, apagar".
4. Captua muestra "Apagando el equipo…". Desconecta la corriente solo cuando veas la pantalla negra.

Para reiniciar, presiona "Reiniciar el equipo" en el mismo menú y luego "Sí, reiniciar". Durante un momento ves la pantalla negra. No desconectes la corriente hasta que vuelvas a ver la aplicación.

Si eres administrador, también tienes los botones "Apagar" y "Reiniciar" en **Configuración › Energía**.

**Si la pantalla no responde:** presiona una vez el botón de encendido del equipo. Así apagas el equipo de forma segura. Espera hasta ver la pantalla negra antes de desconectar la corriente.

**Si el equipo sigue encendido:** presiona **Ctrl+Alt+F2**, escribe `sudo poweroff` y presiona Enter. Espera hasta ver la pantalla negra.

{{< callout type="warning" appearance="simple" >}}
**Nunca desconectes la corriente con el equipo encendido:** puedes dañar la tarjeta de memoria y perder información.
{{< /callout >}}

## Cambiar de pantalla {#switching-screens}

- **Ctrl+Alt+F2** → pantalla de texto (recuperación)
- **Ctrl+Alt+F1** → la aplicación

Usa las teclas Ctrl y Alt de la izquierda; las de la derecha no funcionan para estos atajos.

## Cámaras réflex Canon: enfoque al iniciar la jornada {#canon-dslr-cameras-focusing-at-the-start-of-the-day}

Captua revisa el enfoque contigo la primera vez que abres la pantalla de captura después de iniciar sesión. Sigue los pasos de [Revisar el enfoque, en Iniciar la jornada](/guia/operacion/iniciar-la-jornada/#check-the-focus-canon-dslr-cameras).

Si dejas el interruptor en AF, la cámara tarda unos 12 segundos más en cada captura y puede dejar de responder. En ese caso, Captua puede mostrar una advertencia en el panel "Controles de cámara" de la pantalla de captura. Antes de cada captura, Captua comprueba si cada lente está en AF. Si alguno lo está, Captua no hace la captura y muestra "Un lente está en AF" o "Los dos lentes están en AF". Presiona "Cancelar", pon el interruptor en **MF** y vuelve a capturar. Presiona "Capturar de todos modos" solo si quieres hacer esa única captura con el lente en AF. Antes de empezar a digitalizar, mira el lente de cada cámara y comprueba que el interruptor está en **MF**. Captua intenta desactivar el flash. Comprueba que el flash esté cerrado antes de empezar.

## Enviar un volumen terminado a revisión {#sending-a-finished-volume-for-review}

1. Abre el volumen: **Proyectos ›** tu proyecto **›** el volumen. Si el equipo no usa proyectos, abre **Volúmenes ›** el volumen.
2. Presiona "Enviar a revisión", en la barra superior. Si ya habías enviado parte del volumen, en el botón ves cuántos registros nuevos vas a enviar (por ejemplo, "Enviar 3 registros nuevos"). Si en el botón ves cuántas recapturas faltan (por ejemplo, "Faltan 2 recapturas"), todavía no puedes enviar el volumen: termina primero las recapturas.
3. En la confirmación, presiona "Enviar".

Desde ese momento los registros quedan en revisión y no puedes moverlos a otro volumen. Si te equivocaste, presiona "Retirar de revisión" y, en la confirmación, "Retirar". Así retiras solo los registros que todavía están pendientes de revisión: los aprobados y los rechazados quedan como están.

Si un volumen que ya enviaste a revisión tiene registros nuevos por enviar, por ejemplo después de las recapturas, no tienes que abrirlo. En **Resumen**, en "Por resolver", Captua muestra cuántos volúmenes están en ese caso, por ejemplo "2 volúmenes tienen registros que no se han enviado a revisión", y la lista de esos volúmenes, cada uno con el botón "Enviar". Presiona "Enviar" junto al volumen y, en la confirmación, "Enviar". En esa lista, Captua pone solo los volúmenes que ya se habían enviado a revisión; un volumen que capturas por primera vez lo envías desde su página, como se indica arriba.

Cuando todos los registros del volumen estén aprobados, puedes exportarlo desde la página del volumen.

## Si Captua no muestra las cámaras {#if-the-cameras-dont-appear}

1. Si una cámara se apagó sola, presiona el disparador hasta la mitad para activarla, o vuelve a conectar el cable USB.
2. Presiona "Reconectar cámaras". Está en **Resumen**, en la sección "Cámaras", y en la pantalla de captura, en el panel "Controles de cámara" (ábrelo con el ícono del engranaje).
3. Si Captua sigue sin mostrarlas, presiona "Salir" en el menú de usuario (ver arriba) y vuelve a iniciar sesión.

## Si una cámara deja de responder {#if-a-camera-stops-responding}

1. En las cámaras réflex Canon, revisa que el interruptor del lente esté en **MF** (ver arriba).
2. Apaga esa cámara, vuelve a encenderla y presiona "Reconectar cámaras".
3. Si sigue igual, reinicia el equipo desde el menú de usuario (ver arriba).

## Si la cámara tarda demasiado en capturar {#if-a-capture-takes-too-long}

A veces una cámara tarda mucho en responder. No vuelvas a presionar la tecla de captura ni pases la página: Captua te dice qué está pasando.

1. Después de unos 10 segundos, Captua muestra "La cámara está tardando más de lo normal. Espera a que Captua termine esta captura." Espera.
2. Si la cámara sigue sin responder, Captua muestra "La cámara no respondió a tiempo. Puede que la captura se haya guardado: espera mientras Captua lo comprueba." Captua mantiene bloqueados los controles mientras lo comprueba, y puede tardar varios minutos en hacerlo.
3. Después, Captua muestra uno de estos tres mensajes:
   - "La captura se guardó." Pasa la página y sigue capturando.
   - "No se guardó ninguna captura. Revisa la cámara y vuelve a capturar." Revisa que la cámara esté encendida y conectada, y captura de nuevo las mismas páginas.
   - "Captua no pudo comprobar si la captura se guardó.", y a continuación te dice qué revisar en el volumen. Revísalo antes de volver a capturar, para no saltarte páginas ni capturar dos veces las mismas.

## Si Captua dice que el almacenamiento está casi lleno {#if-captua-says-the-storage-is-nearly-full}

Captua siempre deja algo de espacio libre para seguir funcionando. Cuando solo queda ese espacio, no hace la captura y muestra: "Captua no hizo la captura: el almacenamiento está casi lleno y Captua necesita lo que queda para seguir funcionando; libera espacio en Configuración › Almacenamiento".

1. Abre **Configuración › Almacenamiento**.
2. En "Volúmenes con espacio por liberar", Captua muestra los volúmenes que ya tienen todos sus archivos verificados en la copia externa. Puedes quitarlos de la tarjeta de memoria sin perderlos.
3. Presiona "Liberar espacio" junto a un volumen. Empieza por el primero: Captua ordena los volúmenes de mayor a menor espacio por liberar.
4. Presiona "Liberar espacio en la tarjeta" y, en la confirmación, "Liberar espacio".

Si debajo de la lista Captua dice que dejó volúmenes fuera de ella, envía primero sus registros a revisión (ver arriba). Si la lista está vacía y Captua no muestra ese mensaje, avísale a un administrador antes de seguir.

Captua te avisa antes, en "Por resolver", en **Resumen**, cuando queda poco espacio en el almacenamiento, y te dice cuánto puedes liberar. Para saber qué hace Captua al liberar espacio y qué hacer si Captua deja un volumen fuera de la lista, consulta [Liberar espacio en la tarjeta](/guia/operacion/liberar-espacio/).

## Si la aplicación deja de responder {#if-the-application-freezes}

Presiona **Ctrl+Alt+F2**, escribe `sudo systemctl restart captua` y presiona Enter. **Durante el reinicio no ves ningún mensaje: es normal.** Espera hasta que puedas volver a escribir en la terminal (puede pasar un minuto o más) y vuelve a la aplicación con **Ctrl+Alt+F1**.

Si en la terminal ves el aviso de que `captua.service` falló, o si la aplicación sigue sin responder, apaga el equipo con el botón de encendido (ver arriba) y vuelve a encenderlo.
