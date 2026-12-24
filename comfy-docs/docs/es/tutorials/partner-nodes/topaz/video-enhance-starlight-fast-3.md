---
url: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/
title: Topaz Starlight Fast 3: ampliaci\u00f3n r\u00e1pida de video con IA a 4K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.174070+00:00
---

# Topaz Starlight Fast 3: ampliación rápida de video con IA a 4K - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/

## En esta página

Volver arriba

  * En qué destaca Topaz Starlight Fast 3
  * Topaz Starlight Fast 3
    * Controles
    * Pasos para ejecutar
  * Empezar



Topaz

# Topaz Starlight Fast 3: ampliación rápida de video con IA a 4K

Copiar páginaCopiar página

Amplía video SDR a 1080p o 4K con Topaz Starlight Fast 3 en ComfyUI, una pasada rápida sin deslizadores de detalle que reajustar en cada clip.

Copiar páginaCopiar página

Topaz Starlight Fast 3 es un modelo de ampliación de video disponible en ComfyUI a través de los Nodos asociados de Topaz. Es la pasada rápida de la línea Starlight: eliges una resolución y lo ejecutas, sin controles de detalle que ajustar entre clips. Funciona en el nodo **Topaz Video Enhance** y acepta video SDR.

## En qué destaca Topaz Starlight Fast 3

  * **Ampliación rápida** : Alcanza FullHD (1080p) o 4K (2160p) sin un paso de ajuste por clip
  * **Trabajo en lotes** : El mismo ajuste funciona en una carpeta de clips SDR
  * **Salida en 4K** : Llega hasta 2160p, el mismo límite que los modelos Starlight más lentos
  * **Metraje SDR** : Diseñado para video de rango dinámico estándar
  * **Interpolación de cuadros opcional** : Agrega `apo-8` para aumentar la frecuencia de cuadros y suavizar el movimiento
  * **Relación de aspecto conservada** : La salida cabe dentro del cuadro de 1080p o 4K en lugar de estirarse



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

## Topaz Starlight Fast 3

Escala un clip con el preajuste Starlight Fast 3. El flujo de trabajo carga un video, lo escala a la resolución seleccionada y guarda el resultado con la frecuencia de cuadros de la fuente.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Video Upscale: Topaz Starlight Fast 3” en la Biblioteca de plantillas

### Controles

Control| Qué hace  
---|---  
`upscaler_model`| Establecido en `Starlight Fast 3` en el nodo **Topaz Video Enhance**. El mismo menú desplegable incluye `Starlight 2.7`, `Astra 2` y `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` o `4K (2160p)`  
`interpolation_model`| `Disabled` de forma predeterminada, lo que mantiene la frecuencia de cuadros de la fuente. `apo-8` activa la interpolación de cuadros con `interpolation_frame_rate` de 15 a 240, valor predeterminado 60  
  
La resolución es el único ajuste que agrega este modelo: no hay control de nitidez. La entrada HDR se rechaza aquí, así que envía clips SDR a Starlight Fast 3 o cambia `upscaler_model` a `Starlight 2.7` para fuentes HDR. El escalado ajusta el clip dentro del cuadro objetivo con su propia relación de aspecto, y el archivo guardado es un MP4 codificado como H265 Main10 con la pista de audio transferida.

### Pasos para ejecutar

  1. **Cargar un video** : sube o selecciona tu clip en **LoadVideo**
  2. **Seleccionar el escalador** : mantén `Starlight Fast 3` en el nodo **Topaz Video Enhance**
  3. **Establecer la resolución** : `FullHD (1080p)` o `4K (2160p)`
  4. **Haz clic en Queue** : presiona `Ctrl+Enter` para ejecutar



## Empezar

  1. Actualiza ComfyUI a la versión 0.50.0 o posterior
  2. Ve a la biblioteca de plantillas y busca `Video Upscale: Topaz Starlight Fast 3`



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)

[Hyperion 3](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/hyperion-3)[Starlight 2.7](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)
