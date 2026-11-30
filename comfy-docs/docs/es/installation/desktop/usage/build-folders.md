---
url: https://docs.comfy.org/es/installation/desktop/usage/build-folders/
title: Carpetas del build en Comfy Desktop: modelos, entrada, salida y almacenamiento en la nube - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:35.505623+00:00
---

# Carpetas del build en Comfy Desktop: modelos, entrada, salida y almacenamiento en la nube - ComfyUI

> Source: https://docs.comfy.org/es/installation/desktop/usage/build-folders/

## En esta página

Volver arriba

  * Elegir qué carpetas usa la compilación
    * Definir las opciones de salida para las compilaciones remotas y de Comfy Cloud



Builds

# Carpetas del build en Comfy Desktop: modelos, entrada, salida y almacenamiento en la nube

Copiar páginaCopiar página

Indica a un build de Comfy Desktop qué carpetas de modelos, entrada y salida usar, y define la caché del navegador y las descargas de salida para builds remotos y de Comfy Cloud.

Copiar páginaCopiar página

Esta página cubre la pestaña **Carpetas** de la página de un build. Para instalar, agregar o conectar el build, consulta [Builds](https://docs.comfy.org/es/installation/desktop/usage/instance-management).

## Elegir qué carpetas usa la compilación

La pestaña **Carpetas** de la página de la compilación define dónde encuentra sus modelos una compilación, de dónde lee las entradas y dónde guarda las salidas. Tiene tres secciones: **Modelos** , **Entrada** y **Salida**. De forma predeterminada, las tres usan las carpetas compartidas de **Configuraciones de Escritorio**. ![Pestaña Folders de un build Standalone, numerada: 1 Include shared directories, 2 Add models folder, 3 Use shared input, 4 Use shared output](https://mintcdn.com/dripart/9B5KNlbcvxyUwmr7/images/desktop/usage/comfy-desktop-folders.png?fit=max&auto=format&n=9B5KNlbcvxyUwmr7&q=85&s=162585c73c827165496b6e3b0bbb1de0)

  1. **Include shared directories** : activa o desactiva las carpetas de modelos compartidas para este build.
  2. **Add models folder** : añade una carpeta que solo usa este build.
  3. **Use shared input** : lee las entradas de la carpeta input compartida.
  4. **Use shared output** : guarda las salidas en la carpeta output compartida.


  * **Modelos** : **Incluir directorios compartidos** activa o desactiva las carpetas de modelos compartidas para esta compilación. La lista muestra: 
    * Las carpetas compartidas, etiquetadas **Compartida**.
    * La carpeta de modelos propia de la compilación, etiquetada **Compilación**. La compilación siempre la usa.
    * Las carpetas que agregues solo para esta compilación, con **Agregar carpeta de modelos**.
    * Una fila etiquetada **YAML** cuando la compilación tiene un archivo `extra_model_paths.yaml`.
  * **Entrada** : con **Usar entrada compartida** activado, la compilación lee las entradas de la carpeta de entrada compartida. Desactívalo para usar la carpeta de entrada propia de la compilación.
  * **Salida** : con **Usar salida compartida** activado, la compilación guarda las salidas en la carpeta de salida compartida. Desactívalo para usar la carpeta de salida propia de la compilación.

En la lista **Modelos** :

  * La carpeta etiquetada **Descargas** recibe las nuevas descargas de modelos.
  * El menú de una carpeta contiene las acciones que permite, como **Usar para descargas de modelos** , **Cambiar carpeta** o **Eliminar**.
  * En una carpeta compartida, selecciona **Administrar directorios compartidos en Configuraciones de Escritorio** para cambiar las carpetas compartidas.

Si haces clic en la fila **YAML** , se abre **Rutas de modelos personalizadas** , una lista de solo lectura de las carpetas que agrega `extra_model_paths.yaml`. Para cambiar esas carpetas:

  1. En **Rutas de modelos personalizadas** , haz clic en **Mostrar extra_model_paths.yaml** para encontrar el archivo.
  2. Edita el archivo y guárdalo.
  3. Haz clic en **Actualizar estado**.

Después de un cambio, la pestaña muestra **Reinicia la aplicación (o ciérrala y vuelve a abrirla) para que estos cambios surtan efecto.**

### Definir las opciones de salida para las compilaciones remotas y de Comfy Cloud

La pestaña **Argumentos de inicio** de una compilación remota y la pestaña **Almacenamiento** de una compilación de Comfy Cloud contienen estas configuraciones: ![Pestaña Carpetas de la compilación de Comfy Cloud: Caché del navegador establecida en Compartida, Descargar salidas automáticamente activado y Usar directorio de salida compartido activado, con Open Cloud arriba a la derecha](https://mintcdn.com/dripart/HtsWGj9PL-oHaM8n/images/desktop/usage/comfy-desktop-cloud-storage.png?fit=max&auto=format&n=HtsWGj9PL-oHaM8n&q=85&s=74e167e3b5fd088d740bbb214ebb3b59)

  * **Caché del navegador** : **Compartida** de forma predeterminada, o **Única para esta compilación**.
  * **Descargar salidas automáticamente** : activado de forma predeterminada. Descarga en este equipo las salidas de cada ejecución.
  * **Usar directorio de salida compartido** : aparece mientras **Descargar salidas automáticamente** está activado y guarda las salidas en la carpeta de salida compartida. Para elegir una carpeta para esta compilación, desactívalo.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/installation/desktop/usage/build-folders.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/installation/desktop/usage/build-folders)

[Administrar build](https://docs.comfy.org/es/installation/desktop/usage/build-management)[Argumentos de inicio](https://docs.comfy.org/es/installation/desktop/usage/build-startup-arguments)
