---
url: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-3-8-flash-tts/
title: Gemini 3.8 Flash TTS en ComfyUI: conversi\u00f3n de texto a voz y di\u00e1logo entre dos hablantes - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:45.253680+00:00
---

# Gemini 3.8 Flash TTS en ComfyUI: conversión de texto a voz y diálogo entre dos hablantes - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-3-8-flash-tts/

## En esta página

Volver arriba

  * En qué destaca Gemini 3.8 Flash TTS
  * Texto a voz de Google Gemini
  * Google Gemini de texto a diálogo
  * Empezar
  * Páginas relacionadas



Google

# Gemini 3.8 Flash TTS en ComfyUI: conversión de texto a voz y diálogo entre dos hablantes

Copiar páginaCopiar página

Convierte guiones en audio con Gemini 3.8 Flash en ComfyUI: voces por acento nativo, direcciones de estilo, etiquetas de sonido y nodo de diálogo de dos voces.

Copiar páginaCopiar página

**Gemini 3.8 Flash TTS** convierte un guion escrito en voz. Dos nodos asociados lo cubren: `Google Gemini Text to Speech` lee un guion con una sola voz, y `Google Gemini Text to Dialog` divide un guion de dos personas en turnos y mezcla ambas voces en una sola pista. Ambos son nodos API en la nube: necesitan una cuenta de Comfy con créditos y no descargan archivos de modelo.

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

## En qué destaca Gemini 3.8 Flash TTS

  * **Voces agrupadas por acento nativo** : el menú desplegable `language` agrupa las voces por idioma y acento, y `voice` elige una dentro de él. Cualquier voz puede leer otros idiomas y conserva su acento
  * **La forma de decirlo va en su propio campo** : pon la indicación en `style` (por ejemplo `warm and calm` o `whispering`); una indicación escrita dentro de `text` se lee en voz alta como parte de la oración
  * **Las etiquetas de sonido se interpretan** : `<laugh>`, `<sigh>` y `<short pause>` se convierten en audio en lugar de palabras
  * **Dos modelos en un solo menú desplegable** : `gemini-3.8-flash-tts` para la fidelidad y `gemini-3.8-flash-lite-tts` para la velocidad y un menor costo, a costa de cortar el final de textos largos en chino o japonés y de leer mal listas largas de números
  * **Diálogo en una sola pasada** : el nodo de diálogo asigna a cada hablante su propio nombre, voz y estilo, y luego mezcla los turnos en un solo archivo
  * **Guiones largos** : hasta 5,000 caracteres por ejecución



## Texto a voz de Google Gemini

La plantilla incluye un breve guion de bienvenida leído por la voz `Kore (female, firm)` de `English (US)`. Reemplaza el texto y `Save Audio (Advanced)` escribirá el audio en `output/audio/`. ![Flujo de trabajo de texto a voz de Gemini 3.8 Flash en ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_speech.png)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Gemini 3.8 Flash: Text to Speech” en Template Library

**Escribir el guion** Escríbelo como lo diría un actor: frases cortas, puntuación donde van las pausas y una raya para cortar una frase. Mantén una idea por párrafo, ya que la prosodia se reinicia en las líneas en blanco, y escribe con todas sus letras los números y las abreviaturas que deban leerse de una forma determinada. **Qué debes saber**

  * **Longitud del texto** : `text` se pronuncia palabra por palabra, hasta 5,000 caracteres
  * **Semilla** : `seed` solo decide si el nodo se ejecuta de nuevo; la misma semilla no da la misma toma
  * **Formato de salida** : `Save Audio (Advanced)` escribe mp3 en V0. Cambia `format` a wav o flac para conservar el archivo original intacto
  * **Facturación** : se cobra por cada minuto de audio generado; consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing)



## Google Gemini de texto a diálogo

La plantilla contiene un intercambio de dos líneas entre `Speaker 1` y `Speaker 2`, cada uno con su propia voz. Ambos hablantes se renderizan en orden y se mezclan en una sola pista. ![Flujo de trabajo de Gemini 3.8 Flash de texto a diálogo en ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_dialog.png)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Gemini 3.8 Flash: Text to Dialog” en Template Library

**Cómo escribir los turnos**

  * Una línea por turno, escrita `Name: line`, y los nombres deben coincidir con `speaker_1_name` y `speaker_2_name`
  * `Name (whispering): line` le da a esa línea su propia forma de entrega, mientras que `speaker_1_style` y `speaker_2_style` establecen el valor predeterminado para todo lo que dice el hablante
  * Una línea sin nombre continúa el turno anterior, así que un párrafo puede ir bajo un solo hablante
  * `speaker_1_language` y `speaker_2_language` son independientes, así que los dos hablantes pueden hablar idiomas distintos en el mismo diálogo

**Qué debes saber**

  * **Longitud de texto** : todo el guion está limitado a 5,000 caracteres
  * **Modelo** : la misma opción `gemini-3.8-flash-tts` y `gemini-3.8-flash-lite-tts` que el nodo de voz
  * **Formato de salida** : mp3 a V0 por defecto; cambia `format` a wav o flac para obtener el archivo sin modificar
  * **Facturación** : ambos nodos cobran la misma tarifa por minuto para el mismo modelo



## Empezar

  1. Actualiza ComfyUI a 0.47.3 o posterior, que incluye ambos nodos de Gemini TTS
  2. Abre Template Library y busca `Gemini 3.8 Flash`, o descarga el JSON de las tarjetas de arriba
  3. Elige el modelo y luego el idioma y la voz (o las dos voces de hablante en el nodo de diálogo)
  4. Escribe el guion o los turnos y luego haz clic en **Queue**



## Páginas relacionadas

  * [Google Gemini](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini) cubre el nodo de Gemini de texto y multimodal
  * [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) muestra la tarifa por minuto de ambos modelos Gemini TTS
  * [Nano Banana 3](https://docs.comfy.org/es/tutorials/partner-nodes/google/nano-banana-3) cubre los modelos de imagen Gemini



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/google/gemini-3-8-flash-tts.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/google/gemini-3-8-flash-tts)

[Guía de prompts](https://docs.comfy.org/es/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed TTS 3.0](https://docs.comfy.org/es/tutorials/partner-nodes/bytedance/seed-tts-3)
