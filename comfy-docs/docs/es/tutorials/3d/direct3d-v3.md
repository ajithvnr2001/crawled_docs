---
url: https://docs.comfy.org/es/tutorials/3d/direct3d-v3/
title: Direct3D-V3 en ComfyUI: refinamiento de mallas 3D con IA hasta 1536 de resoluci\u00f3n - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.901859+00:00
---

# Direct3D-V3 en ComfyUI: refinamiento de mallas 3D con IA hasta 1536 de resolución - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/3d/direct3d-v3/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
    * Direct3D-V3: refinamiento de malla
  * Descarga de modelos



3D

# Direct3D-V3 en ComfyUI: refinamiento de mallas 3D con IA hasta 1536 de resolución

Copiar páginaCopiar página

Refina una malla 3D con Direct3D-V3 en ComfyUI, un transformer de diffusion voxel open-weights que añade detalle en tres etapas: 512, 1024 y 1536.

Copiar páginaCopiar página

**Direct3D-V3** refina una malla 3D gruesa en una detallada. Proviene de Nanjing University, DreamTech, The University of Hong Kong y la University of Oxford, y se publicó en SIGGRAPH Asia 2026. En lugar de difundir dentro de un latent comprimido, modela directamente rejillas de vóxeles SDF sin procesar con diffusion transformers sin latent, y ComfyUI lo ejecuta como una cascada de tres etapas de resolución: 512, 1024 y 1536. La plantilla incluida refina una malla que ya tienes. Aportas la malla gruesa junto con una vista frontal de ella, y el modelo esculpe el detalle de la superficie que le falta a la malla gruesa.

## Aspectos destacados del modelo

  * **Detalle sobre una malla que tú aportas** : la malla gruesa fija la forma y las proporciones generales, y el modelo añade la geometría de superficie encima de ella
  * **Tres etapas de resolución** : rejillas de 512, 1024 y 1536, cada una con su propio checkpoint, donde la etapa superior refina el resultado de la inferior
  * **Cualquier vista adicional ayuda** : la vista frontal es requerida, y las vistas opcionales de arriba, abajo, izquierda, derecha y atrás corrigen cada una la superficie que encaran
  * **Los renders de arcilla y de mapa de normales concentran más detalle** : el relieve fino que solo está pintado en una foto a color se pierde en su mayoría, así que entrega al modelo un render de arcilla o de normales sin textura de cada vista
  * **Solo geometría** : la salida es un GLB sin textura, listo para una pasada de texturizado como [UltraTex](https://docs.comfy.org/es/tutorials/3d/ultratex)
  * **Pesos abiertos, se ejecuta de forma local** : sin Clave API, checkpoints MIT

**Licencia** : los checkpoints de Direct3D-V3 son MIT. El codificador de visión DINOv3 que condiciona la cascada, y el modelo BiRefNet v2 que el flujo de trabajo usa para recortar las vistas de entrada, se publican bajo la DINOv3 License. **De dónde vienen los pesos** : [Comfy-Org/Direct3D-v3](https://huggingface.co/Comfy-Org/Direct3D-v3) reempaqueta los checkpoints de difusión y el codificador DINOv3 para ComfyUI, a partir de la publicación de los autores [wushuang98/Direct3D-V3](https://huggingface.co/wushuang98/Direct3D-V3). Artículo: [arXiv 2611.26511](https://arxiv.org/abs/2611.26511); código: [DreamTechAI/Direct3D-V3](https://github.com/DreamTechAI/Direct3D-V3).

### Direct3D-V3: refinamiento de malla

Refina una malla tosca con dos renders de arcilla. La malla del ejemplo es un búho: los ojos ganan anillos esculpidos y el pecho gana plumas en capas. ![Malla de búho tosca antes del refinamiento con Direct3D-V3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_direct3d_v3_refine-2.webp) ![Malla de búho después del refinamiento con Direct3D-V3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_direct3d_v3_refine-1.webp)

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

## Descargar flujo de trabajo

Descarga el JSON o busca “Direct3D-V3: Mesh Refinement” en la Biblioteca de plantillas

**Materiales de entrada**

## midnight_owl.obj

La malla tosca que se va a refinar, cargada en Load 3D (Advanced). Al abrir la plantilla desde la Biblioteca de plantillas se carga por ti.

## midnight_owl_front.png

La vista frontal, alineada con la malla.

## midnight_owl_top.png

La vista superior, con la parte trasera del sujeto en la parte superior de la imagen.

**Cómo ejecutarlo** : carga tu malla orientada hacia +Z con Y hacia arriba y haz coincidir la imagen frontal con esa vista. La vista superior se toma recta hacia abajo, con la espalda del sujeto en la parte superior de la imagen. El flujo de trabajo elimina los fondos por ti, así que los JPG y PNG funcionan sin canal alfa ni una máscara aparte. Si solo tienes una vista frontal, desconecta ambas entradas de arriba en el nodo **Direct3D-V3 Conditioning**. Por defecto se ejecutan las tres etapas; para una prueba rápida, conecta el sampler 512 a **Direct3D-V3 Decode** y salta las etapas posteriores. La malla refinada se escribe en `ComfyUI/output/3d/3d_direct3d_v3_refine.glb`. Requiere ComfyUI **0.49.0** o superior.

## Descarga de modelos

Se necesitan cinco archivos: los tres checkpoints de etapa, el codificador de visión DINOv3 que los condiciona y BiRefNet v2 para recortar las vistas. Cada etapa carga el checkpoint que coincide con su tamaño de rejilla.

## Modelo de difusión: direct3d_v3_512_int8_convrot.safetensors

Etapa 512, 1.35 GB. Colócalo en `ComfyUI/models/diffusion_models/`

## Modelo de difusión: direct3d_v3_1024_int8_convrot.safetensors

Etapa 1024, 1.35 GB. Colócalo en `ComfyUI/models/diffusion_models/`

## Modelo de difusión: direct3d_v3_1536_int8_convrot.safetensors

Etapa 1536, 1.35 GB. Colócalo en `ComfyUI/models/diffusion_models/`

## Visión CLIP: dino_v3_vit_h_bf16.safetensors

Codificador de imagen DINOv3 ViT-H/16+, 1.68 GB. Colócalo en `ComfyUI/models/clip_vision/`

## Eliminación de fondo: birefnet_v2_dis5k_bf16.safetensors

BiRefNet v2, recorta el sujeto de cada vista, 625 MB. Colócalo en `ComfyUI/models/background_removal/`

**Ubicación de almacenamiento de los modelos**
    
    
    📂 ComfyUI/
    └── 📂 models/
        ├── 📂 background_removal/
        │   └── birefnet_v2_dis5k_bf16.safetensors
        ├── 📂 clip_vision/
        │   └── dino_v3_vit_h_bf16.safetensors
        └── 📂 diffusion_models/
            ├── direct3d_v3_512_int8_convrot.safetensors
            ├── direct3d_v3_1024_int8_convrot.safetensors
            └── direct3d_v3_1536_int8_convrot.safetensors
    

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/3d/direct3d-v3.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/3d/direct3d-v3)

[OmniGen2](https://docs.comfy.org/es/tutorials/image/omnigen/omnigen2)[Comfy Tatami](https://docs.comfy.org/es/tutorials/3d/comfy-tatami)
