---
title: "Revisar un volumen"
url: "/guia/revision/revisar-un-volumen/"
translationKey: "docs-reviewers-reviewing-a-volume"
docs_section: "reviewers"
---

Esta página es para cuando revisas en el propio equipo. Si el equipo está en modo Fisqua, revisas en Fisqua.

## Encontrar los volúmenes por revisar {#find-the-volumes-to-review}

Puedes revisar los registros que un operario envió a revisión. Busca sus volúmenes en uno de estos tres lugares:

- **Resumen.** En "Digitalizaciones en curso", elige "Tablero". Captua agrupa los volúmenes por etapa: "En captura", "Por recapturar", "En revisión" o "Aprobado". En "En revisión" ves los volúmenes que tienen registros por revisar. Presiona "Revisar" en un volumen para abrirlo.
- **Volúmenes.** Elige "En revisión" en "Etapa" y presiona la fila de un volumen. Si los volúmenes de este equipo están agrupados por proyecto, presiona **Proyectos** y luego la fila del proyecto: ahí ves la etapa de cada volumen.
- **Cola.** En cada elemento de la cola ves la etapa de su volumen.

Si el operario envió solo una parte de un volumen, Captua lo deja en "En captura" hasta que todos sus registros estén en revisión. Aun así puedes abrirlo y revisar los registros que ya envió.

## Mirar los registros {#look-at-the-records}

En la página del volumen puedes elegir cómo ver los registros: "Vista lista", "Vista cuadrícula" o "Vista libro".

- En "Vista cuadrícula" ves una tarjeta por registro, con su estado. Para ver solo los registros en un estado, por ejemplo "En revisión", presiona "Filtros" y elígelo en "Filtrar por estado:".
- Presiona una fila o una tarjeta y Captua abre ese registro en "Vista libro", con las dos páginas una al lado de la otra.

En "Vista libro":

- Usa los botones de zoom para mirar de cerca: "Acercar", "Alejar", "Ajustar pantalla" y "Tamaño real (1:1)". Captua acerca y desplaza las dos páginas a la vez.
- Presiona "Anterior" o "Siguiente" para pasar de un registro a otro, o presiona una miniatura en la tira que está debajo de las imágenes.
- Lee el rótulo que está debajo de cada imagen para saber qué página es: "Cámara derecha · par/verso" o "Cámara izquierda · impar/recto".

Captua te muestra las imágenes vigentes de cada registro. Si un operario recapturó un registro, ves la recaptura.

## Qué significan las marcas de un registro {#what-the-marks-on-a-record-mean}

- **Estado:** "Capturado" (todavía no se envió a revisión), "En revisión", "Aprobado" o "Rechazado".
- **"Par de páginas sin capturar" y "Página sin capturar":** el operario todavía tiene que capturar un par de páginas o una página.
- **"Cerrado":** un operario comprobó en el volumen que ahí no había nada que capturar. Captua muestra, debajo del registro, el motivo que eligió el operario y la nota que escribió.
- **"Pendiente de recaptura":** un revisor (tú u otro) rechazó el registro y el operario todavía no lo ha recapturado.

## Exportar o descargar el volumen {#export-or-download-the-volume}

En la página del volumen, presiona el ícono de la caja de archivo, en la barra de la derecha. Captua abre "Exportar o descargar" y te muestra lo que puedes obtener del volumen.

- **"Paquete de archivo (BagIt)"** es la versión final del volumen: las imágenes, sus *checksums* y un manifiesto. Puedes obtenerlo solo cuando todos los registros estén aprobados; mientras tanto, Captua lo marca "Requiere todos aprobados". Si lo eliges cuando todavía hay registros sin aprobar, Captua muestra "Aún no se puede exportar" y la lista de esos registros.
- **"Imágenes (ZIP)"** contiene solo los archivos de imagen. Puedes descargarlo en cualquier momento.
- **"Manifiesto de captura (Fisqua)"** es un archivo para Fisqua. Lo usa un administrador; para revisar no lo necesitas.

Para exportar el paquete de archivo:

1. Presiona "Paquete de archivo (BagIt)". Captua arma el paquete y muestra el avance.
2. Cuando Captua muestre "Exportación completada", presiona "Descargar ZIP". El navegador guarda el archivo en el computador que estás usando.

Si Captua dice que algunos archivos del volumen están guardados en la copia externa y que no puede armar el paquete, avísale a un administrador, que puede devolver los archivos al equipo.
