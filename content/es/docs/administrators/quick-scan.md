---
title: "Captura rápida para administradores"
url: "/guia/administracion/captura-rapida/"
translationKey: "docs-administrators-quick-scan"
docs_section: "administrators"
---

Con la captura rápida, una persona toma fotos de unas pocas páginas con las cámaras del equipo y se las lleva en archivos JPEG, por fuera de cualquier proyecto o volumen. Cómo se toman y se recogen las fotos se explica en [Captura rápida](/guia/operacion/captura-rapida/), en las guías de operación. Esta guía trata de lo que decide y hace un administrador: quién puede usar la captura rápida, las cuentas para visitantes, las cámaras y las fotos que nadie recogió.

## Quién puede usarla {#who-can-use-it}

En la columna "Captura rápida" de **Usuarios**, cada operario y cada administrador tiene un interruptor de captura rápida. El interruptor está desactivado hasta que lo actives. Captua aplica cada cambio de inmediato. También puedes activarlo para tu propia cuenta.

- **Los operarios y los administradores** usan la captura rápida cuando tienen el interruptor activado. En ese caso, Captua muestra **Captura rápida** en su barra lateral.
- **Las cuentas "Solo captura rápida"** usan la captura rápida sin interruptor: el rol mismo les da acceso (consulta la sección siguiente).
- **Los revisores** no pueden usar la captura rápida, y sus filas no tienen interruptor. Cuando le das el rol de revisor a un operario o a un administrador, Captua le desactiva la captura rápida.
- **La cuenta de pruebas** no puede usar la captura rápida.

Cuando le desactivas la captura rápida a una persona, ya no puede tomar fotos de captura rápida, y Captua deja de reservarle las cámaras. Si todavía tiene fotos en el equipo, Captua le sigue mostrando **Captura rápida** en la barra lateral, y la persona puede abrir la pantalla para recoger o borrar esas fotos. Allí Captua le muestra: "Un administrador te desactivó la captura rápida. Puedes recoger las fotos que ya tomaste, pero no puedes tomar más." Cuando ya no le quedan fotos, Captua ya no le da acceso a esa pantalla. Tú también puedes abrir las fotos de esa persona en **Configuración › Almacenamiento** (consulta [Las fotos de otras personas](#other-peoples-pictures)).

Captua registra cada cambio del interruptor en **Actividad del sistema**, en **Configuración › Diagnóstico**: "*administrador* cambió el acceso de *persona* a la captura rápida."

## Las cuentas "Solo captura rápida" {#quick-scan-only-accounts}

Una cuenta "Solo captura rápida" sirve para la captura rápida y para nada más. Es para una persona que no captura volúmenes. Se crea como cualquier otra cuenta (consulta [Agregar un usuario](/guia/administracion/usuarios-y-roles/#adding)): en "Asignar rol", elige "Solo captura rápida".

Con una cuenta así, una persona:

- puede abrir la pantalla de captura rápida, adonde Captua la lleva cuando inicia sesión, y las páginas de inicio de sesión. Si intenta abrir cualquier otra página, Captua la lleva a la pantalla de captura rápida;
- elige el idioma con los botones "Español" y "English";
- puede cambiar la contraseña y salir desde el menú de la cuenta;
- no tiene Ayuda, ni "Apagar el equipo" ni "Reiniciar el equipo" en el menú de la cuenta. Además, Captua rechaza cualquier solicitud de esta cuenta para apagar o reiniciar el equipo;
- no ve los proyectos, los volúmenes, **Resumen**, **Configuración** ni la pantalla de captura, y no puede cambiar qué cámara fotografía cada página.

Captua no envía a Fisqua las cuentas "Solo captura rápida": en un equipo en modo Fisqua, no están en la lista de administradores y operarios que Captua envía (consulta [Lo que Captua envía a Fisqua](/guia/administracion/usuarios-y-roles/#fisqua)).

Dale a cada persona su propia cuenta. Captua guarda una sola captura rápida por cuenta, y quienes inician sesión con una misma cuenta ven, recogen y borran las mismas fotos.

### Darle a un operario el rol "Solo captura rápida" {#changing-an-operator}

En la fila de la persona, presiona "Editar" y elige "Solo captura rápida".

- Captua saca a la persona de la lista que envía a Fisqua. En un equipo vinculado con Fisqua, Captua lo advierte en el cuadro, antes de que guardes: "Esta persona dejará de ser operario en Fisqua."
- La sesión de la persona sigue abierta. Captua aplica el rol nuevo desde su siguiente acción.
- La persona conserva sus fotos y puede seguir tomándolas y recogiéndolas.

Si más adelante vuelves a darle el rol de operario o de administrador, su interruptor de captura rápida estará desactivado. Actívalo si todavía necesita la captura rápida o si le quedan fotos por recoger.

## Lo que queda por fuera de la captura rápida {#what-quick-scan-does-not-touch}

Las fotos de captura rápida son archivos en el equipo, y nada más:

- Captua no crea para ellas ningún volumen, registro ni imagen, y no están en ningún proyecto.
- Captua no las envía a Fisqua, y nadie las revisa.
- Captua no las guarda en la copia externa.
- Cuando liberas espacio en **Configuración › Almacenamiento**, Captua solo libera el espacio de los volúmenes y no borra ninguna foto de captura rápida. Captua las borra cuando la persona las recoge o las borra, cuando tú las borras o cuando se cumple el plazo (consulta [Cuándo borra Captua las fotos](#expiry)).

Captua guarda las fotos en el disco donde guarda las capturas, así que ocupan espacio ahí. Cuando queda poco espacio, Captua no toma fotos de captura rápida, igual que no hace capturas.

## Compartir las cámaras {#sharing-the-cameras}

El equipo tiene un solo par de cámaras. Cuando una persona toma una foto de captura rápida, Captua le reserva las cámaras hasta que presione "Terminar" o hasta que pasen 10 minutos desde su última foto. Mientras tanto, Captua no deja que nadie más capture ni cambie las cámaras, y muestra este mensaje con el nombre de usuario de quien las tiene reservadas: "*usuario* está usando las cámaras para una captura rápida. Podrás capturar cuando termine o cuando lleve diez minutos sin tomar fotos."

Un operario que ve este mensaje solo puede esperar. Como administrador, tú puedes liberar las cámaras:

1. En la pantalla de captura, intenta capturar o cambiar las cámaras. Captua muestra el mensaje anterior.
2. Junto al mensaje, presiona "Liberar las cámaras". Solo los administradores tienen este botón.

Captua libera las cámaras de todas las personas que las tenían reservadas. Captua conserva sus fotos en el equipo y vuelve a reservar las cámaras para la siguiente persona que tome una foto de captura rápida. Captua lo registra en **Actividad del sistema**: "*administrador* liberó las cámaras que *persona* estaba usando para una captura rápida." Si Captua no puede liberar las cámaras, muestra "Captua no pudo liberar las cámaras. Vuelve a intentarlo."

Avísale a la persona antes de liberar las cámaras, para que no tome otra foto y vuelva a reservarlas.

## Cámaras réflex Canon configuradas en RAW {#canon-dslr-cameras-set-to-raw}

La captura rápida solo toma fotos en JPEG. En un escáner con cámaras réflex Canon, una cámara puede estar configurada para guardar archivos RAW. Para cada foto de captura rápida con una de esas cámaras, Captua:

1. lee el formato de la cámara;
2. si no es JPEG, configura la cámara en JPEG;
3. toma la foto;
4. vuelve a poner la cámara en el formato que tenía.

Si Captua no puede volver a ponerla en ese formato, registra en **Actividad del sistema** "Captua no pudo volver a poner una cámara en el formato que tenía antes de una foto de captura rápida (*cámara*)." En ese caso, la próxima vez que se conecta a la cámara, Captua la pone en el formato que tiene guardado para ella.

Para volver a poner la cámara en su formato, Captua necesita tener guardado un formato de captura para esa cámara. Si no tiene ninguno, guarda el ajuste que tiene la cámara en ese momento, siempre que sea uno de los que Captua configura (JPEG o RAW). Si la cámara no está en JPEG y Captua no puede guardar ningún formato para ella, por ejemplo porque alguien configuró en el menú de la cámara otra combinación de RAW y JPEG, Captua no toma la foto y muestra: "Todavía no se ha elegido el formato de captura de esta cámara, así que Captua no puede usarla para la captura rápida. Solo un operario o un administrador puede elegirlo, en la pantalla de captura: Controles de cámara › Formato." Para elegirlo, abre la pantalla de captura y, en "Controles de cámara", elige el formato de la cámara en "Formato".

Si Captua no puede leer el formato de la cámara, o la cámara no acepta JPEG, Captua no toma la foto y muestra: "Captua no pudo configurar una cámara en JPEG, así que no tomó ninguna foto. Revisa las cámaras y vuelve a intentarlo."

## Las fotos de otras personas {#other-peoples-pictures}

En **Configuración › Almacenamiento**, en "Capturas rápidas en este equipo", Captua muestra cada captura rápida del equipo con fotos que nadie ha recogido: de quién es, cuántas fotos tiene, cuánto espacio ocupan y hasta cuándo las guarda Captua. Junto a una captura rápida que se descargó pero no se confirmó, Captua muestra "Descargadas, sin confirmar". Solo los administradores ven esta lista.

- **Para ver las fotos,** presiona "Abrir". Captua muestra las miniaturas; presiona una para abrir la foto en tamaño completo en una pestaña nueva.
- **Para descargarlas,** presiona "Abrir" y luego "Descargar (ZIP)". Es una copia para ti: Captua no la cuenta como una descarga de la persona y no borra nada.
- **Para borrarlas,** presiona "Eliminar" en la fila de la captura rápida y luego "Eliminar" en el cuadro de confirmación. No se puede deshacer. Si en ese momento Captua está tomando una foto, no las borra y muestra "Captua todavía está tomando una foto. Espera a que termine y vuelve a intentarlo."

Captua registra en **Actividad del sistema** cada vez que abres, descargas o borras las fotos de otra persona:

- "*administrador* abrió las fotos de la captura rápida de *persona*."
- "*administrador* abrió una foto de la captura rápida de *persona*.", por cada foto que abres en tamaño completo.
- "*administrador* descargó las fotos de la captura rápida de *persona*."
- "*administrador* borró las fotos de la captura rápida de *persona*."

Si Captua no puede registrar que las abriste, no te muestra las fotos y dice: "Captua no pudo registrar en Actividad del sistema que pediste abrir estas fotos, así que no las mostró. Vuelve a intentarlo." Cuando abres aquí tus propias fotos, Captua no lo registra.

### Cuándo necesitas esta lista {#when-you-need-this-list}

En estos casos, una persona no puede abrir sus propias fotos. Captua las guarda hasta que las borres aquí, o hasta que se cumpla el plazo (consulta [Cuándo borra Captua las fotos](#expiry)). Mientras tanto, puedes abrirlas y descargarlas aquí.

- **Una cuenta desactivada.** La persona no puede iniciar sesión.
- **Una persona a la que le diste el rol de revisor.** Un revisor no tiene captura rápida.
- **Una cuenta eliminada.** Captua muestra las fotos con el nombre de usuario que tenía la cuenta, seguido de "(cuenta eliminada)". Una cuenta nueva con el mismo nombre de usuario no las recibe. Cuando eliminas una cuenta que tiene fotos en el equipo, Captua te dice en el cuadro "¿Eliminar usuario?" cuántas fotos hay y que no las borra.
- **Un operario o un administrador al que le desactivaste el interruptor** (consulta [Quién puede usarla](#who-can-use-it)).

## Cuándo borra Captua las fotos {#expiry}

Captua borra las fotos que nadie recoge:

- siete días después de la última foto de la persona;
- 24 horas después de una descarga que la persona no confirmó, en lugar de los siete días. Si la persona borra una foto después de una descarga, Captua no adelanta por eso la fecha en que borra las demás.

Captua solo cuenta el tiempo en que está funcionando. No cuenta el tiempo con el equipo apagado, ni el tiempo en que Captua no puede acceder al disco donde están las fotos, como un disco externo que no está montado. La fecha que muestra Captua es la fecha más temprana en que puede borrarlas. Captua revisa una vez por hora qué fotos tiene que borrar.

Captua registra en **Actividad del sistema**:

- cada borrado: "Captua borró las fotos de la captura rápida de *persona*: nadie las recogió a tiempo."
- las fotos que ya debía borrar pero que están en un disco al que Captua no puede acceder en ese momento: "Captua no borró en la fecha prevista las fotos de la captura rápida de *persona*: están en un disco distinto del que usa ahora para guardar las capturas." Captua las borra cuando vuelve a tener acceso a ese disco.
- las fotos cuya carpeta no está donde Captua la espera: "Captua no borró las fotos de la captura rápida de *persona*: la carpeta donde deberían estar no es la que Captua espera encontrar."
- un borrado que falló: "Captua no pudo borrar las fotos de captura rápida que nadie recogió a tiempo." Captua vuelve a intentarlo en la siguiente revisión.

## Después de una reversión o de restaurar la base de datos {#after-a-rollback}

Después de una reversión, o después de restaurar la base de datos desde una copia, el equipo puede quedar con una base de datos más antigua que algunas fotos de captura rápida. Las fotos siguen en el disco, pero la base de datos restaurada no tiene ninguna información sobre ellas.

- **Fotos tomadas después de la copia, en una captura rápida que sí está en la base de datos.** Captua no las muestra, no las incluye en el ZIP ni en la copia a la memoria USB, y no las cuenta en **Configuración › Almacenamiento**. Cuando Captua borra la captura rápida — porque la persona la recogió o la borró, porque tú la borraste o porque se cumplió el plazo —, borra también estas fotos.
- **Una captura rápida completa que se inició después de la copia.** Captua no la muestra en ninguna parte. La primera vez que Captua encuentra la carpeta de esa captura rápida en su revisión de cada hora, empieza a contar. Después de siete días de funcionamiento, Captua borra las fotos de la carpeta y registra en **Actividad del sistema**: "Captua borró unas fotos antiguas de captura rápida guardadas en una carpeta que no corresponde a ninguna captura rápida del equipo."

Hasta entonces, los archivos están en la carpeta `.captua-quick-scan`, dentro de la carpeta donde Captua guarda los proyectos, cada captura rápida en una carpeta propia cuyo nombre tiene 32 letras y dígitos.
