---
url: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/
title: Topaz Starlight 2.7: ampliaci\u00f3n de video con IA a 4K con nitidez ajustable - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.806221+00:00
---

# Topaz Starlight 2.7: ampliación de video con IA a 4K con nitidez ajustable - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/

## En esta página

Volver arriba

  * Qué hace bien Topaz Starlight 2.7
  * Topaz Starlight 2.7
    * Controles
    * Pasos para ejecutar
  * Topaz Starlight 2.7 (acción)
  * Empezar



Topaz

# Topaz Starlight 2.7: ampliación de video con IA a 4K con nitidez ajustable

Copiar páginaCopiar página

Amplía videos a 1080p o 4K con Topaz Starlight 2.7 en ComfyUI, con control de nitidez, soporte de entrada HDR e interpolación de frames apo-8 opcional.

Copiar páginaCopiar página

Topaz Starlight 2.7 es un modelo de ampliación de video disponible en ComfyUI a través de los Nodos asociados de Topaz. Amplía un clip a FullHD o 4K con un control de nitidez, de modo que el detalle fino de la fuente se ve definido en lugar de suave. Se ejecuta en el nodo **Topaz Video Enhance** y acepta fuentes HDR.

## Qué hace bien Topaz Starlight 2.7

  * **Ampliación a 4K** : Amplía material SD y HD a FullHD (1080p) o 4K (2160p)
  * **Nitidez que controlas** : Un deslizador de 1 a 5 para suavizar los bordes o llevar más lejos el nuevo detalle
  * **Fuentes HDR** : Acepta entrada HDR, que los otros dos ampliadores del menú desplegable rechazan
  * **Restauración de detalles finos** : Pensado para película de archivo, tejidos, follaje y grano que la fuente ya no puede resolver
  * **Interpolación de cuadros opcional** : Añade `apo-8` para aumentar la frecuencia de cuadros y suavizar el movimiento
  * **Relación de aspecto conservada** : La salida encaja dentro del marco de 1080p o 4K en lugar de estirarse



Para usar los Nodos asociados, debes asegurarte de haber iniciado sesión correctamente y de estar utilizando un entorno de red permitido. Consulta la sección [Descripción general de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/overview) de la documentación para conocer los requisitos específicos de uso de los Nodos asociados.

  * Usuarios locales

  * Usuarios de Cloud




Asegúrate de que tu ComfyUI esté actualizado.

  * [Descargar ComfyUI](https://www.comfy.org/download)
  * [Guía de actualización](https://docs.comfy.org/es/installation/update_comfyui)

Los flujos de trabajo de esta guía se encuentran en las [Plantillas de flujos de trabajo](https://docs.comfy.org/es/interface/features/template). Si no los encuentras en las plantillas, es posible que tu ComfyUI esté desactualizado.Si faltan nodos al cargar un flujo de trabajo, estas son las posibles razones:

  1. No estás usando la última versión de ComfyUI (versión nocturna)
  2. Algunos nodos fallaron al importarse durante el inicio



  * [Cloud](https://cloud.comfy.org) se actualizará después del lanzamiento estable de ComfyUI.

Por lo tanto, si notas que falta algún nodo central en este documento, puede deberse a que los nuevos nodos centrales aún no se han publicado en la última versión estable. Espera al próximo lanzamiento estable.

## Topaz Starlight 2.7

Haz upscale de un clip con el preset Starlight 2.7. El flujo de trabajo carga un video, le aplica upscale a la resolución seleccionada y guarda el resultado.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Video Upscale: Topaz Starlight 2.7” en la biblioteca de plantillas

### Controles

Control| Qué hace  
---|---  
`upscaler_model`| Establece `Starlight 2.7` en el nodo **Topaz Video Enhance**. Ese menú desplegable también incluye `Starlight Fast 3`, `Astra 2` y `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` o `4K (2160p)`. 4K está limitado a 2000 cuadros de entrada, unos 66 segundos a 30 fps  
`sharpness`| Solo para Starlight 2.7. De 1 a 5, valor predeterminado 5. Bájalo si aparecen contornos brillantes en los bordes  
`interpolation_model`| `Disabled` de forma predeterminada, lo que mantiene la frecuencia de cuadros de la fuente. `apo-8` activa la interpolación de cuadros con `interpolation_frame_rate` de 15 a 240, valor predeterminado 60  
  
El upscale ajusta el clip dentro del cuadro objetivo con su propia relación de aspecto, así que una fuente 4:3 queda dentro de la caja de 1080p o 4K en lugar de estirarse para llenarla. El archivo guardado es un MP4 codificado como H265 Main10 con la pista de audio conservada.

### Pasos para ejecutar

  1. **Carga un video** : sube o selecciona tu clip en **LoadVideo**
  2. **Selecciona el upscaler** : mantén `Starlight 2.7` en el nodo **Topaz Video Enhance**
  3. **Establece la resolución** : `FullHD (1080p)` o `4K (2160p)`
  4. **Ajusta la nitidez** : baja `sharpness` si los bordes tras el upscale se ven sobrenítidos
  5. **Haz clic en Queue** : presiona `Ctrl+Enter` para ejecutar



## Topaz Starlight 2.7 (acción)

El mismo modelo incluye un segundo preajuste de clip para material de acción, donde la nitidez debe mantenerse en los detalles en movimiento y no en el grano.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Video Upscale: Topaz Starlight 2.7 (Action)” en Biblioteca de plantillas

El archivo de plantilla conserva el nombre `api_topaz_starlight_precise25.json` de la versión Starlight Precise 2.5 con la que se publicó. El flujo de trabajo en sí ejecuta `Starlight 2.7` en el nodo **Topaz Video Enhance** con el mismo preajuste 1080p que describen los controles de arriba.

## Empezar

  1. Actualiza ComfyUI a la versión 0.50.0 o superior
  2. Ve a Template Library y busca `Video Upscale: Topaz Starlight 2.7`, o `Video Upscale: Topaz Starlight 2.7 (Action)` para el preset de acción



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)

[Starlight Fast 3](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)[Starlight Precise 2.5](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)
