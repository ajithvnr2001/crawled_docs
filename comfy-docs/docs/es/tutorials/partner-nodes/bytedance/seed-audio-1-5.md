---
url: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-audio-1-5/
title: ByteDance Seed Audio 1.5 en ComfyUI: voz, doblaje y stems - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.090343+00:00
---

# ByteDance Seed Audio 1.5 en ComfyUI: voz, doblaje y stems - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-audio-1-5/

## En esta página

Volver arriba

  * Formato del prompt
  * Texto a audio
  * Texto + audio a audio
  * Doblaje de video
  * Traducción de video
  * Separación de pistas
  * Qué debes saber



ByteDance

# ByteDance Seed Audio 1.5 en ComfyUI: voz, doblaje y stems

Copiar páginaCopiar página

Genera escenas con voz, música y efectos, clona voces, dobla o traduce video y separa una mezcla en stems con Seed Audio 1.5 en ComfyUI.

Copiar páginaCopiar página

Seed Audio 1.5 convierte una escena escrita en audio finalizado: voz, ambiente, efectos y música en una sola pasada. Este modelo también clona voces, reemplaza o traduce el diálogo de un video y separa una mezcla en voces, efectos y música. Una ejecución dura hasta 360 segundos, los prompts admiten hasta 10,000 caracteres y la voz cubre 33 idiomas.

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

## Formato del prompt

Cada línea que deba decirse va entre comillas dobles. El texto fuera de las comillas es una indicación, no habla. Especifica la voz y la interpretación fuera de las comillas, y describe la base musical según lo que se escucha, por ejemplo `[Music: sparse upright piano, low dynamic, fades at the end]`.

## Texto a audio

Escribe la escena y el nodo devuelve la mezcla en la salida de audio, además de un SRT en `subtitles`. La plantilla usa una voz predefinida; cambia `reference_mode` a `voice clips` para clonar hasta seis clips, o a `character image` para que un retrato elija la voz. ![Vista previa del flujo de trabajo de Seed Audio 1.5: Texto a audio](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Seed Audio 1.5: Text to Audio” en la Biblioteca de plantillas

## Texto + audio a audio

Clona voces a partir de clips cortos y representa una nueva escena con ellas. Asigna cada voz una sola vez por conexión (`@Audio1` dice, `@Audio2` responde); se toman los primeros 30 segundos de cada clip, hasta seis clips. ![Vista previa del flujo de trabajo Seed Audio 1.5: Text + Audio to Audio](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Seed Audio 1.5: Text + Audio to Audio” en la Biblioteca de plantillas

**Materiales de entrada**

## seed_audio_1_5_voice_ref_woman.mp3

Cárgalo en la entrada de voz `@Audio1`

## seed_audio_1_5_voice_ref_man.mp3

Cárgalo en la entrada de voz `@Audio2`

## Doblaje de video

Reemplaza lo que se dice en un clip mientras su ambiente sonoro, sus efectos y su música se mantienen intactos. Los clips van de 4 segundos a 6 minutos; todo lo que supere 1920x1080 se reduce de escala. La boca no se reanima, así que esto es un reemplazo de banda sonora, no sincronización labial. `pitch_rate` desplaza la voz final en semitonos. ![Seed Audio 1.5: vista previa del flujo de trabajo de doblaje de video](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Seed Audio 1.5: Video Dubbing” en la Biblioteca de plantillas

**Material de entrada**

## seed_audio_1_5_dubbing_input.mp4

Cárgalo en el nodo `LoadVideo`. Un clip de 5 segundos con una persona hablando a cámara

## Traducción de video

Traduce el habla de un clip a otro idioma y vuelve a interpretarla con la propia voz del hablante, mientras la música, los efectos y el ritmo permanecen intactos. `target_language` elige uno de 30 idiomas. `translation` establecido en `auto` traduce por ti, `glossary` fija los nombres y `custom subtitles` toma tu propio SRT. La boca sigue el idioma de origen, así que agrega un nodo de sincronización labial cuando el rostro deba coincidir. ![Seed Audio 1.5: Video Translation workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation-1.webp)

## Run on Comfy Cloud

Abrir en Comfy Cloud

## Download Workflow

Descarga el JSON o busca “Seed Audio 1.5: Video Translation” en la Biblioteca de plantillas

**Material de entrada**

## seed_audio_1_5_dubbing_input.mp4

Cárgalo en el nodo `LoadVideo`. Cinco segundos de habla en inglés sobre una base musical

## Separación de pistas

Divide una mezcla finalizada en `vocals`, `effects` y `music`, cada una en su propia salida. Una pista que no está presente en la mezcla llega vacía. Conectar aquí el audio de un video es la forma habitual de recuperar un diálogo limpio. ![Vista previa del flujo de trabajo Seed Audio 1.5: Separación de pistas](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Seed Audio 1.5: Stem Separation” en la Biblioteca de plantillas

**Material de entrada**

## seed_audio_1_5_stem_input.mp3

Cárgalo en el nodo `LoadAudio`. Una escena de cafetería de 15 segundos

## Qué debes saber

  * **Semilla** : controla si el nodo se vuelve a ejecutar. Los resultados no son deterministas, así que la misma semilla no reproduce el mismo audio.
  * **Subtítulos** : los nodos de texto a audio y de doblaje devuelven un SRT en `subtitles`, que las Plantillas guardan junto al audio.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/bytedance/seed-audio-1-5.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/bytedance/seed-audio-1-5)

[Guía de prompts](https://docs.comfy.org/es/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1 0](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-audio-1-0)
