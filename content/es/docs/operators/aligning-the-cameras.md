---
title: "Alinear las cámaras con la tarjeta"
url: "/guia/operacion/alinear-las-camaras/"
translationKey: "docs-operators-aligning-the-cameras"
docs_section: "operators"
---

Captua puede medir qué tan bien alineada está cada cámara con la página que fotografía. Tomas una foto de una tarjeta impresa con cada cámara, y Captua te dice si hay que ajustarla y hacia dónde.

## Imprimir la tarjeta {#print-the-card}

1. En la pantalla de captura, presiona "Revisar cámaras" y luego "Revisar la alineación con la tarjeta".
2. En "Imprimir la tarjeta", elige "Carta" o "A4".
3. Imprímela al 100 %, nunca con la opción de ajustar a la página. Comprueba con una regla que la línea de 200 mm (7 7/8 in) mida 200 mm.
4. Plastifica la tarjeta con película mate para que las luces no se reflejen en ella.
5. Con un bisturí y una regla metálica, recorta la tarjeta plastificada por el borde exterior de la línea negra del lado del pliegue, sin apartarte más de 0,5 mm (1/64 in) de la línea. El borde recortado es el que pones contra el pliegue central, y cualquier error en el corte altera la lectura de Captua.

## Fotografiar la tarjeta con cada cámara {#photograph-the-card-with-each-camera}

1. Pon la tarjeta plana sobre una página, con el lado del pliegue contra el pliegue central, donde se juntan las dos páginas.
2. Presiona el botón "Fotografiar la tarjeta" de la cámara que fotografía esa página.
3. Pasa la tarjeta a la página de enfrente y fotografíala con la otra cámara.

Captua muestra cada foto con el contorno de la tarjeta en verde y el lado del pliegue en rojo. Mientras Captua lee la tarjeta, no puedes capturar.

## Leer el resultado {#read-the-result}

Para cada cámara, Captua muestra uno de tres resultados:

- **"Bien"**: deja la cámara como está.
- **"Aceptable"**: puedes capturar. Captua indica qué ajuste pequeño mejoraría la alineación.
- **"Ajustar"**: ajusta la cámara como indica Captua y presiona "Volver a fotografiar la tarjeta".

Debajo del resultado, Captua indica qué hacer:

- **Giro**: "Gira la cámara en el sentido de las manecillas del reloj" o en el sentido contrario, mirándola desde atrás.
- **Inclinación**: "Inclina la cámara para que apunte más hacia el pliegue central", hacia el borde exterior de la página o hacia el extremo de la tarjeta marcado con A o con B.
- **Lado del pliegue**: cuánto de la página de enfrente entra en la foto, o cuánto de esta página queda fuera de la foto junto al pliegue central, en milímetros y en pulgadas. Si falta demasiado, Captua dice "Mueve la cámara hacia el pliegue central."

Presiona "Detalles" para ver las medidas en grados, la resolución en la tarjeta y cuántos de los cuatro cuadros de la tarjeta leyó Captua.

## Si Captua no puede leer la tarjeta {#if-captua-does-not-read-the-card}

- **"Captua no encontró la tarjeta en la foto."** Revisa que toda la tarjeta esté dentro de la foto, enfocada y con luz pareja, sin reflejos.
- **"Captua leyó solo uno de los cuatro cuadros de la tarjeta y necesita al menos dos."** Revisa si hay reflejos o sombras sobre la tarjeta.
- **"La tarjeta ocupa una parte demasiado pequeña de la foto para que la lectura sea confiable."** Acerca la cámara a la página o usa más zoom.
- **"Captua no sabe qué página fotografía esta cámara."** Indica la página de cada cámara y vuelve a intentarlo.

## Revisar y registrar {#checking-and-recording}

Quien pueda hacer capturas de prueba puede revisar la alineación. Captua no registra el resultado de esa revisión.

Un administrador registra la alineación. Captua lo pide en **Resumen**, con el aviso "Registra la alineación de las cámaras", cuando no tiene registrada la alineación de las cámaras o cuando las cámaras conectadas ya no son el mismo par. En ese aviso, el administrador presiona "Registrar la alineación", fotografía la tarjeta con cada cámara y presiona "Listo". Un administrador que está revisando la alineación también puede presionar "Registrar la alineación de las cámaras" en la parte de arriba del cuadro de diálogo.

## Cuando hay que ajustar una cámara {#when-a-camera-needs-adjusting}

Mientras el resultado registrado de una cámara sea "Ajustar", Captua no hace las capturas en un volumen y muestra "Hay que ajustar una cámara". Las capturas de prueba sí las hace. Ajusta la cámara y pídele a un administrador que vuelva a fotografiar la tarjeta con ella. Un administrador puede presionar "Capturar de todos modos".
