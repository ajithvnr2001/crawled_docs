---
url: https://docs.comfy.org/es/tutorials/partner-nodes/typesafe/typesafe-jev/
title: TypeSafe Jev: Gate, Score, Classify y Pick en ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:47.090989+00:00
---

# TypeSafe Jev: Gate, Score, Classify y Pick en ComfyUI - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/typesafe/typesafe-jev/

## En esta página

Volver arriba

  * En qué destaca TypeSafe Jev
  * Flujo de trabajo de TypeSafe Jev
    * Los cuatro casos
    * Qué devuelven los nodos
    * Configuraciones que cambian la respuesta
  * Páginas relacionadas



TypeSafe

# TypeSafe Jev: Gate, Score, Classify y Pick en ComfyUI

Copiar páginaCopiar página

Pregunta sí o no, puntúa candidatos, clasifica en tus categorías o elige la mejor imagen de un lote con los cuatro nodos TypeSafe Jev en ComfyUI.

Copiar páginaCopiar página

**TypeSafe Jev** responde una pregunta sobre texto, imágenes o ambos y devuelve un valor con el que el gráfico puede ramificarse. ComfyUI expone el modelo de cuatro formas: una compuerta de sí/no, una puntuación del 1 al 10, una elección de una lista que tú escribes y una selección de un lote de imágenes. Los nodos facturan por token de entrada mediante Comfy Credits. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para ver las tarifas.

## En qué destaca TypeSafe Jev

  * **Un modelo, cuatro formas de pregunta** : un veredicto de sí/no con su probabilidad, una puntuación de 1 a 10, una opción de tu propia lista o una selección de un lote
  * **Una barrera económica delante de un paso costoso** : coloca la pregunta antes de la generación y desvía la rama rechazada para que nunca se ejecute
  * **Lotes más grandes** : hasta 32 imágenes en una sola pregunta. Si hay más de 4, se envían con un tamaño menor
  * **Tu propia taxonomía** : `options` acepta una lista que tú escribes, desde tamaño de plano hasta categoría de producto o etiqueta de moderación
  * **Texto, imágenes o ambos** : conecta un prompt o la respuesta de un LLM como texto, un lote de imágenes o ambos



## Llámalo desde código

Llámalo por HTTP a través de Comfy Router, con fragmentos de Python, TypeScript, Swift y cURL para copiar y pegar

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

## Flujo de trabajo de TypeSafe Jev

La plantilla conecta los cuatro casos en un solo gráfico. Copia el caso que necesites, cambia la pregunta y ejecútalo. ![Plantilla TypeSafe Jev con cuatro casos de decisión distribuidos en un flujo de trabajo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_typesafe_jev_decision-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descargar JSON o buscar “TypeSafe Jev” en la Biblioteca de plantillas

**Materiales de entrada**

## cyclist_in_rain_night_street.png

Imagen de demostración para los casos de puntuación y selección

## ramen_bowl_top_view.png

Imagen de demostración para los casos de elección y selección

## girl_red_umbrella_station.png

Imagen de demostración para la compuerta sí/no y los casos de puntuación

Abrir la plantilla desde la Biblioteca de plantillas carga las imágenes automáticamente. Cuando importes el JSON descargado, descarga los archivos anteriores y selecciónalos en los nodos `Load Image` correspondientes.

### Los cuatro casos

Caso| Qué hace  
---|---  
**Una imagen, un veredicto**|  Una pregunta de sí/no y la probabilidad que la respalda. `result` pasa a verdadero cuando `probability` supera `threshold`. Útil como compuerta de publicación: sujeto frente a la cámara, fondo limpio, verificación de marca de agua o logotipo  
**Dos candidatos, un ganador**|  Cada imagen recibe su propia puntuación de 1 a 10 frente a la misma pregunta, una regla matemática compara los dos números y un `If/Else Switch` pasa el ganador al siguiente paso. Ambas llamadas se facturan  
**Clasifica entre tus propias opciones**| `options` acepta una opción por línea, de 2 a 50 líneas de hasta 40 caracteres. Agrega una opción comodín como `other` para que una entrada que no encaje en nada igual tenga un destino  
**Elige al ganador de un lote**|  El nodo Pick Image ve el lote y `index` nombra al ganador desde 0. Conéctalo a `Get Image from Batch` con `length` 1 para conservar una imagen. Agrega el prompt a `text` para elegir la imagen que coincida con él o deja `text` vacío para preguntar cuál es mejor. De 2 a 32 imágenes  
  
### Qué devuelven los nodos

Nodo| Salidas  
---|---  
`TypeSafe Jev (Yes/No)`| `result` (BOOLEANO), `answer` (“yes” or “no”), `probability` (0 a 1)  
`TypeSafe Jev (Score)`| `result` (BOOLEANO), `score` (1 a 10). `result` es verdadero cuando la puntuación alcanza `threshold`  
`TypeSafe Jev (Choice)`| `choice` (CADENA), `option_index` (ENTERO, desde 0), `confidence` (0 a 1)  
`TypeSafe Jev (Pick Image)`| `index` (ENTERO, desde 0), `confidence` (0 a 1)  
  
### Configuraciones que cambian la respuesta

Configuración| Qué hace  
---|---  
`model`| `jev-1.14.0`  
`question`| Hasta 1,000 caracteres. Formúlala de modo que el sí sea el caso sobre el que actúas. Con varias entradas, nómbralas como `image_1`, `image_2` y así sucesivamente  
`threshold`| En Yes/No: de 0.01 a 0.99, 0.5 por defecto. En Score: de 1 a 10, 5 por defecto. Auméntalo cuando un falso positivo resulte costoso  
`options`| Solo Choice, una opción por línea  
`text`| Texto opcional sobre el que trata la pregunta, como un prompt o una respuesta de LLM, hasta 3,000 caracteres  
`images`| Imágenes opcionales sobre las que trata la pregunta, hasta 32  
  
## Páginas relacionadas

  * [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing): tarifas por token para Jev
  * [Jev 1.14.0 en Comfy Router](https://docs.comfy.org/es/development/comfy-router/models/typesafe/jev-1-14-0/code): el mismo modelo por HTTP



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/typesafe/typesafe-jev.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/typesafe/typesafe-jev)

[HeyGen Decision 1](https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-decision-1)[Chat](https://docs.comfy.org/es/tutorials/partner-nodes/openai/chat)
