---
url: https://docs.comfy.org/es/installation/desktop/windows/
title: Comfy Desktop para Windows - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:47.177678+00:00
---

# Comfy Desktop para Windows - ComfyUI

> Source: https://docs.comfy.org/es/installation/desktop/windows/

## En esta página

Volver arriba

  * Requisitos del sistema
  * Instalación
  * Actualizar Comfy Desktop
  * Actualizaciones automáticas
  * Actualización manual
  * Desinstalación
    * Eliminar Comfy Desktop
    * Lo que la desinstalación de la aplicación NO elimina



Instalación

# Comfy Desktop para Windows

Copiar páginaCopiar página

Instala Comfy Desktop en Windows: requisitos, pasos de configuración, actualizaciones y desinstalación limpia en Windows 10 y posteriores.

Copiar páginaCopiar página

**Comfy Desktop** es un administrador de instalaciones múltiples que te permite ejecutar varias instancias de ComfyUI desde un solo lanzador. Esta guía explica cómo instalar y desinstalar Comfy Desktop en Windows.

## Requisitos del sistema

  * **SO:** Windows 10 o posterior
  * **Arquitectura:** x64 o ARM64
  * **GPU:** Se recomienda una GPU dedicada (NVIDIA / AMD) para un buen rendimiento, pero no es obligatoria
  * **Espacio en disco:** Se recomienda al menos 4.85 GB por instalación



## Descargar Comfy Desktop

Descarga el instalador más reciente para Windows. La página detectará tu plataforma automáticamente.

## Instalación

Ejecuta el instalador `.exe` descargado (instalador NSIS) y sigue las indicaciones. Después de la instalación, inicia Comfy Desktop desde el Menú Inicio o el acceso directo del escritorio. ![Configuración de Windows](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_1_install.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=2f32d2b272b240371c7b2290343cf400) Cuando abras la aplicación por primera vez, la pantalla de configuración selecciona una compilación local para este equipo. Consulta [Confirmar la pantalla de configuración](https://docs.comfy.org/es/installation/desktop/overview#confirmar-la-pantalla-de-configuraci%C3%B3n) para ver los ajustes que muestra.

**¿Ya usas el Comfy Desktop Clásico?** Comfy Desktop puede detectar y migrar automáticamente tu instalación existente. Tus nodos personalizados, flujos de trabajo, modelos y configuraciones se conservan, y Comfy Desktop respalda tu estado Clásico antes de iniciarse. La migración reutiliza tu carpeta de datos y tu entorno de Python existentes tal como están, así que haz tu propia copia de seguridad si necesitas una copia intacta.Aprende más en la guía [Migrar desde la versión Clásica](https://docs.comfy.org/es/installation/desktop/usage/migrate).

## Siguiente paso: usar Comfy Desktop

Una vez instalado, aprende a crear instancias, administrar instalaciones y ajustar las configuraciones.

## Actualizar Comfy Desktop

Comfy Desktop busca actualizaciones al arrancar y cada 10 minutos mientras se ejecuta, y cada búsqueda descarga lo que encuentra. Ninguna de las dos cosas se puede desactivar. El único ajuste decide si la actualización se instala después sin preguntar.

## Actualizaciones automáticas

**Automatically install Desktop updates** está activada de forma predeterminada. La barra de título muestra el progreso: primero **Downloading update…** y después **Desktop Update Ready**. Con el ajuste activado, Comfy Desktop aplica la actualización sin preguntar: al cerrar la aplicación en macOS y en el siguiente arranque en Windows. Haz clic en ese botón de la barra de título para reiniciar antes. **Restart & Update** cierra Comfy Desktop y lo vuelve a abrir con la nueva versión, así que lo que esté ejecutándose en la app se cierra con ella. **Later** solo cierra el aviso y deja que la actualización se aplique sola: esa aplicación automática solo ocurre con este ajuste activado.

## Actualización manual

  1. Haz clic en ☰ y elige **Desktop Settings**.
  2. Abre la pestaña **Updates**.

La tarjeta muestra primero el estado, por ejemplo **Comfy Desktop is up to date** o **Update v1.2.0 ready to install** , y después la versión instalada, la última comprobación y la versión más reciente cuando existe una nueva. El botón principal cambia con ese estado: **Check for updates** , **Download** o **Restart & Update**. Mientras se descarga, hacer clic en el botón de la barra de título abre Desktop Settings y la pestaña **Updates** muestra el progreso. ![Configuraciones de Escritorio con la pestaña Updates abierta: el estado al día, la versión instalada y el interruptor de instalación automática](https://mintcdn.com/dripart/dM34-wjShsrIze7H/images/desktop/installation/install_update_2-2.png?fit=max&auto=format&n=dM34-wjShsrIze7H&q=85&s=b0a77bed7db9639c2c2eb4d1508f3da6) Si desactivas **Automatically install Desktop updates** , la actualización no se instala sola. La barra de título muestra **Desktop Update** y la tarjeta Updates muestra **Update … available**. El archivo se sigue descargando; cuando esté lista, haz clic en **Desktop Update Ready** y elige **Restart & Update**.

## Desinstalación

### Eliminar Comfy Desktop

  1. Ve a **Configuración → Aplicaciones → Aplicaciones instaladas**
  2. Busca **Comfy Desktop** y haz clic en **Desinstalar**

![Desinstalar Comfy Desktop en Windows](https://mintcdn.com/dripart/cAVuyhdaebQHS2CS/images/desktop/installation/windows_2_uninstall.png?fit=max&auto=format&n=cAVuyhdaebQHS2CS&q=85&s=53de7983e9318d6aecad6e76a25c5efe)

### Lo que la desinstalación de la aplicación NO elimina

Desinstalar Comfy Desktop solo elimina la aplicación lanzadora en sí. Los siguientes datos **no** se eliminan y debes eliminarlos manualmente si quieres una limpieza completa:

Datos| Ubicación predeterminada| Descripción  
---|---|---  
Instalaciones| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs`| Cada instalación de ComfyUI que hayas creado (también se puede eliminar desde la aplicación). Las rutas de instalación personalizadas tampoco se eliminan. Las instalaciones más antiguas pueden seguir en `%USERPROFILE%\ComfyUI-Installs`.  
Modelos y salidas compartidos| `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared`| Biblioteca de modelos compartida, directorios de entrada y salida. Las instalaciones más antiguas pueden seguir usando `%USERPROFILE%\ComfyUI-Shared`.  
Configuraciones y registro de la aplicación| `%APPDATA%\Comfy Desktop`| Configuraciones y registros de instalación  
Registros| `%APPDATA%\Comfy Desktop\logs`| Registros de la aplicación de escritorio (`app.log`)  
  
Los directorios enumerados arriba contienen tus **datos personales de ComfyUI** (modelos, salidas, configuraciones e instalaciones). **No** son archivos de la aplicación Comfy Desktop. Si los eliminas, borrarás tus datos de forma permanente.

Para eliminar todo por completo:

  1. **Elimina la carpeta de datos de la aplicación** : `%APPDATA%\Comfy Desktop`
  2. **Elimina las instalaciones individuales** desde la aplicación, o elimina manualmente `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Installs` (o `%USERPROFILE%\ComfyUI-Installs` si es allí donde se crearon). Elimina también los directorios de instalación personalizados que hayas configurado
  3. **Elimina la biblioteca de modelos compartida** en `%LOCALAPPDATA%\Comfy-Desktop\ComfyUI-Shared` (o `%USERPROFILE%\ComfyUI-Shared`) solo si ya no necesitas estos archivos



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/installation/desktop/windows.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/installation/desktop/windows)

[Descripción general](https://docs.comfy.org/es/installation/desktop/overview)[macOS](https://docs.comfy.org/es/installation/desktop/macos)
