---
title: "Alinear las cámaras con las tarjetas"
url: "/guia/operacion/alinear-las-camaras/"
translationKey: "docs-operators-aligning-the-cameras"
docs_section: "operators"
---

Captua puede medir cómo está puesta cada cámara frente a la página que fotografía. Pones una tarjeta impresa sobre cada página, la fotografías con la cámara de esa página, y Captua te dice si hay que ajustar la cámara y hacia dónde.

## Qué se ajusta {#what-you-adjust}

Captua evalúa dos cosas, y las dos se corrigen en el tornillo que sujeta la cámara a su soporte:

- **El giro de la cámara sobre el tornillo.** Una cámara girada sobre el tornillo apunta hacia el frente o hacia el fondo del escáner, y no derecho hacia la página.
- **La posición de la cámara a lo largo del pliegue central.** Una cámara corrida demasiado hacia el frente o hacia el fondo fotografía la página descentrada.

El frente es el borde del vidrio más cercano a ti cuando operas el escáner.

Captua también mide el giro de la foto, su inclinación respecto al lado del pliegue y dónde queda el pliegue central en la foto. Como esas medidas dependen del escáner y del zoom, Captua solo muestra las cifras y no da indicaciones sobre ellas.

## Imprimir y preparar las tarjetas {#print-and-prepare-the-cards}

Hay dos tarjetas, una para cada cámara. Una es el reflejo de la otra y tienen cuadros distintos, para que Captua sepa cuál es cuál.

1. En la pantalla de captura, presiona "Revisar cámaras" y luego "Revisar la alineación con la tarjeta".
2. En "Imprimir la tarjeta", imprime la "Tarjeta de la cámara izquierda" y la "Tarjeta de la cámara derecha", cada una en "Carta" o "A4".
3. Imprímelas al 100 %, nunca con la opción de ajustar a la página. Comprueba con una regla que la línea de 200 mm de cada tarjeta mida 200 mm.
4. Plastifica cada tarjeta con película mate para que las luces no se reflejen en ella.
5. Con un bisturí y una regla metálica, recorta cada tarjeta plastificada por dos lados, el lado del pliegue y el extremo delantero, siguiendo el borde exterior de la línea negra y sin apartarte más de 0,5 mm (1/64 in) de ella. Esos dos bordes son los que pones contra el pliegue central y contra el borde delantero del vidrio, y cualquier error en un corte altera la lectura de Captua.

## Poner las tarjetas {#lay-the-cards}

Pon la tarjeta de cada cámara plana, con la cara impresa hacia arriba, sobre la página que esa cámara fotografía. Cada cámara apunta, por encima del pliegue central, a la página que tiene al otro lado. Por eso la tarjeta de la cámara izquierda va en la página que la cámara izquierda tiene al otro lado del pliegue, y la tarjeta de la cámara derecha, en la página que la cámara derecha tiene al otro lado.

1. Empuja el lado del pliegue de la tarjeta contra el pliegue central, donde se juntan las dos páginas.
2. Desliza la tarjeta a lo largo del pliegue central hasta que su extremo delantero, marcado "EXTREMO DELANTERO", quede contra el borde delantero del vidrio.

Deja la tarjeta ahí con cualquier zoom, aunque una parte quede fuera de la foto. Captua mide la posición de la cámara desde el extremo delantero de la tarjeta, así que, si la tarjeta se separa del borde delantero del vidrio, Captua da una posición equivocada.

## Fotografiar cada tarjeta {#photograph-each-card}

Presiona "Fotografiar la tarjeta" para cada cámara. Captua muestra la foto con el contorno de la tarjeta en verde, el lado del pliegue en rojo y el extremo delantero en azul. Mientras Captua lee la tarjeta, no puedes capturar.

## Leer el resultado {#read-the-result}

Para cada cámara, Captua muestra uno de tres resultados:

- **"Bien"**: deja la cámara como está.
- **"Aceptable"**: puedes capturar. Captua indica qué ajuste pequeño mejoraría la alineación.
- **"Ajustar"**: ajusta la cámara como indica Captua y presiona "Volver a fotografiar la tarjeta".

Debajo del resultado, Captua indica qué hacer:

- **Giro**: "Gira la cámara sobre el tornillo para que apunte más hacia el frente", o "más hacia el fondo". Afloja el tornillo, gira el cuerpo de la cámara y vuelve a apretar el tornillo.
- **Posición**: "Desliza la cámara 6,0 mm (0,24 in) hacia el frente", o "hacia el fondo". Afloja el tornillo, desliza la cámara esa distancia a lo largo de su soporte y vuelve a apretar el tornillo.
- **Lado del pliegue**: cuánto de la página de enfrente entra en la foto, o cuánto de esta página queda fuera de la foto junto al pliegue central, en milímetros y en pulgadas.

Apretar el tornillo puede mover la cámara. Después de apretarlo, vuelve a fotografiar la tarjeta y revisa el resultado.

Presiona "Detalles" para ver las medidas, la resolución en la tarjeta y cuántos cuadros de la tarjeta leyó Captua.

## Si Captua no puede leer la tarjeta {#if-captua-does-not-read-the-card}

- **"Captua no encontró la tarjeta en la foto."** Revisa que la tarjeta esté dentro de la foto, enfocada, con luz pareja y sin reflejos.
- **"Esta es la tarjeta de la otra cámara. Cámbiala por la tarjeta de esta cámara."** Intercambia las dos tarjetas.
- **"Captua leyó solo uno de los cuadros de la tarjeta y necesita al menos dos."** Revisa si hay reflejos o sombras sobre la tarjeta.
- **"Algunos cuadros de la tarjeta están en la foto, pero Captua no pudo leerlos."** Revisa si tienen reflejos o sombras, o si algo los tapa. Lo que sujeta el vidrio puede tapar un cuadro cerca del extremo delantero; Captua lee la tarjeta con los demás cuadros.
- **"Captua no pudo interpretar la tarjeta en la foto."** Revisa que la tarjeta esté plana y que nada tape sus cuadros, y vuelve a fotografiarla.
- **"La tarjeta ocupa una parte demasiado pequeña de la foto para que la lectura sea confiable."** Acerca la cámara a la página o usa más zoom.
- **"Captua no sabe qué página fotografía esta cámara."** Indica la página de cada cámara y vuelve a intentarlo.

Cuando los datos de la foto no incluyen la distancia focal, Captua supone una y avisa que sus cifras pueden tener un error del 20 % o más.

## Revisar y registrar {#checking-and-recording}

Quien pueda hacer capturas de prueba puede revisar la alineación. Captua no registra el resultado de esa revisión.

Un administrador registra la alineación. Captua lo pide en **Resumen**, con el aviso "Registra la alineación de las cámaras", cuando no tiene registrada la alineación de las cámaras o cuando las cámaras conectadas ya no son el mismo par. En ese aviso, el administrador presiona "Registrar la alineación", fotografía cada tarjeta con su cámara y presiona "Listo". Un administrador que está revisando la alineación también puede presionar "Registrar la alineación de las cámaras" en la parte de arriba del cuadro de diálogo.

Una alineación registrada con una versión anterior de la tarjeta ya no cuenta. Captua lo dice en el aviso y pide imprimir las tarjetas actuales y registrar la alineación de nuevo.

## Cuando hay que ajustar una cámara {#when-a-camera-needs-adjusting}

Mientras el resultado registrado de una cámara sea "Ajustar", Captua no permite capturar en un volumen y muestra "Hay que ajustar una cámara". Las capturas de prueba sí se pueden hacer. Ajusta la cámara y pídele a un administrador que vuelva a fotografiar la tarjeta con ella. Un administrador puede presionar "Capturar de todos modos".
