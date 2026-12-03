---
url: https://docs.comfy.org/es/tutorials/partner-nodes/tripo/tripo-3-5/
title: Tripo H3.5 en ComfyUI: 3D a partir de texto, imagen y vistas - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.838484+00:00
---

# Tripo H3.5 en ComfyUI: 3D a partir de texto, imagen y vistas - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/tripo/tripo-3-5/

## En esta página

Volver arriba

  * Tripo H3.5: Text to Model
  * Tripo H3.5: imagen a modelo
  * Tripo H3.5: de varias vistas a modelo
  * Lo que debes saber



Tripo

# Tripo H3.5 en ComfyUI: 3D a partir de texto, imagen y vistas

Copiar páginaCopiar página

Crea modelos 3D con nodos asociados de Tripo H3.5 en ComfyUI: más detalle en piezas finas y formas hundidas que 3.1, y ampliación de entrada en tres plantillas.

Copiar páginaCopiar página

Tripo H3.5 es una nueva versión del modelo dentro de los Nodos asociados de Tripo, no un nodo separado. Selecciona `v3.5-20261108` en `model_version` y los mismos nodos de texto, imagen y multivista ejecutan el modelo más reciente. Resuelve mejor las partes delgadas y las formas con cavidades que `v3.1-20260211`.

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

## Tripo H3.5: Text to Model

Describe el objeto y el nodo primero genera una imagen conceptual y luego modela la geometría a partir de ella. La plantilla escribe un prompt detallado y devuelve una malla GLB o FBX junto con un id de tarea para los nodos Tripo Rig y Retarget. ![Vista previa del flujo de trabajo Tripo H3.5: Text to Model](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_text_to_model-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Tripo H3.5: Text to Model” en la Biblioteca de plantillas

## Tripo H3.5: imagen a modelo

Sube una imagen de referencia. Una sola vista clara del sujeto funciona mejor. ![Vista previa del flujo de trabajo Tripo H3.5: imagen a modelo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_image_to_model-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Tripo H3.5: Image to Model” en la Biblioteca de plantillas

**Material de entrada**

## api_tripo3_5_image_to_model_input.png

Cárgala en el nodo `LoadImage`

## Tripo H3.5: de varias vistas a modelo

Sube hasta cuatro vistas del mismo objeto. Las vistas adicionales cubren la forma de manera más completa, incluidas las zonas hundidas y ocultas. ![Vista previa del flujo de trabajo Tripo H3.5: de varias vistas a modelo](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_multiview_to_model-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Tripo H3.5: Multiview to Model” en la Biblioteca de plantillas

**Materiales de entrada**

## front.png

Vista frontal

## left.png

Vista izquierda

## right.png

Vista derecha

## back.png

Vista trasera

## Lo que debes saber

  * **IDs de versión** : `v3.5-20261108` es H3.5, `v3.1-20260211` es el modelo anterior y `v3.0-20250812` es la opción más ligera.
  * **Ampliación de la entrada** : `upscale` amplía la entrada antes del modelado. Solo existe en H3.5, y la ganancia real aparece en fuentes de menos de unos 256 px.
  * **Presupuesto de geometría** : con `face_limit` en -1, Tripo decide. En H3.5 son unas 1.9M de caras con geometría Estándar y unas 4.7M con la detallada. La Estándar admite hasta 2M de caras y la detallada hasta 5M.
  * **Salida en quads** : `quad` solicita una malla de quads, que Tripo limita a 150,000 caras.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/tripo/tripo-3-5.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/tripo/tripo-3-5)

[Generación de modelos](https://docs.comfy.org/es/tutorials/partner-nodes/rodin/model-generation)[Tripo P2](https://docs.comfy.org/es/tutorials/partner-nodes/tripo/tripo-p2)
