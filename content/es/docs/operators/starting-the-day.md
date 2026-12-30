---
title: "Iniciar la jornada"
url: "/guia/operacion/iniciar-la-jornada/"
translationKey: "docs-operators-starting-the-day"
docs_section: "operators"
---

Lo que haces cada mañana antes de la primera captura: encender el equipo, iniciar sesión y revisar las cámaras, la luz y el enfoque.

## Iniciar sesión {#sign-in}

1. Enciende el equipo, las luces y las cámaras como se indica en sus instrucciones, y espera hasta que veas la pantalla de inicio de sesión.
2. Escribe tu usuario y tu contraseña, y presiona "Iniciar sesión".
3. Si es la primera vez que inicias sesión, elige el idioma. Captua te muestra la interfaz en ese idioma cada vez que entras, desde cualquier dispositivo. Puedes cambiarlo en **Configuración › Idioma**.

Si olvidaste tu contraseña, comunícate con el responsable del proyecto. Desde la pantalla de inicio de sesión no se puede restablecer.

Captua mantiene tu sesión abierta mientras usas el equipo. Si nadie presiona una tecla ni toca la pantalla durante unas ocho horas, Captua la cierra.

## Mirar el Resumen {#look-at-overview}

Después de iniciar sesión, Captua abre la pantalla **Resumen**. Antes de capturar, revisa dos de sus secciones.

- En **Por resolver** ves lo que tienes que solucionar primero: una cámara que Captua no detecta o con la que no puede capturar, el almacenamiento casi lleno, los pares de páginas por recapturar y los volúmenes con registros que no se han enviado a revisión.
- En **Cámaras** ves cada cámara y si está conectada.

Si Captua no detecta una cámara, presiona el disparador hasta la mitad para despertarla, o desconecta el cable USB y vuelve a conectarlo. Luego presiona "Reconectar cámaras". Si una cámara está conectada, pero Captua no puede capturar con ella, presiona "Revisar cámaras" para ver el motivo.

## Revisar la luz {#check-the-light}

Hazlo antes de la primera captura del día y cada vez que alguien mueva una luz o una cámara.

1. Enciende las luces del escáner. Apaga cualquier otra lámpara que ilumine el libro y evita que le llegue luz directa de las ventanas.
2. Pon un libro debajo de las cámaras y sostén las páginas en su lugar, como cuando capturas. Si el escáner tiene vidrio, bájalo.
3. Haz capturas de prueba. Con cámaras réflex Canon, usa las capturas de prueba del paso 2 de "Revisar el enfoque", más abajo: Captua no las guarda. Con otras cámaras, presiona "Revisar cámaras" en la pantalla de captura y luego "Hacer capturas de prueba". Mira cada foto entera, incluidos los bordes y las esquinas. Busca puntos o franjas brillantes: son el reflejo de una lámpara en el vidrio, en la página o en la superficie que la rodea. Fíjate también en si un lado de la página se ve más oscuro que el otro.
4. Si ves un reflejo, mueve la lámpara más hacia un lado o inclínala de otra manera. No muevas la cámara: tendrías que volver a alinearla.
5. Repite las capturas de prueba hasta que no haya reflejos y la luz sea pareja.

## Revisar el enfoque (cámaras réflex Canon) {#check-the-focus-canon-dslr-cameras}

La primera vez que abres la pantalla de captura después de iniciar sesión, Captua muestra "Revisar el enfoque", que tiene tres pasos.

1. **Pon los lentes en AF.** Ilumina el libro como cuando capturas. Ábrelo en un par de páginas con texto en las dos y ponlo debajo de las cámaras. No uses una página en blanco: las cámaras necesitan texto para enfocar. En un costado de cada lente hay un interruptor AF / MF: pásalo a AF. Captua muestra una marca por cada cámara en la que lee AF.
2. **Capturas de prueba.** Sostén las páginas en su lugar, como cuando capturas. Presiona la tecla de captura o el botón "Hacer capturas de prueba". Cada cámara enfoca y luego captura, y puede tardar hasta 20 segundos. Acerca las dos capturas y revisa que el texto se vea nítido. Si no, presiona "Repetir las capturas". Captua no guarda estas capturas.
3. **Pon los lentes en MF.** Pasa los dos interruptores a MF sin tocar el anillo de enfoque. Captua muestra una marca por cada cámara en la que lee MF. Cuando veas las dos, puedes presionar "Continuar".

Captua vuelve a abrir la revisión del enfoque si regresas a la pantalla de captura después de 15 minutos sin capturar. También puedes abrirla tú con "Reenfocar".

{{< callout type="warning" appearance="simple" >}}
**Nunca captures con un lente en AF:** la cámara tarda unos 12 segundos más en cada captura, puede dejar de responder y puede enfocar algo distinto de la página.
{{< /callout >}}

Antes de cada captura, Captua comprueba si cada lente está en AF. Si alguno lo está, Captua no hace la captura y te pregunta qué hacer: muestra "Un lente está en AF" o "Los dos lentes están en AF" e indica qué cámara marca AF.

- Presiona "Cancelar" para no capturar nada. Captua muestra "Captua no hizo la captura: la cámara derecha marca AF" o el mismo mensaje con la cámara que corresponda. Pon el lente en MF, o presiona "Reenfocar" para volver a ajustar el enfoque, y vuelve a capturar.
- Presiona "Capturar de todos modos" para hacer esa única captura con el lente en AF. En la siguiente captura, Captua vuelve a preguntar.

Captua no pregunta durante las capturas de prueba de "Revisar el enfoque".

## Calibrar el enfoque (cámaras Pi) {#calibrate-the-focus-pi-cameras}

Si el equipo tiene cámaras Pi y Captua puede mover sus lentes, en la pantalla de captura tienes el botón "Calibrar el enfoque", en la sección "Enfoque" del panel "Controles de cámara". Pueden usarlo los administradores y los operarios. Captua guarda la posición que encuentra para cada cámara y, antes de cada captura, pone el lente en esa posición. Si no hay una posición guardada para una cámara, Captua captura sin mover el lente.

Calibra cada cámara antes de capturar con ella por primera vez y cada vez que las fotos de esa cámara no queden nítidas.

1. Ilumina el libro como cuando capturas. Ábrelo en una página con texto y ponlo debajo de las cámaras.
2. En el panel "Controles de cámara", elige la cámara. Si estás en "Dos cámaras", presiona el nombre de la cámara y elígela en la lista.
3. Abre "Enfoque" y presiona "Calibrar el enfoque". Mientras trabaja, Captua muestra "Enfocando…" en el botón. Captua pone el lente en varias posiciones, toma una foto en cada una para ver qué tan nítido queda el centro de la imagen y deja el lente en la mejor posición. Si capturas durante la calibración, Captua espera a que termine para hacer la captura con esa cámara.
4. Cuando termina, Captua muestra "Enfoque ajustado. Posición del lente: …", con la posición que encontró.
5. Repite los pasos con la otra cámara.

Cuando ya tiene guardada la posición del lente de una cámara, Captua muestra una marca junto al nombre de esa cámara.

Si no se pudo calibrar el enfoque, Captua muestra uno de estos mensajes:

- **"Captua no encontró ninguna posición del lente con la que la imagen se vea más nítida. Revisa que haya una página debajo de la cámara y suficiente luz sobre ella, y vuelve a calibrar el enfoque."** Captua devuelve el lente a la posición en la que estaba. Revisa la página y la luz, y vuelve a presionar "Calibrar el enfoque".
- **"Captua no puede ajustar el enfoque de esta cámara."** Avísale a un administrador.
- **"Captua no pudo ajustar el enfoque de la cámara. Reinicia el equipo. Si sigue igual, revisa el cable de la cámara."**
- **"No se pudo enfocar automáticamente"**: Captua no pudo calibrar el enfoque por otro motivo. Vuelve a presionar "Calibrar el enfoque" y, si sigue igual, avísale a un administrador.

Si Captua no puede poner en su posición el lente de una cámara antes de una captura, no guarda nada y muestra "Captua no pudo ajustar el enfoque de la cámara derecha. Reinicia el equipo. Si sigue igual, revisa el cable de la cámara.", con el nombre de la cámara que corresponda.
