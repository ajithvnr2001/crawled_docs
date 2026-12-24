---
url: https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-decision-1/
title: HeyGen Decision 1 en ComfyUI: compuerta de s\u00ed/no y puntuaci\u00f3n - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:46.483895+00:00
---

# HeyGen Decision 1 en ComfyUI: compuerta de sí/no y puntuación - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-decision-1/

## En esta página

Volver arriba

  * Para qué sirve HeyGen Decision 1
  * Flujo de trabajo de HeyGen Decision 1
    * Los dos casos
    * Qué devuelven los nodos
    * Configuraciones que cambian la respuesta
  * Páginas relacionadas



HeyGen

# HeyGen Decision 1 en ComfyUI: compuerta de sí/no y puntuación

Copiar páginaCopiar página

Haz a HeyGen Decision 1 una pregunta de sí/no o con puntuación sobre texto, imágenes, audio o video y enruta el flujo de trabajo según la respuesta.

Copiar páginaCopiar página

**HeyGen Decision 1** es un modelo de Socio al que le haces una pregunta y, a cambio, recibes una respuesta que un flujo de trabajo puede usar para ramificarse. Lee texto, imágenes, audio o video y responde una pregunta de sí o no con una probabilidad, una puntuación de 1 a 10 o una elección de una lista de opciones. En ComfyUI, el mismo modelo se presenta como tres nodos: **HeyGen Decision (Yes/No)** , **HeyGen Decision (Score)** y **HeyGen Decision (Choice)**. La plantilla usa los dos primeros para filtrar y ordenar imágenes. Los nodos cobran por token de entrada mediante Créditos de Comfy. Consulta [Créditos de Nodos de Socio](https://docs.comfy.org/es/tutorials/partner-nodes/pricing) para conocer las tarifas.

## Para qué sirve HeyGen Decision 1

  * **Una puerta económica antes de un paso costoso** : pregunta primero y evita que la rama rechazada se ejecute
  * **El mejor de dos** : puntúa ambos candidatos con la misma pregunta y deja que una regla matemática conserve el mejor
  * **Cuatro tipos de entrada** : texto, hasta 4 imágenes, un clip de audio de hasta 30 minutos o un video de hasta 60 segundos
  * **Un umbral que tú estableces** : ajusta qué tan estricto es el veredicto afirmativo sin editar la pregunta
  * **Dos modelos** : `heygen-decision-1` y `heygen-decision-1-turbo` comparten las mismas entradas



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

## Flujo de trabajo de HeyGen Decision 1

La plantilla ejecuta dos casos en un mismo gráfico. Copia el caso que necesites, cambia la pregunta y ejecútalo. ![Plantilla de HeyGen Decision con una compuerta sí/no y una comparación con puntuación en un mismo flujo de trabajo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_heygen_decision_1-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “HeyGen Decision 1” en la Biblioteca de plantillas

**Materiales de entrada**

## cartoon_kid_inventor.png

Imagen de demostración para la compuerta sí/no y la primera puntuación

## tiefling_sorcerer.png

Imagen de demostración para la segunda puntuación

Al abrir la plantilla desde la Biblioteca de plantillas, las imágenes se cargan automáticamente. Cuando importes el JSON descargado, descarga los archivos de arriba y selecciónalos en los nodos `Load Image` correspondientes.

### Los dos casos

  * **Una imagen, un veredicto** : una pregunta de sí/no y la probabilidad que hay detrás. `result` pasa a verdadero cuando `probability` supera `threshold`. Formula la pregunta de modo que el sí sea el caso sobre el que actúas
  * **Dos imágenes, puntuadas y comparadas** : cada imagen recibe su propia puntuación de 1 a 10 frente a la misma pregunta, una regla matemática compara los dos números y un `If/Else Switch` envía el ganador a las etapas posteriores. Ambas llamadas se facturan



### Qué devuelven los nodos

Nodo| Salidas  
---|---  
`HeyGen Decision (Yes/No)`| `result` (BOOLEANO), `answer` (“yes” o “no”), `probability` (0 a 1)  
`HeyGen Decision (Score)`| `result` (BOOLEANO), `score` (1 a 10). `result` es verdadero cuando la puntuación alcanza `threshold`  
`HeyGen Decision (Choice)`| `choice` (CADENA), `option_index` (ENTERO, desde 0), `confidence` (0 a 1)  
  
### Configuraciones que cambian la respuesta

Configuración| Qué hace  
---|---  
`model`| `heygen-decision-1` o `heygen-decision-1-turbo`  
`question`| Hasta 5,000 caracteres. Con varias entradas, nómbralas como `image_1`, `image_2`, `audio_1` o `video_1`  
`threshold`| En Yes/No: 0.01 a 0.99, 0.5 por defecto. En Score: 1 a 10, 6 por defecto  
`options`| Solo para Choice, una opción por línea, de 2 a 255 opciones de hasta 128 caracteres  
`text`| Texto opcional sobre el que trata la pregunta, hasta 20,000 caracteres  
  
## Páginas relacionadas

  * [HeyGen Voice 1.0](https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-voice-1) y [HeyGen Avatar 6](https://docs.comfy.org/es/tutorials/partner-nodes/heygen/heygen-avatar-6): los otros modelos de socio de HeyGen
  * [Precios de los Nodos asociados](https://docs.comfy.org/es/tutorials/partner-nodes/pricing): tarifas por token de los nodos Decision



Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/heygen/heygen-decision-1.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/heygen/heygen-decision-1)

[Gemini](https://docs.comfy.org/es/tutorials/partner-nodes/google/gemini)[TypeSafe Jev](https://docs.comfy.org/es/tutorials/partner-nodes/typesafe/typesafe-jev)
