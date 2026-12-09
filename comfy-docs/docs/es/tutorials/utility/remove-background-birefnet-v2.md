---
url: https://docs.comfy.org/es/tutorials/utility/remove-background-birefnet-v2/
title: BiRefNet v2 en ComfyUI: eliminaci\u00f3n de fondo que conserva el cabello, los cables y los bordes finos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.548562+00:00
---

# BiRefNet v2 en ComfyUI: eliminación de fondo que conserva el cabello, los cables y los bordes finos - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/utility/remove-background-birefnet-v2/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
  * Eliminar el fondo con BiRefNet v2
  * Descargas de modelos de BiRefNet v2
  * Empezar



Segmentation & Background

# BiRefNet v2 en ComfyUI: eliminación de fondo que conserva el cabello, los cables y los bordes finos

Copiar páginaCopiar página

Elimina cualquier fondo en ComfyUI con BiRefNet v2. Cuatro checkpoints, recorte RGBA más el matte y un control de expansión del borde de la máscara.

Copiar páginaCopiar página

BiRefNet v2 es la segunda generación de BiRefNet, un modelo de eliminación de fondo que conserva la estructura delgada: hebras de cabello individuales, cables, malla, los bordes finos que suelen desaparecer. Carga una foto y devuelve el recorte con un fondo transparente además del matte, para que puedas comprobar qué se conservó.

## Aspectos destacados del modelo

  * **Bordes más finos** : el cabello, el pelaje, los cables y las mallas sobreviven al recorte
  * **Un sujeto claro** : funciona mejor en una imagen con un sujeto que puedas señalar
  * **Cuatro checkpoints** : recortes generales, una compilación lite rápida, fotos grandes y sujetos que se funden con el fondo
  * **Control de bordes** : `expand` agranda o reduce la máscara, y `0` la mantiene exactamente como la produjo el modelo
  * **Se ejecuta localmente** : compatible de forma nativa con ComfyUI, sin nodos adicionales que instalar

**Licencia** : el código del modelo es MIT. Los checkpoints están reempaquetados a partir de los pesos de [BiRefNet-V2](https://huggingface.co/ZhengPeng7/BiRefNet-V2-DIS5K) del autor, que se basan en un backbone DINOv3 con su propia licencia. **Qué se publica** : estos cuatro son los pesos de los benchmarks del artículo (DIS5K, objetos salientes de alta resolución y objetos camuflados). Los pesos de uso general para la eliminación de fondo y el matting del día a día aún no se publican, y el autor sigue remitiendo a BiRefNet v1 para esos casos, que tiene [su propia página](https://docs.comfy.org/es/tutorials/utility/remove-background-birefnet). Artículo y código: [arXiv 2611.11272](https://arxiv.org/abs/2611.11272) y [ZhengPeng7/BiRefNet-V2](https://github.com/ZhengPeng7/BiRefNet-V2). Los cuatro checkpoints cubren tareas diferentes. La plantilla carga el general; cambia el valor en el cargador del modelo para usar otro.

Checkpoint| Tamaño| Úsalo para  
---|---|---  
`birefnet_v2_dis5k_bf16`| 596 MB| Recortes generales con detalle fino. El predeterminado  
`birefnet_v2_lite_dis5k_bf16`| 68 MB| La misma tarea, aproximadamente el doble de rápida y algo menos precisa  
`birefnet_v2_hrsod_bf16`| 596 MB| El sujeto principal de una foto grande  
`birefnet_v2_cod_bf16`| 596 MB| Sujetos que se funden con su entorno  
  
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

## Eliminar el fondo con BiRefNet v2

Carga una foto y el flujo de trabajo devuelve el recorte con fondo transparente además de la máscara, para que puedas comprobar qué se conservó. ![Vista previa del flujo de trabajo para eliminar el fondo con BiRefNet v2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background-1.webp) ![Ejemplo de resultado del flujo de trabajo para eliminar el fondo con BiRefNet v2](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_birefnet_v2_remove_background.png)

## Descargar flujo de trabajo

Descarga el JSON o busca “Remove Background: BiRefNet v2” en la Biblioteca de plantillas

## Imagen de entrada: snowboarder_airborne.png

La foto que quieres recortar, o usa la tuya. Al abrir la plantilla desde la Biblioteca de plantillas se carga por ti; si importas el JSON descargado, descarga el archivo y selecciónalo en el nodo Load Image.

**Control de bordes** : `expand` agranda la máscara con un valor positivo y la reduce con un valor negativo. `0` mantiene la máscara exactamente como la produjo el modelo. **Fotos grandes** : el recorte se calcula a 1024 píxeles de forma predeterminada. Para el checkpoint HRSOD en una foto de alta resolución, sube `resolution` dentro del subgrafo a 2048 o más; de lo contrario, la máscara se calcula al tamaño menor y luego se escala. **Matte** : si quieres un matte suave para el cabello en lugar de un recorte duro, usa BiRefNet v1.

## Descargas de modelos de BiRefNet v2

Solo necesitas el checkpoint que vas a usar. Los cuatro están en la misma carpeta.

## Model: birefnet_v2_dis5k_bf16.safetensors

Recortes generales, 596 MB. Colócalo en `ComfyUI/models/background_removal/`

## Model: birefnet_v2_lite_dis5k_bf16.safetensors

Variante rápida, 68 MB. Colócalo en `ComfyUI/models/background_removal/`

## Model: birefnet_v2_hrsod_bf16.safetensors

Fotos de alta resolución, 596 MB. Colócalo en `ComfyUI/models/background_removal/`

## Model: birefnet_v2_cod_bf16.safetensors

Sujetos camuflados, 596 MB. Colócalo en `ComfyUI/models/background_removal/`

## Empezar

  1. Actualiza ComfyUI a la versión 0.48.0 o posterior, o usa la última [Comfy Desktop](https://www.comfy.org/download)
  2. En la Biblioteca de plantillas, busca `BiRefNet v2`
  3. Descarga el checkpoint `dis5k` y la foto de ejemplo
  4. Carga tu propia imagen en el nodo Load Image y ejecuta



¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/utility/remove-background-birefnet-v2.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/utility/remove-background-birefnet-v2)

[WeVisOne-VL](https://docs.comfy.org/es/tutorials/utility/wevisone-vl)[BiRefNet](https://docs.comfy.org/es/tutorials/utility/remove-background-birefnet)
