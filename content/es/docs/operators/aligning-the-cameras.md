---
title: "Alinear las cámaras con las tarjetas"
url: "/guia/operacion/alinear-las-camaras/"
translationKey: "docs-operators-aligning-the-cameras"
docs_section: "operators"
---

Captua puede medir hacia qué punto de la página apunta cada cámara. Pones una tarjeta impresa sobre cada página, y Captua la lee en la imagen en vivo mientras ajustas la cámara. Después fotografías la tarjeta para confirmar la lectura.

## Qué se ajusta {#what-you-adjust}

Captua mide hacia dónde apunta la cámara en la dirección del pliegue central: si apunta al centro de la página, o unos milímetros más hacia el frente o más hacia el fondo. El frente es el lado del escáner más cercano a ti cuando lo operas. El centro es un punto fijo, a 256 mm (10,1 in) de la pared que bordea el vidrio por el frente. No es el centro del libro que estás fotografiando.

Para corregir hacia dónde apunta la cámara, afloja el tornillo que la sujeta al soporte y haz una de estas dos cosas:

- **Desliza la cámara** por el soporte, hacia el frente o hacia el fondo.
- **Gira la cámara sobre el tornillo** para que apunte más hacia el frente o más hacia el fondo.

Con cualquiera de las dos cambias el punto al que apunta la cámara. Una cámara puede apuntar al centro de la página y aun así estar girada sobre el tornillo, si su posición en el soporte compensa el giro. Captua lo comprueba cuando fotografías la tarjeta.

Captua también mide el giro de la foto, su inclinación y dónde queda el pliegue central en la foto. Como esas medidas dependen del escáner y del zoom, Captua solo muestra las cifras y no da indicaciones sobre ellas.

## Imprimir y preparar las tarjetas {#print-and-prepare-the-cards}

Hay dos tarjetas, una para cada cámara. Una es el reflejo de la otra y tienen cuadros distintos, para que Captua sepa cuál es cuál.

1. En la pantalla de captura, presiona "Revisar cámaras" y luego "Revisar la alineación con la tarjeta".
2. Presiona "Imprimir las tarjetas". Imprime la "Tarjeta de la cámara izquierda" y la "Tarjeta de la cámara derecha", cada una en "Carta" o "A4".
3. Imprímelas al 100 %, nunca con la opción de ajustar a la página. Comprueba con una regla que la línea de 200 mm de cada tarjeta mida 200 mm.
4. Plastifica cada tarjeta con película mate para que las luces no se reflejen en ella.
5. Con un bisturí y una regla metálica, recorta cada tarjeta plastificada por dos lados, el lado del pliegue y el extremo delantero, siguiendo el borde exterior de la línea negra y sin apartarte más de 0,5 mm (1/64 in) de ella. Esos dos bordes son los que pones contra el pliegue central y contra la pared que bordea el vidrio por el frente, y cualquier error en un corte altera la lectura de Captua.

## Poner las tarjetas {#lay-the-cards}

Pon la tarjeta de cada cámara plana, con la cara impresa hacia arriba, sobre la página que esa cámara fotografía. Cada cámara apunta, por encima del pliegue central, a la página que tiene al otro lado. Por eso la tarjeta de la cámara izquierda va en la página que la cámara izquierda tiene al otro lado del pliegue, y la tarjeta de la cámara derecha, en la página que la cámara derecha tiene al otro lado.

1. Empuja el lado del pliegue de la tarjeta contra el pliegue central, donde se juntan las dos páginas.
2. Desliza la tarjeta a lo largo del pliegue central hasta que su extremo delantero, marcado "EXTREMO DELANTERO", quede contra la pared que bordea el vidrio por el frente.

La tarjeta tiene que tocar la pared. No basta con que llegue al borde del vidrio, porque entre el vidrio y la pared puede haber un pequeño espacio.

Deja la tarjeta ahí con cualquier zoom, aunque una parte quede fuera de la foto. Captua mide desde el extremo delantero de la tarjeta, así que, si la tarjeta se separa de la pared, la lectura queda mal.

## Ajustar cada cámara con la lectura en vivo {#adjust-each-camera}

Captua muestra una cámara a la vez. Elige "Cámara izquierda" o "Cámara derecha" en la parte de arriba de la pantalla.

A la izquierda ves la imagen en vivo de la cámara, con el contorno de la tarjeta dibujado encima. En "Hacia dónde apunta la cámara", Captua muestra:

- a qué distancia del centro de la página apunta la cámara, por ejemplo "9 mm más lejos de ti";
- un dibujo de la cámara vista desde arriba, con una flecha alrededor del tornillo que indica hacia qué lado girarla;
- una escala que va de "frente" a "fondo", con un marcador que indica hacia dónde apunta la cámara en ese momento y una flecha que indica hacia qué lado hay que llevar el marcador. Cuando la cámara apunta a 5 mm (0,2 in) o menos del centro, el marcador está en la zona verde y las flechas desaparecen;
- qué hacer, por ejemplo "Apunta la cámara 9 mm (0,35 in) más hacia ti: deslízala o gírala sobre el tornillo."

Afloja el tornillo, desliza o gira la cámara y mira cómo se mueve el marcador. Captua lee la tarjeta unas dos veces por segundo. Cuando el marcador está en la zona verde, Captua muestra "Aprieta el tornillo sin mover la cámara y fotografía la tarjeta."

Mientras no hayas fotografiado la tarjeta con esa cámara, Captua muestra "Fotografía la tarjeta una vez. Hasta entonces, las cifras en vivo son aproximadas." Fotografía la tarjeta, presiona "Volver a la lectura en vivo" y sigue ajustando la cámara. Si cambias el zoom, vuelve a fotografiar la tarjeta antes de confiar en las cifras en vivo. Captua repite el mensaje solo si cambias el zoom desde Captua, no si giras el anillo de zoom del lente.

Mientras tengas abierta la lectura en vivo, no puedes capturar. A los 10 minutos, Captua la pone en pausa. Para seguir, presiona "Reanudar".

## Fotografiar la tarjeta {#photograph-each-card}

Presiona "Fotografiar la tarjeta". Captua toma una foto en tamaño completo, lee la tarjeta en ella y te muestra la foto con el contorno de la tarjeta en verde, el lado del pliegue en rojo y el extremo delantero en azul.

Al apretar el tornillo se puede mover la cámara, así que fotografía la tarjeta después de apretarlo.

## Leer el resultado {#read-the-result}

Para cada cámara, Captua muestra uno de tres resultados:

- **"Bien"**: la cámara apunta a 5 mm (0,2 in) o menos del centro de la página. Déjala como está.
- **"Aceptable"**: la cámara apunta a 15 mm (0,6 in) o menos del centro. Puedes capturar. Captua indica cuánto falta para que apunte al centro.
- **"Ajustar"**: la cámara apunta a más de 15 mm (0,6 in) del centro, o está girada más de 3° sobre el tornillo. Presiona "Volver a la lectura en vivo", ajusta la cámara y vuelve a fotografiar la tarjeta.

Cuando la cámara está girada más de 3°, Captua agrega "Gira la cámara sobre el tornillo para que apunte más hacia ti", o "más lejos de ti". Después de girarla, la cámara ya no apunta al mismo lugar: deslízala hasta que el marcador vuelva a la zona verde.

En "Pliegue central", Captua también muestra cuánto de la página de enfrente entra en la foto, o cuánto de esta página queda fuera de la foto junto al pliegue.

Presiona "Detalles" para ver las medidas, la resolución en la tarjeta y cuántos cuadros de la tarjeta leyó Captua.

Para pasar a la otra cámara, presiona "Siguiente: la cámara derecha" o "Siguiente: la cámara izquierda".

## Si Captua no puede leer la tarjeta {#if-captua-does-not-read-the-card}

- **"Captua no encontró la tarjeta en la foto."** Revisa que la tarjeta esté dentro de la foto, enfocada, con luz pareja y sin reflejos.
- **"Esta es la tarjeta de la otra cámara. Cámbiala por la tarjeta de esta cámara."** Intercambia las dos tarjetas.
- **"Captua leyó solo uno de los cuadros de la tarjeta y necesita al menos dos."** Revisa si hay reflejos o sombras sobre la tarjeta.
- **"Algunos cuadros de la tarjeta están en la foto, pero Captua no pudo leerlos."** Revisa si tienen reflejos o sombras, o si algo los tapa. Lo que sujeta el vidrio puede tapar un cuadro cerca del extremo delantero; Captua lee la tarjeta con los demás cuadros.
- **"Captua no pudo interpretar la tarjeta en la foto."** Revisa que la tarjeta esté plana y que nada tape sus cuadros, y vuelve a fotografiarla.
- **"La tarjeta ocupa una parte demasiado pequeña de la foto para que la lectura sea confiable."** Acerca la cámara a la página o usa más zoom.
- **"Captua no sabe qué página fotografía esta cámara."** Indica la página de cada cámara y vuelve a intentarlo.

Cuando los datos de una foto no incluyen la distancia focal, Captua supone una y avisa que las cifras calculadas pueden tener un error del 20 % o más.

## Revisar y registrar {#checking-and-recording}

Quien pueda hacer capturas de prueba puede revisar la alineación. Captua no registra el resultado de esa revisión.

Un administrador registra la alineación. Captua lo pide en **Resumen**, con el aviso "Registra la alineación de las cámaras", cuando no tiene registrada la alineación de las cámaras o cuando las cámaras conectadas ya no son el mismo par. En ese aviso, el administrador presiona "Registrar la alineación", fotografía cada tarjeta con su cámara y presiona "Listo". Un administrador que está revisando la alineación también puede presionar "Imprimir las tarjetas" y luego "Registrar la alineación de las cámaras".

Una alineación registrada con una versión anterior de la tarjeta ya no cuenta. Captua lo dice en el aviso y pide imprimir las tarjetas actuales y registrar la alineación de nuevo.

## Cuando hay que ajustar una cámara {#when-a-camera-needs-adjusting}

Mientras el resultado registrado de una cámara sea "Ajustar", Captua no permite capturar en un volumen y muestra "Hay que ajustar una cámara". Las capturas de prueba sí se pueden hacer. Ajusta la cámara y pídele a un administrador que vuelva a fotografiar la tarjeta con ella. Un administrador puede presionar "Capturar de todos modos".
