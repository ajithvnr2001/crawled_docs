---
url: https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3-max-editing/
title: MiniMax H3 Max en ComfyUI: edici\u00f3n - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:24.148294+00:00
---

# MiniMax H3 Max en ComfyUI: edición - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3-max-editing/

## En esta página

Volver arriba

  * MiniMax H3 Max: Cast Swap
  * MiniMax H3 Max: Reencuadre de relación de aspecto
  * MiniMax H3 Max: Lip Sync
  * Nodos de edición de MiniMax H3 Max



MiniMax

# MiniMax H3 Max en ComfyUI: edición

Copiar páginaCopiar página

Cambia el reparto, reencuadra, extiende o inserta tomas, sincroniza labios y orbita la cámara en clips finalizados con los nodos API de edición MiniMax H3 Max.

Copiar páginaCopiar página

Seis nodos de edición de MiniMax H3 Max parten de un video o de una imagen fija y editan ese material. Se ejecutan a través de tu cuenta de Comfy API, igual que los demás nodos API de H3, y se agregaron en ComfyUI 0.44.0. Cuatro de ellos incluyen plantillas de flujo de trabajo: **Cast Swap** (`api_minimax_h3_max_recast`), **Aspect Ratio Reframe** (`api_minimax_h3_max_reframe`), **Lip Sync** (`api_minimax_h3_max_lipsync`) y **Camera Control** (`api_minimax_h3_max_camera_control`). Los otros dos están en la biblioteca de nodos, dentro de **Nodos asociados > video > MiniMax**, listos para agregarlos a tu propio flujo de trabajo. Los tres primeros se explican a continuación; la [plantilla Camera Control](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_minimax_h3_max_camera_control.json) orbita alrededor de una imagen fija y añade una base musical al clip. Para generar con MiniMax H3, H3 Max y H3 Max Turbo, consulta [Generación de video con la API de MiniMax H3](https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3).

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

## MiniMax H3 Max: Cast Swap

Reemplaza a las personas de un clip finalizado sin necesidad de volver a rodar: el nodo Recast conserva el movimiento, el encuadre, los cortes y el audio original, y genera a las nuevas personas a partir de tus fotos de referencia.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Cast Swap: MiniMax H3 Max” en la Biblioteca de plantillas

## Clip de origen: ad_video_demo.mp4

Clip de origen del flujo de trabajo, o usa el tuyo.

## Persona de reemplazo: woman_in_red.png

Foto de referencia de la nueva persona, o usa la tuya.

Carga tu propio clip y conecta de una a cuatro fotos, una por cada nueva persona. De forma predeterminada, las fotos reemplazan a las personas principales del clip de izquierda a derecha, así que conéctalas en el orden que quieras. El prompt es opcional: nombra las fotos como `@Image1` a `@Image4` y di quién se convierte en quién, además de todo lo que deba permanecer igual.

  * **Clip de origen** : de 5 a 30 segundos, sin ningún plano individual de más de 15 segundos, y con una relación de aspecto entre 0.4 y 2.5
  * **Fotos de referencia** : al menos 256 x 256 píxeles, hasta cuatro
  * **Resolución** : 768P o 1080P
  * **Enhance realism** : desactivado de forma predeterminada. Actívalo para obtener una textura de piel más natural y una mejor integración en la escena



## MiniMax H3 Max: Reencuadre de relación de aspecto

Ajusta un clip a una relación de aspecto distinta sin recortar al sujeto. La fuente conserva su posición, su sincronización y su audio sobre el nuevo lienzo, y el modelo genera la imagen de alrededor.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Aspect Ratio Reframe: MiniMax H3 Max” en Template Library

## Clip de origen: futurist_pilot.mp4

Clip de origen para el flujo de trabajo, o usa el tuyo.

La demo incluida convierte un clip vertical de retrato en un encuadre de 16:9. Carga tu propio clip, elige la relación de aspecto y la resolución objetivo, y usa el prompt para describir qué rellena la nueva zona; por ejemplo, continuar el fondo que ya está detrás del sujeto a ambos lados.

  * **Clip de origen** : de 0.5 a 300 segundos
  * **Relación de aspecto** : 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 o 9:21
  * **Resolución** : 480P, 768P o 1080P



## MiniMax H3 Max: Lip Sync

Haz que un retrato fijo hable. Conecta una imagen y una pista de voz y el nodo anima la boca siguiendo el audio, sin tocar el resto del encuadre. El clip dura exactamente lo mismo que el audio.

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Lip Sync: MiniMax H3 Max” en la biblioteca de plantillas

## Retrato: api_minimax_h3_max_lipsync_input.png

Retrato para animar, o usa el tuyo.

## Pista de voz: api_minimax_h3_max_lipsync_audio.mp3

Audio que la boca sigue, o usa el tuyo.

La plantilla activa `transcription`, así que primero transcribe el audio y las formas de la boca acompañan las palabras. Carga tu propio retrato y clip de voz para reemplazar el par incluido.

  * **Retrato** : al menos 256 x 256 píxeles, relación de aspecto entre 0.4 y 2.5
  * **Audio** : de 5 a 899 segundos. La generación rechaza los clips más cortos
  * **Resolución** : 480P, 768P (predeterminado), 1080P o 2K. La salida conserva la relación de aspecto admitida más cercana a la imagen



## Nodos de edición de MiniMax H3 Max

Nodo| Qué hace| Medio inicial  
---|---|---  
**MiniMax H3 Max Recast**|  Reemplaza a las personas de un video con personas de fotos de referencia, manteniendo el movimiento, la cámara, los cortes y el sonido de la fuente| Video de 5-30 segundos, 1-4 fotos  
**MiniMax H3 Max Extend Video**|  Continúa un video con metraje nuevo descrito en el prompt| Video de 1.625-60 segundos (H3 Max o H3 Max Turbo)  
**MiniMax H3 Max Reframe Video**|  Ajusta un video a una nueva relación de aspecto y genera el área que lo rodea, manteniendo la sincronización y el sonido| Video de 0.5-300 segundos  
**MiniMax H3 Max Insert Video**|  Reemplaza la sección entre dos marcas de tiempo con una escena recién generada| Video de hasta 60 segundos, más un tiempo de inicio y de reanudación  
**MiniMax H3 Max Lip Sync**|  Anima una imagen fija para que la boca siga una pista de audio| Una imagen, 5-899 segundos de audio  
**MiniMax H3 Max Camera Control**|  Orbita la cámara alrededor del sujeto en una imagen fija| Una imagen, más un ángulo y una distancia finales  
  
En los prompts de Recast, Extend Video e Insert Video, haz referencia a las referencias conectadas como `@Image1`, `@Video1` o `@Audio1`, numeradas en el orden de conexión. Recast comprueba las etiquetas `@Image`, Extend Video las `@Audio` e Insert Video las `@Image` y `@Video`; una etiqueta de un tipo comprobado que apunta más allá de las referencias conectadas de ese tipo detiene la ejecución con un error, y las de otro tipo se envían tal cual. El nodo de generación [Reference to Video](https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3#minimax-h3-referencia-a-video) resuelve las tres. Las tarifas por nodo y resolución están en la [tabla de precios de Minimax](https://docs.comfy.org/es/tutorials/partner-nodes/pricing).

Última modificación el 1 de enero de 2027

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/minimax/minimax-h3-max-editing.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/minimax/minimax-h3-max-editing)

[Minimax H3](https://docs.comfy.org/es/tutorials/partner-nodes/minimax/minimax-h3)[Moonvalley Marey](https://docs.comfy.org/es/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)
