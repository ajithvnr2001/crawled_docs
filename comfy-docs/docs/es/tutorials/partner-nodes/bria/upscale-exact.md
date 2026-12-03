---
url: https://docs.comfy.org/es/tutorials/partner-nodes/bria/upscale-exact/
title: Bria Upscale Exact en ComfyUI: escala im\u00e1genes 4x - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:48:15.307186+00:00
---

# Bria Upscale Exact en ComfyUI: escala imágenes 4x - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/partner-nodes/bria/upscale-exact/

## En esta página

Volver arriba

  * Bria Upscale Exact
  * Lo que debes saber



Bria

# Bria Upscale Exact en ComfyUI: escala imágenes 4x

Copiar páginaCopiar página

Escala una imagen hasta 4x con el nodo socio Bria Upscale Exact en ComfyUI y conserva el detalle original con un límite de 70 megapíxeles.

Copiar páginaCopiar página

Bria Upscale Exact amplía una imagen por el factor que elijas, de 1x a 4x, y reconstruye texturas finas y bordes definidos en el proceso. No regenera la imagen, así que el resultado ampliado se mantiene fiel a la fuente. No hay prompt de texto: el nodo reconstruye el detalle, no dibuja contenido nuevo.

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

## Bria Upscale Exact

La plantilla escala 4x una foto de producto de 512x512 a 2048x2048 y coloca la entrada y el resultado uno junto al otro en un nodo **Image Compare**. ![Vista previa del flujo de trabajo Bria Upscale Exact](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-1.webp)

## Descargar flujo de trabajo

Descarga el JSON o busca “Image Upscale: Bria Upscale Exact” en la Biblioteca de plantillas

**Material de entrada**

## pocket_watch_on_linen.png

Cárgala en el nodo `LoadImage`. Una fuente de 512x512, ampliada 4x en la plantilla

![Imagen de entrada](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pocket_watch_on_linen.png)![Salida de Bria Upscale Exact](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_upscale_exact.png)

## Lo que debes saber

  * **Factor** : `upscale_factor` acepta cualquier valor de 1.0 a 4.0 en pasos de 0.1 y multiplica ambos lados. La salida está limitada a 70 megapíxeles.
  * **Por encima del límite** : con `auto_downscale` desactivado, una imagen que superaría el límite se detiene con un error que indica el factor máximo admitido. Actívalo para que el nodo elija ese factor o para reducir primero una entrada de más de 16.777.216 píxeles (4096x4096).
  * **Límites de entrada** : como mínimo 256x256, como máximo 16.777.216 píxeles (4096x4096), y una relación de aspecto de 15.9:1 como máximo.
  * **Semilla** : solo cambia el detalle fino que añade el modelo. La misma semilla y la misma imagen dan el mismo resultado.



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/partner-nodes/bria/upscale-exact.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/partner-nodes/bria/upscale-exact)

[Beeble Switchx](https://docs.comfy.org/es/tutorials/partner-nodes/beeble/beeble-switchx)[Try-on de producto](https://docs.comfy.org/es/tutorials/partner-nodes/bria/product-compositing)
