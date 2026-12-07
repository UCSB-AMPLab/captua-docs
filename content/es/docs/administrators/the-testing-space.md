---
title: "El espacio de pruebas"
url: "/guia/administracion/el-espacio-de-pruebas/"
translationKey: "docs-administrators-the-testing-space"
docs_section: "administrators"
---

El espacio de pruebas es una cuenta compartida para practicar y hacer ensayos. Con ella, una persona puede crear proyectos y volúmenes y capturar en ellos sin tocar el trabajo real. Los proyectos y volúmenes de pruebas se quedan en el equipo: Captua nunca los envía a Fisqua ni a la copia externa. Captua elimina cada volumen de pruebas cuando se cumple un número fijo de días desde su última captura.

Un equipo tiene una sola cuenta de pruebas, en cualquiera de sus modos. Varias personas pueden usarla al mismo tiempo.

## Activarlo {#switching-on}

Solo un administrador puede abrir **Configuración › Pruebas**.

1. Escribe un usuario y una contraseña para la cuenta de pruebas.
2. En "Días sin capturas nuevas antes de que Captua elimine un volumen de pruebas", escribe un número entero de 1 a 365. Captua propone 30.
3. Presiona "Activar".

Entrégales el usuario y la contraseña a las personas que van a practicar. Esas personas inician sesión con ellos como con cualquier otra cuenta, y para salir presionan "Salir".

## Qué ve una persona en el espacio de pruebas {#inside}

- La etiqueta "Pruebas" junto al nombre de la cuenta y en la barra superior de la pantalla de captura.
- En la barra lateral, solo **Resumen**, **Proyectos** y **Configuración**. En **Configuración**, solo **Red**, **Idioma** y **Energía**.
- En **Resumen**, el título "Espacio de pruebas" y el botón "Ir a Proyectos".
- En cada volumen de pruebas, la fecha en que Captua lo va a eliminar.

En el espacio de pruebas una persona puede:

- crear proyectos y elegir entre "Solo JPEG" y "RAW y JPEG";
- crear volúmenes y capturar en ellos;
- descargar las imágenes o copiar un volumen de pruebas a una memoria USB con formato FAT32 o exFAT;
- eliminar los volúmenes y proyectos de pruebas.

Ahí una persona no puede cambiar la configuración de las cámaras, enviar un volumen a revisión, revisar, exportar ni importar una lista. Nada pasa del espacio de pruebas al trabajo real ni viceversa.

## Qué ven los demás {#others}

Los operarios y los revisores nunca ven los proyectos ni los volúmenes de pruebas. Como administrador, en **Configuración › Pruebas** ves cuántos proyectos y volúmenes de pruebas hay. En **Usuarios**, la cuenta de pruebas tiene la etiqueta "Pruebas" y no tiene acciones.

## Cambiar la cuenta o el plazo {#changing}

En **Configuración › Pruebas**:

- Para cambiar el número de días, presiona "Guardar plazo". Captua corre la fecha de eliminación de cada volumen de pruebas que ya existe tantos días como hayas sumado o restado al plazo.
- Para cambiar el usuario, presiona "Cambiar nombre de usuario".
- Para cambiar la contraseña, presiona "Guardar contraseña nueva". Captua cierra la sesión de quienes estén usando la cuenta de pruebas.

La contraseña de la cuenta de pruebas solo se asigna aquí. No se puede cambiar desde el menú de la cuenta ni desde **Usuarios**.

## El espacio reservado para el trabajo real {#reserve}

En "Espacio libre reservado para el trabajo real, en GB", escribe un número entero de 1 a 10000 y presiona "Guardar reserva". Captua propone 20. Cuando el espacio libre del equipo baja de esa cifra, Captua no permite capturar en los volúmenes de pruebas ni crear volúmenes de pruebas nuevos. El trabajo real no se ve afectado.

## Eliminar el trabajo de pruebas {#removing}

- **Sin que nadie intervenga:** una vez por hora, Captua elimina los volúmenes de pruebas cuya fecha ya pasó y los proyectos de pruebas vacíos cuya antigüedad supera el plazo. Lo sigue haciendo aunque el espacio de pruebas esté desactivado.
- **De inmediato:** presiona "Vaciar el espacio de pruebas" y confirma con "Vaciar ahora". Captua elimina todos los proyectos y volúmenes de pruebas, con sus imágenes. La cuenta y la configuración se conservan. Esta acción no se puede deshacer. Si en ese momento alguien está capturando en un volumen, Captua no lo elimina.

## Desactivarlo {#switching-off}

Presiona "Desactivar" y confirma con "Desactivar el espacio de pruebas". Nadie puede volver a iniciar sesión con la cuenta de pruebas, y Captua cierra todas las sesiones abiertas con ella. Los proyectos y volúmenes de pruebas se conservan hasta que pasen sus fechas de eliminación. Si presionas "Activar", la misma cuenta vuelve a estar activa.
