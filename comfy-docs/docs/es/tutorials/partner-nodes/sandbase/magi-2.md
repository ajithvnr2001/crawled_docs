---
url: https://docs.comfy.org/es/tutorials/partner-nodes/sandbase/magi-2/
title: MAGI-2 en ComfyUI: de texto, imagen y referencias a video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:16.162463+00:00
---

# MAGI-2 en ComfyUI: de texto, imagen y referencias a video - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/sandbase/magi-2/

## En esta página

Volver arriba

  * En qué destaca MAGI-2
  * Texto a video
  * Imagen a video
  * Referencia a video



Sandbase

# MAGI-2 en ComfyUI: de texto, imagen y referencias a video

Copiar páginaCopiar página

Ejecuta MAGI-2 en ComfyUI para generar video 1080p de hasta 30 segundos con audio nativo desde texto, fotogramas o referencias.

Copiar páginaCopiar página

MAGI-2 es el modelo de video de Sand.ai, disponible en ComfyUI como tres Nodos asociados. Cada ejecución devuelve un clip de 1080p de 4 a 30 segundos con audio nativo, así que el diálogo, el foley y la banda sonora llegan junto con la imagen.

## En qué destaca MAGI-2

  * **Seguimiento de instrucciones** : las escenas abarrotadas, varios sujetos y los planos largos mantienen la disposición que describes
  * **Audio nativo** : el sonido se genera en la misma pasada que el video, sin un paso de audio aparte
  * **Fotograma inicial y final** : anima hacia un fotograma final elegido, no solo desde un fotograma inicial
  * **Consistencia de referencia** : mantén un personaje, una ubicación, un movimiento de cámara o una voz entre planos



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

## Texto a video

Genera un clip solo con un prompt. ![Flujo de trabajo de texto a video de MAGI-2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_t2v-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “MAGI-2: Text to Video” en la Biblioteca de plantillas

  1. Escribe el prompt. Describe la escena, la acción y el sonido que quieres
  2. Configura `duration` (de 4 a 30 segundos) y `aspect_ratio` (16:9, 9:16, 1:1, 4:3, 3:4 o 21:9)
  3. Deja `generate_audio` activado para obtener sonido con el video
  4. Haz clic en **Run**

La resolución de salida es 1080p. Cambiar la semilla vuelve a ejecutar el nodo, pero los resultados varían incluso con la misma semilla.

## Imagen a video

Anima un primer fotograma, opcionalmente hacia un fotograma final. ![Flujo de trabajo de imagen a video con MAGI-2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_i2v-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “MAGI-2: Image to Video” en la Biblioteca de plantillas

## Descargar imagen de entrada de ejemplo

Obtén el primer fotograma de ejemplo para este flujo de trabajo.

  1. Carga el primer fotograma en la entrada `first_frame`. Conecta `last_frame` solo cuando quieras un fotograma final fijo
  2. Describe el movimiento en el prompt
  3. Deja `aspect_ratio` en `auto` para coincidir con el primer fotograma, o elige una relación. MAGI-2 ajusta los fotogramas a la relación que elijas
  4. Haz clic en **Run**



## Referencia a video

Guía el clip con medios de referencia para que los personajes, las locaciones, los movimientos de cámara y las voces se mantengan consistentes. ![Flujo de trabajo de referencia a video de MAGI-2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_magi2_r2v-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “MAGI-2: Reference to Video” en la Biblioteca de plantillas

## Descargar hoja de personaje de ejemplo

Referencia de personaje usada por el prompt del ejemplo.

## Descargar placa de locación de ejemplo

Referencia de locación usada por el prompt del ejemplo.

  1. Conecta imágenes, videos o clips de audio de referencia. El nodo acepta 10 imágenes, 5 videos y 5 clips de audio
  2. Referéncialos en el prompt como `@Image1`, `@Video1` y `@Audio1`. La numeración se reinicia por tipo y sigue el orden de entrada
  3. Establece `duration` y `aspect_ratio`, luego haz clic en **Run**

Las referencias tienen límites: los videos deben durar al menos 2 segundos, cada tipo se recorta a 30 segundos en total y el audio de menos de 2 segundos se rellena con silencio.

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/sandbase/magi-2.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/sandbase/magi-2)

[Generación de video](https://docs.comfy.org/es/tutorials/partner-nodes/runway/video-generation)[Topaz Labs](https://docs.comfy.org/es/tutorials/partner-nodes/topaz/overview)
