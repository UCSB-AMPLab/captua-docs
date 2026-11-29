---
title: "Usuarios y roles"
url: "/guia/administracion/usuarios-y-roles/"
translationKey: "docs-administrators-users-and-roles"
docs_section: "administrators"
---

Solo un administrador puede abrir **Usuarios**. Ahí agregas a las personas que usan el equipo, le das un rol a cada una, le asignas una contraseña nueva a quien olvidó la suya y desactivas o eliminas cuentas.

## Los roles {#roles}

| Rol | Qué hace la persona |
|---|---|
| Administrador | Todo lo que hacen un operario y un revisor. Además administra los usuarios, los proyectos, la **Configuración** y el equipo. |
| Operario | Crea volúmenes y captura, prepara las cámaras y envía a revisión los volúmenes terminados. |
| Revisor | Revisa las imágenes, aprueba o rechaza registros y marca como terminados los elementos de la cola. Un revisor no captura. |

Un cuarto rol, Pruebas, es el de la única cuenta del espacio de pruebas. Esa cuenta se administra en **Configuración › Pruebas**, no en **Usuarios** (consulta [El espacio de pruebas](/guia/administracion/el-espacio-de-pruebas/)).

En un equipo en modo Fisqua, los operarios no crean volúmenes ni importan listas.

## Agregar un usuario {#adding}

1. En **Usuarios**, presiona "Nuevo Usuario".
2. Escribe un nombre de usuario y una contraseña de al menos 8 caracteres. El correo es opcional.
3. En "Asignar rol", elige el rol. Captua propone Revisor.
4. Presiona "Crear usuario".

Tú le entregas a la persona su usuario y su contraseña: Captua no envía correos. El nombre de usuario y el correo no se pueden cambiar después.

La primera vez que la persona inicia sesión, Captua le pregunta en qué idioma quiere la interfaz. La primera vez que inicia sesión en cada navegador, Captua abre el recorrido guiado.

## Cambiar un rol o desactivar una cuenta {#editing}

En la fila de la persona, abre el menú de acciones y presiona "Editar".

- **Rol:** el rol nuevo tiene efecto de inmediato. La sesión de la persona sigue abierta.
- **Estado de la cuenta:** si eliges "Inactivo", Captua cierra todas las sesiones de la persona, que ya no puede iniciar sesión. Para que pueda volver a hacerlo, elige de nuevo "Activo".

Si una persona con la cuenta desactivada intenta iniciar sesión, no ve un mensaje sobre su cuenta, sino este: "No se pudo conectar con el servidor. Puede que todavía no esté listo: espera unos segundos e intenta de nuevo."

## Asignarle una contraseña nueva a alguien {#password}

En la fila de la persona, presiona "Asignar contraseña". Al guardar, Captua cierra todas las sesiones de esa persona. La contraseña nueva se la entregas tú.

Nadie puede recuperar una contraseña desde la página de inicio de sesión. Quien recuerda su contraseña puede cambiarla en el menú de la cuenta: presiona "Cambiar contraseña".

## Eliminar un usuario {#deleting}

En la fila de la persona, presiona "Eliminar" y confirma con "Sí, eliminar". La eliminación no se puede deshacer. Si lo que quieres es que alguien no pueda iniciar sesión, desactiva la cuenta en lugar de eliminarla.

## Tu propia cuenta {#own-account}

En **Usuarios** no puedes cambiar tu propio rol, ni desactivar o eliminar tu cuenta, ni asignarte una contraseña. Otro administrador puede hacer cualquiera de esas cosas por ti. Por eso un equipo siempre tiene al menos un administrador activo.

## Sesiones y bloqueo del inicio de sesión {#sessions}

- Captua mantiene abierta la sesión de una persona hasta ocho horas después de que presione una tecla, haga clic o toque la pantalla por última vez.
- Si la persona presiona "Salir", Captua cierra su sesión en todas las pantallas donde la tenga abierta.
- Después de cinco intentos fallidos en 15 minutos, Captua rechaza durante cinco minutos los intentos con ese usuario y los que vengan de ese dispositivo. El bloqueo termina sin que nadie intervenga.

## Lo que Captua envía a Fisqua {#fisqua}

En un equipo en modo Fisqua, Captua envía a Fisqua la lista de administradores y operarios: el nombre de usuario, el rol y si la cuenta está activa. La envía después de cada cambio en **Usuarios** y al menos una vez al día. La lista no incluye a los revisores ni la cuenta de pruebas. Captua nunca envía las contraseñas. Desde Fisqua no se pueden crear cuentas.
