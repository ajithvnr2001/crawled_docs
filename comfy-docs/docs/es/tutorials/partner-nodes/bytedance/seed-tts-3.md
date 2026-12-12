---
url: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-tts-3/
title: ByteDance Seed TTS 3.0 en ComfyUI: texto a voz - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.211040+00:00
---

# ByteDance Seed TTS 3.0 en ComfyUI: texto a voz - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-tts-3/

## En esta página

Volver arriba

  * Texto a voz
  * Lo que debes saber



ByteDance

# ByteDance Seed TTS 3.0 en ComfyUI: texto a voz

Copiar páginaCopiar página

Convierte un guion en voz finalizada con Seed TTS 3.0 en ComfyUI: 538 voces, 119 idiomas, etiquetas de audio y subtítulos SRT desde un nodo.

Copiar páginaCopiar página

Seed TTS 3.0 convierte un guion en voz finalizada. Cada una de sus 538 voces puede hablar cualquiera de los 119 idiomas y dialectos compatibles: `language` define el acento, no traduce el texto. Las etiquetas de audio dirigen la locución: una etiqueta de emoción o de entrega como `[excited]` o `[whispering]` condiciona las palabras que le siguen, mientras que una etiqueta vocal como `[laughs]` o `[sighs]` inserta el sonido en ese punto. Todo lo que va entre corchetes nunca se pronuncia, y las etiquetas se mantienen en inglés sea cual sea el idioma del guion.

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

## Texto a voz

Escribe el guion en **ByteDance Seed TTS 3.0** y ejecuta el flujo de trabajo. La ejecución guarda el MP3 y los subtítulos; la plantilla escribe el SRT con `SaveText` en un archivo `.txt`, así que cambia la extensión a `.srt` para que tu reproductor o editor lo trate como subtítulos. ![Vista previa del flujo de trabajo de texto a voz de Seed TTS 3.0](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Seed TTS 3.0: Text to Speech” en la Biblioteca de plantillas

## Lo que debes saber

  * Hasta 10.000 caracteres por ejecución. Divide los guiones más largos en partes.
  * `markdown_filter` está activado de forma predeterminada, así que `#` y `**` se eliminan en lugar de leerse en voz alta.
  * `subtitles` queda vacío en los idiomas sin soporte de sincronización. Un texto largo tampoco devuelve subtítulos cuando el tramo final sin tiempos supera los cinco segundos.
  * La lista completa de 82 etiquetas está en [la guía de Seed TTS 3.0 de ByteDance](https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3).



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/bytedance/seed-tts-3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/bytedance/seed-tts-3)

[Guía de prompts](https://docs.comfy.org/es/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1.5](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-audio-1-5)
