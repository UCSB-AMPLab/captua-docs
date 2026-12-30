---
title: "Liberar espacio en la tarjeta"
url: "/guia/operacion/liberar-espacio/"
translationKey: "docs-operators-freeing-space"
docs_section: "operators"
---

Captua guarda las imágenes en la tarjeta de memoria del equipo, y cada captura ocupa espacio en ella. Cuando un volumen ya está completo en la copia externa (la copia que se conserva fuera del equipo), puedes quitar de la tarjeta las imágenes de ese volumen para liberar espacio. Pueden hacerlo los operarios y los administradores.

## Qué pasa cuando liberas espacio {#what-happens-when-you-free-space}

Captua quita de la tarjeta los archivos del volumen que ya están verificados en la copia externa: las imágenes y las vistas previas de las capturas en RAW. No quita nada que no esté allí.

- Las imágenes siguen guardadas en la copia externa.
- Captua conserva en el equipo la miniatura de cada imagen, de 600 píxeles en su lado más largo, y una vista previa reducida, de 1.600 píxeles en su lado más largo. Puedes seguir consultando el volumen y revisando sus páginas.
- Más adelante, un administrador puede restaurar las imágenes en la tarjeta. Solo un administrador puede hacerlo.

## Cuándo hacerlo {#when-to-do-it}

Captua te avisa en "Por resolver", en la pantalla **Resumen**, cuando queda poco espacio, y te dice cuánto puedes liberar.

Libera espacio antes de que la tarjeta esté llena. Cuando solo queda el espacio que Captua necesita para funcionar, Captua no hace más capturas hasta que liberes espacio.

## Pasos {#steps}

1. Abre **Configuración › Almacenamiento**. En "Volúmenes con espacio por liberar", Captua muestra los volúmenes que ya tienen todos sus archivos verificados en la copia externa, de mayor a menor espacio por liberar.

   ![La lista de volúmenes con espacio por liberar, en Configuración › Almacenamiento](/images/docs/freeing-space/storage-list.png)

2. Presiona "Liberar espacio" junto al volumen. En "Espacio en la tarjeta", Captua te explica qué va a hacer. Luego presiona "Liberar espacio en la tarjeta".

   ![El primer paso de la ventana "Espacio en la tarjeta"](/images/docs/freeing-space/dialog.png)

3. Captua revisa el volumen y, en "¿Liberar espacio en la tarjeta?", te dice cuántos archivos va a quitar y cuánto espacio ocupan. Lee el mensaje y presiona "Liberar espacio".

   ![La confirmación, con el número de archivos y el espacio que ocupan](/images/docs/freeing-space/confirmation.png)

4. Espera. Antes de quitar cada archivo, Captua vuelve a comparar su checksum con el de la copia externa, y puede tardar varios minutos en hacerlo. Puedes cerrar la ventana: Captua sigue trabajando.
5. Cuando termina, Captua muestra "Captua terminó de liberar espacio" y te dice cuántos archivos quitó.

   ![El resultado: Captua terminó de liberar espacio](/images/docs/freeing-space/result.png)

Si necesitas más espacio, repite los pasos con el siguiente volumen de la lista.

## Con qué volúmenes empezar {#which-volumes-to-start-with}

El primer volumen de la lista es el que más espacio tiene por liberar. Antes de liberar el espacio de un volumen, fíjate en si alguien te pidió conservarlo: si un administrador te pidió dejarlo en el equipo, no liberes su espacio.

Captua no libera el espacio de un volumen que tiene registros que no se han enviado a revisión, y por eso no lo pone en la lista. Debajo de la lista, Captua te dice cuántos volúmenes dejó fuera por esa razón, por ejemplo: "Captua deja fuera de la lista 1 volumen porque tiene registros que no se han enviado a revisión. Puedes liberar su espacio después de enviarlos."

Si ves ese mensaje, envía a revisión los registros nuevos de esos volúmenes, como se indica en [Enviar un volumen terminado a revisión](/guia/operacion/tarjeta/#sending-a-finished-volume-for-review), en la guía rápida. Después de enviarlos, puedes liberar su espacio. Para decidir qué volúmenes deja fuera, Captua cuenta solo los registros capturados que están listos para enviar, no los rechazados que todavía no se han recapturado.

## Desde la página del volumen {#from-the-volumes-page}

También puedes liberar el espacio de un volumen desde su página. Junto a la línea de la copia externa hay un botón de tres puntos, "Espacio en la tarjeta". Ábrelo y presiona "Liberar espacio en la tarjeta". Los pasos siguientes son los mismos.

Si el volumen tiene registros que no se han enviado a revisión, Captua no libera su espacio y muestra: "Este volumen tiene registros que no se han enviado a revisión. Primero envíalos a revisión y después libera espacio."

Después de liberar el espacio, Captua muestra en la línea de la copia externa cuántos archivos del volumen ya no están en la tarjeta.

![La página de un volumen después de liberar su espacio](/images/docs/freeing-space/volume-freed.png)

## Si la lista está vacía {#if-the-list-is-empty}

Cuando ningún volumen tiene todos sus archivos verificados en la copia externa, Captua muestra "Por ahora ningún volumen tiene espacio por liberar. Se puede liberar el espacio de un volumen cuando todos sus archivos están verificados en la copia externa."

Si debajo de ese mensaje Captua te dice que dejó volúmenes fuera de la lista, envía primero sus registros a revisión (consulta [Con qué volúmenes empezar](#which-volumes-to-start-with)). Si no, avísale a un administrador.

## Si necesitas ver una imagen que ya no está en la tarjeta {#if-you-need-to-see-an-image-that-is-no-longer-on-the-card}

En un volumen del que liberaste espacio, Captua no muestra las imágenes en tamaño completo, sino la vista previa reducida de cada una, con el rótulo "Vista previa reducida (1.600 px)". Sobre la imagen, Captua muestra "Imagen guardada en la copia externa".

Si necesitas ver una imagen en tamaño completo, presiona "Volver a descargar en tamaño completo". Pueden hacerlo los administradores y los operarios, en un equipo que pueda leer la copia externa. Mientras descarga la imagen de la copia externa, Captua muestra "Descargando en tamaño completo…" en el botón. Luego muestra la imagen en tamaño completo, con el rótulo "Tamaño completo temporal", y la conserva en el equipo durante 24 horas desde la descarga. Pasadas las 24 horas, la quita del equipo y vuelve a mostrar la vista previa reducida. El espacio del volumen sigue liberado.

- Si Captua muestra "No hay suficiente espacio libre en el equipo para descargar la imagen en tamaño completo.", primero libera espacio.
- Si Captua muestra "Se están descargando otras imágenes. Vuelve a intentarlo en un momento.", espera y presiona el botón de nuevo.
- Si Captua muestra "No se pudo descargar la imagen en tamaño completo. Vuelve a intentarlo más tarde.", inténtalo más tarde.

Para volver a tener en la tarjeta todas las imágenes de un volumen, pídele a un administrador que lo restaure.
