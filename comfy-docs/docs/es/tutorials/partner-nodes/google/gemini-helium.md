---
url: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-helium/
title: Gemini Helium en ComfyUI: An\u00e1lisis de video y audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.258416+00:00
---

# Gemini Helium en ComfyUI: Análisis de video y audio - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-helium/

## En esta página

Volver arriba

  * En qué destaca Gemini Helium
  * Analizar video y audio con Gemini Helium
  * Configuraciones del nodo que cambian la salida
  * Notas



LLM

# Gemini Helium en ComfyUI: Análisis de video y audio

Copiar páginaCopiar página

Analiza video y audio con Gemini Helium en el nodo socio Google Gemini: registros de tomas con código de tiempo, niveles de pensamiento y modos de video largo.

Copiar páginaCopiar página

Gemini Helium es el modelo de texto más reciente del nodo socio `Google Gemini`. Acepta texto, imágenes, un fragmento de audio, un fragmento de video y archivos, y devuelve texto. La plantilla oficial lo usa para escribir un registro de tomas a partir de un video y su audio extraído, combinando la acción visible con los sonidos en una misma línea de tiempo.

## En qué destaca Gemini Helium

  * **Análisis de video y audio** : el prompt de la plantilla escribe un registro de tomas con código de tiempo que cubre el encuadre y la acción visible, y anota cuándo ocurren sonidos distintos
  * **Grabaciones largas** : `video_processing` añade `auto`, que lee los clips cortos como fotogramas muestreados y cambia a la ruta agéntica para videos largos
  * **Control del pensamiento** : cinco valores de `thinking_level`, de `MINIMAL` a `XHIGH`; los niveles más altos consumen más tokens de pensamiento y tardan más
  * **Contexto multimodal** : hasta 16 imágenes, un clip de audio, un clip de video y archivos de `Gemini Input Files`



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

## Analizar video y audio con Gemini Helium

Carga un video, separa su imagen y su sonido, y envía ambos al nodo `Google Gemini` con Gemini Helium seleccionado. El prompt predeterminado pide un registro de planos conciso con códigos de tiempo. ![Flujo de trabajo de Gemini Helium que lee un video y escribe un registro de planos](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_google_gemini-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Gemini Helium: Video and Audio Analysis” en Template Library

**Material de entrada**

## llm_pottery.mp4

Carga el archivo en el nodo `LoadVideo`

  1. Carga un clip en `LoadVideo`. `GetVideoComponents` separa su audio y la plantilla conecta el video a `video_1` y el audio a `audio_1`
  2. Mantén o edita el prompt en `Google Gemini`, elige `thinking_level` y `video_processing`, y luego ejecuta el flujo de trabajo
  3. `Save Text` escribe un archivo de texto llamado `Gemini_shot_log.txt` en `ComfyUI/output/Text/` con la respuesta del modelo
  4. Para procesar solo audio, desconecta ambas entradas y conecta un nodo `Load Audio` al primer conector de audio



## Configuraciones del nodo que cambian la salida

Configuración| Qué hace  
---|---  
`model`| Elige **Gemini Helium**. El mismo menú desplegable también incluye Gemini 4 Neon, Hydrogen, Argon y Carbon, Gemini 3.8 Flash y modelos de texto Gemini más antiguos  
`thinking_level`| `MINIMAL`, `LOW`, `MEDIUM`, `HIGH` o `XHIGH`. El nodo usa `HIGH` por defecto; la plantilla establece `MEDIUM`  
`video_processing`| `auto` usa `static` hasta aproximadamente 5 minutos y `agentic` para videos más largos. `static` muestrea fotogramas a una tasa fija; `agentic` permite que el modelo navegue por la línea de tiempo por sí mismo  
`max_output_tokens`| Límite máximo de tokens generados, incluido el pensamiento. Gemini Helium acepta hasta 65536; la plantilla establece 4096  
`images`, `audio`, `video`| Contexto multimodal opcional. Hasta 16 imágenes, un clip de audio y un clip de video por solicitud  
`system_prompt`| Instrucciones permanentes para el modelo, útiles cuando reutilizas un mismo prompt en varios clips  
`files`| Contexto de archivos opcional desde el nodo `Gemini Input Files`. Sube los archivos a `ComfyUI/input/` primero  
  
Gemini Helium no tiene ningún widget `temperature` ni `top_p`. La variación de la salida proviene del prompt, el nivel de pensamiento y la semilla, y no se garantiza una salida determinista.

## Notas

La plantilla de Gemini Helium requiere ComfyUI 0.50.0 o una versión posterior.

  * Este flujo de trabajo se ejecuta en tu cuenta de Comfy y se factura con los mismos créditos que los demás Nodos asociados. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para ver las tarifas por modelo y [Límites de concurrencia](https://docs.comfy.org/es/tutorials/partner-nodes/concurrency-limits) para saber cuántas solicitudes puedes tener en curso.
  * [Llamar a Gemini Helium desde código](https://docs.comfy.org/es/development/comfy-router/models/google/gemini-helium/code) mediante Comfy Router con fragmentos de Python, TypeScript, Swift y cURL.



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/google/gemini-helium.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/google/gemini-helium)

[Hunyuan3D-2](https://docs.comfy.org/es/tutorials/3d/hunyuan3D-2)[Gemini 4 Hydrogen](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-4-hydrogen)
