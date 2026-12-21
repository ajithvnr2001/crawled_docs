---
url: https://docs.comfy.org/es/installation/desktop/usage/settings/
title: Configuraciones de Comfy Desktop - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:33.324718+00:00
---

# Configuraciones de Comfy Desktop - ComfyUI

> Source: https://docs.comfy.org/es/installation/desktop/usage/settings/

## En esta página

Volver arriba

  * Abrir Configuraciones de Escritorio
  * Configura tus preferencias
    * Activar las funciones beta
  * Actualizar Comfy Desktop
    * Dejar que las actualizaciones se instalen solas
    * Actualizar desde la barra lateral
    * Buscar actualizaciones por tu cuenta
  * Elegir carpetas compartidas y la ubicación de instalación
  * Configurar espejos y aceleración por hardware
    * Mantener la caché de descargas
  * Encontrar el registro de la aplicación



Guía de uso

# Configuraciones de Comfy Desktop

Copiar páginaCopiar página

Configuración global, configuración de proxy/espejo y ubicaciones de datos

Copiar páginaCopiar página

Comfy Desktop ejecuta tus builds de ComfyUI, y las **Configuraciones de Escritorio** reúnen las opciones que aplican a todos ellos a la vez, como las carpetas compartidas de modelos o el espejo que usan las descargas de paquetes. Las configuraciones de un build individual, como sus propias carpetas o sus Argumentos de inicio, están en la página de ese build. Usa **Configuraciones de Escritorio** para actualizar Comfy Desktop, elegir carpetas compartidas y la Ubicación de Instalación predeterminada, configurar espejos y la Caché de Descargas, activar funciones beta y encontrar el registro de la Aplicación.

## Abrir Configuraciones de Escritorio

  * En la parte inferior de la **barra lateral** , haz clic en **Configuraciones**. En una ventana que ejecuta ComfyUI, también puedes abrir el **Menú** de la **barra de título** y seleccionar **Configuraciones de Escritorio**. Consulta [Desplázate por Comfy Desktop](https://docs.comfy.org/es/installation/desktop/usage/overview#conoce-la-barra-lateral) para la **barra lateral** y la **barra de título**.

![La página Builds, numerada: 1 la fila Configuraciones en la parte inferior de la barra lateral](https://mintcdn.com/dripart/VgVj9PWTjJAhxTSz/images/desktop/usage/comfy_desktop_settings_00_menu.png?fit=max&auto=format&n=VgVj9PWTjJAhxTSz&q=85&s=1ca90eb3afd8fabee78ce798ee9463de)

  1. **Configuraciones** : abre la ventana de configuraciones de toda la aplicación.

La ventana **Configuraciones de Escritorio** tiene cinco pestañas a su izquierda: **Preferences** , **Updates** , **Folders** , **Advanced** y **Logs**. Haz clic en una pestaña para cambiar a ella.

## Configura tus preferencias

La pestaña **Preferences** establece el idioma de la aplicación, la página en la que se abre una ventana nueva y cómo se comporta Comfy Desktop al cerrar ventanas o al iniciar builds. ![Ventana Desktop settings con las pestañas numeradas: 1 Preferences, 2 Updates, 3 Folders, 4 Advanced, 5 Logs, con la pestaña Preferences abierta en Language, el selector Start page, los interruptores de comportamiento \(incluido Comfy Agent\), Privacy y Community](https://mintcdn.com/dripart/Lhhx61EabOlTN1j6/images/desktop/usage/comfy_desktop_settings_01_preferences.png?fit=max&auto=format&n=Lhhx61EabOlTN1j6&q=85&s=b69373697abe0953c7ec317d3b75d5fe)

  1. **Preferences** (preferencias)
  2. **Updates** (actualizaciones)
  3. **Folders** (carpetas)
  4. **Advanced** (avanzado)
  5. **Logs** (registros)


  * **Language** : el idioma de Comfy Desktop. Selecciona **English** o **简体中文**.

En **App behavior** :

Configuración| Predeterminado| Qué hace  
---|---|---  
**Start page**| **Home**|  La página en la que se abre una ventana nueva: **Home** , **Builds** , **Apps** o **Assets**.  
**Open ComfyUI in a new window**|  Activado| Abre ComfyUI en su propia ventana cuando inicias un build. Si se desactiva, ComfyUI se abre en esta ventana.  
**Confirm before closing a window**|  Desactivado| Pregunta antes de cerrar una ventana cuando eso detiene ComfyUI o cierra Comfy Desktop.  
**Warn before running multiple builds**|  Activado| Muestra una advertencia antes de que inicies otro build local de ComfyUI mientras uno está en ejecución o iniciándose.  
**Hide Cloud from the build picker**|  Desactivado| Oculta la fila de Comfy Cloud de **Home**. Comfy Cloud sigue funcionando y puedes desactivar el interruptor de nuevo en cualquier momento.  
**Comfy Agent**|  Activado| Inicia ComfyUI con Comfy Agent cuando está disponible para ti. Se aplica la próxima vez que inicies ComfyUI. Consulta [Empezar con Comfy Agent](https://docs.comfy.org/es/agent-tools/in-app-agent-installation).  
  
**Comfy Agent** está activado de forma predeterminada. Si lo desactivas, Comfy Desktop añade `--disable-agent` al iniciar un build local, de modo que ComfyUI se ejecuta sin Comfy Agent aunque la función esté disponible en tu cuenta. En **Privacy** :

  * **Share anonymous usage telemetry** : envía datos de uso anónimos. El interruptor aparece activado hasta que lo desactives.
  * **Opt-in to beta features** : permite que Comfy Desktop active funciones beta de ComfyUI en tus builds. Consulta Activar las funciones beta.

En **Community** , la tarjeta **Comfy Desktop** abre el [repositorio de Comfy Desktop en GitHub](https://github.com/Comfy-Org/Comfy-Desktop).

### Activar las funciones beta

Con **Opt-in to beta features** activado, ayudas a probar funciones de ComfyUI antes de que se publiquen. Cuando el interruptor está activado, Comfy Desktop puede agregar uno de estos argumentos de inicio al iniciar un build en esta computadora: `--enable-asset-hashing`, `--disable-assets` o `--enable-agent`. Agrega un argumento solo cuando la versión de ComfyUI del build lo admite. Si ya estableciste ese argumento o su opuesto en los argumentos de inicio del build, Comfy Desktop deja los tuyos tal como están. Si nunca cambiaste el interruptor, este sigue tu respuesta a **Help improve Comfy by sharing anonymous usage data.** durante la configuración. Para activarlo:

  1. En la pestaña **Preferences** , activa **Opt-in to beta features**.
  2. Si el interruptor no se activa, confirma primero el uso compartido de datos: desactiva **Share anonymous usage telemetry** y vuelve a activarlo. Después activa **Opt-in to beta features**.

Cuando un build se inicia con una función beta, un aviso en su **barra de título** dice **A beta feature is on** o **The beta is on**. Haz clic en **Got it** para cerrarlo, o en **Settings** para abrir esta pestaña en el interruptor de beta. Cuando una función beta está desactivada para un build, el aviso dice **A beta feature is off** o **The beta is off**. Para ver qué argumentos agregó una función beta, abre la [pestaña **Startup arguments** del build](https://docs.comfy.org/es/installation/desktop/usage/build-startup-arguments#establecer-los-argumentos-de-inicio) y haz clic en la píldora **+N beta**. Enumera los argumentos en **Added for this session** o **Eligible for next launch** , y **Manage beta features** abre esta pestaña en el interruptor de beta.

## Actualizar Comfy Desktop

Comfy Desktop busca actualizaciones de sí mismo 2 segundos después de iniciarse y luego cada 10 minutos. Comfy Desktop no tiene un canal de actualización que elegir. El canal de actualización en la página de una compilación corresponde a ComfyUI en esa compilación: consulta [Actualizar ComfyUI](https://docs.comfy.org/es/installation/desktop/usage/build-management#actualizar-comfyui).

En Linux, cómo se actualiza Comfy Desktop depende de si instalaste el paquete `.deb`, el AppImage o una copia del código fuente. Consulta [Actualizar en Linux](https://docs.comfy.org/es/installation/desktop/install#instalar-comfy-desktop-para-tu-sistema-operativo).

### Dejar que las actualizaciones se instalen solas

**Automatically install Desktop updates** en la pestaña **Updates** está activado de forma predeterminada. Cuando una búsqueda encuentra una actualización, Comfy Desktop la descarga y la instala:

  * En macOS y Linux, cuando sales de Comfy Desktop.
  * En Windows, la próxima vez que inicies Comfy Desktop.

Cuando el interruptor está desactivado, una actualización solo se instala cuando haces clic en **Update & restart**.

### Actualizar desde la barra lateral

Cuando una actualización necesita que hagas algo, un botón en la parte inferior de la **barra lateral** dice qué hará, con la versión al lado:

Botón| Cuándo aparece| Haz clic para  
---|---|---  
**Update Desktop**|  Hay una actualización disponible y **Automatically install Desktop updates** está desactivado.| Abrir el diálogo **Desktop update available**. Haz clic en **Download**.  
**Restart to update**|  La actualización ya se descargó y espera un reinicio.| Abrir el diálogo **Comfy Desktop is ready**. Haz clic en **Update & restart** para reiniciar y aplicar la actualización.  
  
El botón permanece oculto mientras no hay nada que hacer. Con **Automatically install Desktop updates** activado, la actualización se descarga sin un botón en la barra lateral y su progreso aparece en la pestaña **Updates**.

### Buscar actualizaciones por tu cuenta

  1. Abre **Desktop settings** y haz clic en la pestaña **Updates**.
  2. Haz clic en **Check for updates**.
  3. Si la pestaña dice **Update available** , haz clic en **Download**.
  4. Cuando la pestaña diga **Update ready to install** , haz clic en **Update & restart**.

Comfy Desktop se reinicia con la actualización. La actualización se completó cuando la pestaña **Updates** dice **Comfy Desktop is up to date** y **Installed** muestra la versión que descargaste. ![Pestaña Updates que indica Comfy Desktop is up to date, Installed v1.2.5 y Last checked Just now, numerada: 1 la línea de estado con la versión instalada y la última comprobación, 2 Check for updates, 3 Automatically install Desktop updates](https://mintcdn.com/dripart/Lhhx61EabOlTN1j6/images/desktop/usage/comfy_desktop_settings_02_updates.png?fit=max&auto=format&n=Lhhx61EabOlTN1j6&q=85&s=68d2ccae5a258a7e397617a227930804)

  1. **Comfy Desktop is up to date** e **Installed** : la línea de estado y la versión de la aplicación que ejecutas ahora. **Last checked** indica cuándo se hizo la última comprobación. Cuando una comprobación encuentra una actualización, la línea dice **Update available** en su lugar.
  2. **Check for updates** : ejecuta una comprobación de inmediato. Comfy Desktop también comprueba por su cuenta, 2 segundos después de iniciarse y luego cada 10 minutos.
  3. **Automatically install Desktop updates** : activado de forma predeterminada. Consulta Dejar que las actualizaciones se instalen solas.



## Elegir carpetas compartidas y la ubicación de instalación

Las carpetas compartidas permiten que cada compilación use los mismos modelos, entradas y salidas, así descargas un modelo una sola vez en lugar de una vez por cada compilación. La pestaña **Folders** establece estas carpetas y la carpeta donde Comfy Desktop sugiere colocar las compilaciones que creas. ![Pestaña Folders, numerada: 1 Default install location, 2 Shared folders, 3 una fila de carpeta con su ruta, 4 Use for downloads y la etiqueta Downloads, 5 Add models folder, 6 Remove Comfy Desktop data](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_03_storage.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=b433115ca7a82577d3431ce5dccdff46)

  1. **Default install location** : la carpeta principal que Comfy Desktop sugiere cuando creas una compilación. Cambiarla no mueve las compilaciones existentes.
  2. **Shared folders** : una sola lista de carpetas **Models** , **Input** y **Output**. Cada compilación las usa de forma predeterminada. Para cambiar eso en una compilación concreta, consulta [Elegir qué carpetas usa la compilación](https://docs.comfy.org/es/installation/desktop/usage/build-folders#elegir-qu%C3%A9-carpetas-usa-la-compilaci%C3%B3n).
  3. **Fila de carpeta** : haz clic en la ruta para abrir la carpeta, o en el icono de carpeta para elegir otra.
  4. **Use for downloads** y la etiqueta **Downloads** : la fila de modelos donde se guardan las descargas. Consulta [Dónde se guardan las descargas](https://docs.comfy.org/es/installation/desktop/usage/downloads#d%C3%B3nde-se-guardan-las-descargas).
  5. **Add models folder** : añade otra carpeta de modelos que todas las compilaciones usan de forma predeterminada.
  6. **Remove Comfy Desktop data** : en macOS y Linux, elimina los registros, las cachés y los archivos temporales de la aplicación antes de desinstalarla. Consulta [Desinstalar Comfy Desktop en macOS](https://docs.comfy.org/es/installation/desktop/install#desinstalar-comfy-desktop) o [eliminar los datos restantes en Linux](https://docs.comfy.org/es/installation/desktop/install#desinstalar-comfy-desktop).

Para administrar las carpetas de modelos compartidas:

  * **Agregar una carpeta de modelos** : haz clic en **Add models folder** y elige la carpeta.
  * **Elegir dónde se descargan los modelos** : en una fila de **Models** , haz clic en **Use for downloads**. Esa fila pasa a llevar la etiqueta **Downloads**. Una compilación puede elegir su propia carpeta de descargas. Consulta [Dónde se guardan las descargas](https://docs.comfy.org/es/installation/desktop/usage/downloads#d%C3%B3nde-se-guardan-las-descargas).
  * **Eliminar una carpeta de modelos** : haz clic en el menú **⋯** de la fila, selecciona **Remove** y confirma. Los archivos permanecen en el disco. La carpeta con la etiqueta **Downloads** no tiene menú **⋯** , así que primero elige otra carpeta de descargas. No puedes eliminar las filas **Input** y **Output**.

De forma predeterminada, las carpetas son:

Carpeta| macOS y Linux| Windows  
---|---|---  
**Default install location**| `~/ComfyUI-Installs`| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs`  
Carpetas compartidas **Models** , **Input** , **Output**| `~/ComfyUI-Shared/models`, `input`, `output`| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared\models`, `input`, `output`  
  
En Windows, si tu carpeta de usuario ya tenía `ComfyUI-Installs` o `ComfyUI-Shared`, Comfy Desktop sigue usando esas. Si instalaste Comfy Desktop en una unidad distinta de la unidad del sistema, las carpetas están en `<drive>:\Comfy-Desktop`.

## Configurar espejos y aceleración por hardware

Si las descargas desde pypi.org o github.com son lentas en tu región, configura Comfy Desktop para que use un espejo en la pestaña **Advanced**. ![Pestaña Advanced, numerada: 1 PyPI mirror URL, 2 Use Chinese mirrors \(Git & PyPI\), 3 Use hardware acceleration, 4 Cache](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_04_advanced.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=a7c7c0f6eb763ae5322388de52e25e2f)

  1. **PyPI mirror URL** : un índice de paquetes de Python, como `https://mirrors.aliyun.com/pypi/simple/`. Comfy Desktop instala los paquetes de Python desde este índice y usa pypi.org como índice adicional. Está vacío de forma predeterminada.
  2. **Use Chinese mirrors (Git & PyPI)**: desactivado de forma predeterminada. Cuando está activado, los repositorios Git se clonan desde gitcode.com en lugar de github.com, y los paquetes de Python provienen de mirrors.aliyun.com y mirrors.cloud.tencent.com en lugar de pypi.org. Cuando el idioma de la aplicación es chino, este interruptor aparece en su lugar en la pestaña **Preferences** , dentro de **App behavior**. Si el idioma de tu sistema es chino, la configuración inicial también pregunta **Enable Chinese mirrors?**.
  3. **Use hardware acceleration** : activado de forma predeterminada. Usa la GPU para renderizar Comfy Desktop. Reinicia Comfy Desktop para que el cambio surta efecto.
  4. **Cache** : la carpeta en la que Comfy Desktop descarga el paquete de ComfyUI al instalar un build Standalone. Consulta Mantener la caché de descargas.



### Mantener la caché de descargas

Cuando instalas una compilación Standalone, Comfy Desktop descarga un paquete de ComfyUI en la carpeta de caché que se muestra en **Cache** , en la pestaña **Advanced**. De forma predeterminada, la carpeta se llama `download-cache`. Si vuelves a instalar el mismo paquete, la instalación muestra **Using cached download** y omite la descarga. Comfy Desktop conserva solo el paquete más reciente en esta carpeta. Cuando termina una descarga, elimina las demás subcarpetas dentro de la carpeta de caché, así que no guardes nada más ahí. Haz clic en el icono de carpeta para elegir otra carpeta.

## Encontrar el registro de la aplicación

El registro de la aplicación recoge lo que hace Comfy Desktop, incluido el resultado que se genera al instalar o iniciar una compilación. Adjúntalo cuando reportes un problema en el [seguidor de problemas de Comfy Desktop](https://github.com/Comfy-Org/Comfy-Desktop/issues). ![Pestaña Logs, numerada: 1 Diagnostics, 2 Open logs folder](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy_desktop_settings_05_logs.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=c913924ad2c73e1f2ec9d8e590832589)

  1. **Diagnostics** : la sección que contiene las herramientas para reportar un problema de Comfy Desktop.
  2. **Open logs folder** : abre la carpeta que contiene el registro de la aplicación.

La carpeta contiene `app.log` de la sesión actual. En cada inicio, y cuando `app.log` supera los 5 MB, Comfy Desktop renombra el archivo antiguo a `app.log_<timestamp>.log` y conserva hasta 50 de ellos. Elige el archivo de la sesión en la que ocurrió el problema.

Última modificación el 21 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/installation/desktop/usage/settings.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/installation/desktop/usage/settings)

[Descargas](https://docs.comfy.org/es/installation/desktop/usage/downloads)[Pruebas de rendimiento](https://docs.comfy.org/es/installation/desktop/usage/performance-tests)
