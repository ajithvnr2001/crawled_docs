---
url: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-decision/
title: Gemini Decision: decide, punt\u00faa, clasifica y elige en ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.024751+00:00
---

# Gemini Decision: decide, puntúa, clasifica y elige en ComfyUI - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini-decision/

## En esta página

Volver arriba

  * En qué destaca Gemini Decision
  * Flujo de trabajo de Gemini Decision
    * Los cuatro casos
    * Qué devuelven los nodos
    * Configuraciones que cambian la respuesta
  * Páginas relacionadas



Google

# Gemini Decision: decide, puntúa, clasifica y elige en ComfyUI

Copiar páginaCopiar página

Haz una pregunta de sí o no, puntúa dos candidatos, clasifica entre tus opciones o elige la mejor imagen de un lote con los nodos Gemini Decision en ComfyUI.

Copiar páginaCopiar página

**Gemini Decision** es un conjunto de cuatro nodos asociados de Google Gemini que responden a una pregunta sobre texto, imágenes, audio o video y devuelven la respuesta como un valor que tu flujo de trabajo puede usar para ramificar. Un mismo modelo se presenta de cuatro formas: una compuerta de sí/no, una puntuación de 1 a 10, una opción de una lista que escribes y una selección de un lote de imágenes. Los nodos cobran por token de entrada a través de Comfy Credits. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer las tarifas.

## En qué destaca Gemini Decision

  * **Un modelo, cuatro formas de pregunta** : un veredicto sí/no con la probabilidad que lo respalda, una puntuación de 1 a 10, una elección de tu propia lista o una selección de un lote de imágenes
  * **Un filtro económico delante de un paso costoso** : haz la pregunta antes de la generación o la ampliación y desvía la rama rechazada para que nunca se ejecute
  * **El mejor de dos** : puntúa dos candidatos con la misma pregunta y deja que una regla matemática y un conmutador conserven el mejor
  * **Tu propia taxonomía** : `options` acepta una lista que tú escribes, desde el ángulo de cámara hasta la categoría de producto o la etiqueta de moderación
  * **Contexto multimodal** : la pregunta puede revisar hasta 16 imágenes, un clip de audio y un clip de video, además de texto
  * **Dos modelos** : `gemini-decision-2` y `gemini-decision-1` aparecen ambos en el menú desplegable de `model`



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

## Flujo de trabajo de Gemini Decision

La plantilla conecta los cuatro casos en un solo gráfico. Copia el caso que necesites, cambia la pregunta y ejecútalo. ![Plantilla de Gemini Decision con cuatro casos de decisión dispuestos en un solo flujo de trabajo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_decision-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “Gemini Decision 2” en la Biblioteca de plantillas

**Materiales de entrada**

## cyclist_in_rain_night_street.png

Imagen de demostración para la compuerta de sí/no

## ramen_bowl_top_view.png

Imagen de demostración para los casos de puntuación y selección

## girl_red_umbrella_station.png

Imagen de demostración para los casos de puntuación, elección y selección

Abrir la plantilla desde la Biblioteca de plantillas carga las imágenes por ti. Cuando importes el JSON descargado, descarga los archivos de arriba y selecciónalos en los nodos `Load Image` correspondientes.

### Los cuatro casos

Caso| Qué hace  
---|---  
**Una imagen, un veredicto**|  Una pregunta de sí o no y la probabilidad que hay detrás. `result` pasa a verdadero cuando `probability` supera `threshold`. Útil como compuerta de publicación: sujeto mirando a la cámara, fondo limpio, verificación de marca de agua o logotipo  
**Dos candidatos, un ganador**|  Cada imagen recibe su propia puntuación de 1 a 10 frente a la misma pregunta, una regla matemática compara los dos números y un `If/Else Switch` pasa el ganador al siguiente paso. Ambas llamadas se facturan  
**Clasificar en tus propias opciones**| `options` toma una opción por línea, de 2 a 255 líneas de hasta 128 caracteres. Agrega una opción comodín como `other` para que una entrada que no encaje en nada aun así tenga dónde ubicarse  
**Elegir al ganador de un lote**|  El nodo Pick Image ve todo el lote y `index` indica el ganador desde 0. Conéctalo a `Get Image from Batch` con `length` 1 para conservar una sola imagen. Agrega el prompt a `text` para elegir la imagen que coincida con él o deja `text` vacío para preguntar cuál es la mejor  
  
### Qué devuelven los nodos

Nodo| Salidas  
---|---  
`Google Gemini Decision (Yes/No)`| `result` (BOOLEANO), `answer` (“yes” o “no”), `probability` (0 a 1)  
`Google Gemini Decision (Score)`| `result` (BOOLEANO), `score` (1 a 10). `result` es verdadero cuando la puntuación alcanza `threshold`  
`Google Gemini Decision (Choice)`| `choice` (CADENA), `option_index` (INT, desde 0), `confidence` (0 a 1)  
`Google Gemini Decision (Pick Image)`| `index` (INT, desde 0), `confidence` (0 a 1)  
  
### Configuraciones que cambian la respuesta

Configuración| Qué hace  
---|---  
`model`| `gemini-decision-2` o `gemini-decision-1`. Las respuestas claras de sí obtienen alrededor de 0.97 a 0.99 en decision-2 y alrededor de 0.85 a 0.92 en decision-1  
`question`| Hasta 5,000 caracteres. Formúlala de modo que un sí sea el caso sobre el que actúes. Con varias entradas, nómbralas como `image_1`, `image_2`, `audio_1` o `video_1`  
`threshold`| En Yes/No: 0.01 a 0.99, 0.5 por defecto. En Score: 1 a 10, 6 por defecto. Auméntalo cuando un falso positivo sea costoso  
`options`| Solo en Choice, una opción por línea  
`text`| Texto opcional sobre el que trata la pregunta, como un prompt o una respuesta de LLM, hasta 20,000 caracteres  
`images`, `audio`, `video`| Contexto opcional para la pregunta: hasta 16 imágenes, un clip de audio y un clip de video  
  
## Páginas relacionadas

  * [Google Gemini](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini): el nodo de chat para la misma familia de modelos
  * [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing): tarifas por token para los nodos Decision



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/google/gemini-decision.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/google/gemini-decision)

[Claude](https://docs.comfy.org/es/tutorials/partner-nodes/anthropic/claude)[Gemini](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini)
