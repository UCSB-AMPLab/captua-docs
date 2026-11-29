---
title: "Configurar un equipo nuevo"
url: "/guia/administracion/configurar-un-equipo-nuevo/"
translationKey: "docs-administrators-setting-up-a-new-unit"
docs_section: "administrators"
---

Un equipo nuevo no tiene cuentas. La primera vez que alguien abre Captua en él, Captua muestra la configuración inicial, que tiene tres pasos: el idioma, la cuenta del administrador y la red. El hardware y los scripts de instalación se explican en [Instalación](/guia/instalacion/).

## Dónde hacerla {#where}

Si el equipo tiene pantalla propia, haz la configuración inicial ahí. En esa pantalla, Captua solo te pide los datos de la cuenta.

Desde otro dispositivo conectado a la misma red, abre `http://captua.local`. En ese caso, Captua te pide además el token de arranque del equipo. Cada equipo tiene su propio token, que se genera la primera vez que se enciende el equipo y se guarda en su archivo de configuración. Solo puede leer ese archivo quien tenga acceso al equipo por terminal.

Para leer el token, conéctate al equipo por SSH y ejecuta:

```bash
grep '^BOOTSTRAP_TOKEN=' /home/pi/captua/.env
```

Si el equipo tiene una versión de Captua anterior a la 0.3.3, la carpeta es `/home/pi/dtk`. El token es el texto que sigue al signo igual.

## Paso 1: el idioma {#language}

Elige "Get started in English" o "Empezar en español". El idioma que elijas será:

- el idioma del resto de la configuración inicial;
- el idioma de tu cuenta;
- el idioma del equipo, que es el de la página de inicio de sesión.

Un administrador puede cambiar después el idioma del equipo en **Configuración › Idioma**. Las demás personas eligen su idioma la primera vez que inician sesión.

## Paso 2: la cuenta del administrador {#account}

Escribe:

- "Usuario": al menos 3 caracteres.
- "Correo electrónico": opcional.
- "Contraseña" y "Confirmar contraseña": al menos 8 caracteres.
- "Token de arranque": solo si no estás en la pantalla del propio equipo.

Luego presiona "Crear cuenta de administrador". Captua crea la cuenta con el rol de administrador e inicia tu sesión.

El usuario y el correo no se pueden cambiar después. La contraseña sí: en el menú de la cuenta, presiona "Cambiar contraseña".

Si presionas "Cambiar el idioma", vuelves al paso 1 y pierdes lo que hayas escrito.

## Paso 3: la red {#network}

Captua muestra los mismos controles que hay en **Configuración › Red**. Conecta aquí el equipo a una red Wi-Fi o presiona "Configurar más tarde". Para capturar y revisar no hace falta conexión a internet; para la copia externa y el envío a Fisqua, sí.

Si presionas "Continuar" o "Configurar más tarde", Captua te lleva a **Resumen**. En tu primera visita, Captua abre el recorrido guiado.

## Lo que queda por configurar {#later}

Durante la configuración inicial, Captua guarda el idioma y la cuenta y activa "Pedir fotos de la tarjeta de color" (un administrador puede desactivar esa opción en **Configuración › Cámaras**). Todo lo demás se define en **Configuración**:

- **Modo del equipo**, incluido el vínculo con Fisqua
- **Almacenamiento**
- **Cámaras**, incluido el tipo de cámara
- la tecla de captura

En **Usuarios**, agrega a las demás personas que van a usar el equipo (consulta [Usuarios y roles](/guia/administracion/usuarios-y-roles/)).

## Si la configuración inicial se interrumpe {#interrupted}

- **Antes de que la cuenta quede creada:** no se guarda nada. Abre de nuevo la dirección del equipo y empieza desde el paso 1.
- **Después de que la cuenta quede creada:** la cuenta está completa. Inicia sesión con ella y configura la red en **Configuración › Red**.
- **"Captua no recibió respuesta del equipo, así que no sabe si la cuenta quedó creada."** Presiona "Comprobar si la cuenta quedó creada". Captua inicia tu sesión o vuelve a mostrar el formulario.
- **"Este equipo ya tiene una cuenta, pero no es la que escribiste."** Otra persona terminó la configuración inicial antes que tú. Pídele que te agregue como usuario.

Cuando un equipo ya tiene una cuenta y abres la dirección de la configuración inicial, Captua te lleva a la página de inicio de sesión.
