---
url: https://docs.comfy.org/es/tutorials/3d/comfy-tatami/
title: Comfy Tatami en ComfyUI: 5 mapas de material PBR desde imagen y texto - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:44.810666+00:00
---

# Comfy Tatami en ComfyUI: 5 mapas de material PBR desde imagen y texto - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/3d/comfy-tatami/

## En esta página

Volver arriba

  * Aspectos destacados del modelo
    * Comfy Tatami: Image to Material
    * Comfy Tatami: Text to Material



3D

# Comfy Tatami en ComfyUI: 5 mapas de material PBR desde imagen y texto

Copiar páginaCopiar página

Convierte textura o prompt en mapas de color base, normal, altura, rugosidad y oclusión ambiental con Comfy Tatami, cinco LoRAs sobre Qwen-Image-Edit-2509.

Copiar páginaCopiar página

**Comfy Tatami** convierte una textura de superficie en los cinco mapas que necesita un material PBR: color base, normal, altura, rugosidad y oclusión ambiental. Es un conjunto de cinco LoRAs para Qwen-Image-Edit-2509, una LoRA por mapa, cada una ajustada a partir de la LoRA Marigold v2 de su tarea base, y se ejecuta localmente en ComfyUI. Dos plantillas lo usan. Image to Material parte de una imagen de textura que ya tienes. Text to Material crea primero la textura: MiniMax H3 Image genera una superficie sin costuras de 2048 px a partir de tu prompt, y Comfy Tatami la convierte en los mapas.

## Aspectos destacados del modelo

  * **Cinco mapas por ejecución** : color base, normal, altura, rugosidad y oclusión ambiental, cada uno guardado como su propio PNG
  * **Una LoRA por mapa** : cada mapa tiene una LoRA dedicada y reutiliza el embedding de acondicionamiento y el VAE de Marigold v2 de su tarea base
  * **Repetición sin costuras integrada** : las plantillas repiten los mapas sin costuras mientras se generan, y la repetición se puede desactivar para una textura que no se repite
  * **Entrenado con recortes cenitales** : recortes de 1024 px de renders cenitales de materiales de 2048 px, por lo que las texturas cuadradas planas e iluminadas de forma uniforme en ese rango son las que mejor se ajustan
  * **Los mapas se integran directamente en un sombreador** : color base y normal como PNG de 8 bits, altura como escala de grises de 16 bits, rugosidad y oclusión ambiental como escala de grises de 8 bits
  * **Dos formas de empezar** : una imagen de textura existente, o un prompt de texto que genera primero la textura sin costuras

**Licencia** : Comfy Tatami tiene licencia Apache 2.0, igual que el checkpoint Qwen-Image-Edit-2509 con el que funciona. La plantilla Text to Material también carga MiniMax H3 Image y su codificador de texto Qwen3-VL, que tienen las licencias de la comunidad de MiniMax H3. **De dónde provienen los pesos** : [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) contiene las cinco LoRAs, los embeddings y VAEs de Marigold v2, y el checkpoint reempaquetado de Qwen-Image-Edit-2509. La base Marigold V2 es [huawei-bayerlab/marigold-v2-0](https://huggingface.co/huawei-bayerlab/marigold-v2-0). Los pesos de Text to Material están en [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image) y [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3).

### Comfy Tatami: Image to Material

Una imagen de textura de entrada, cinco mapas PBR de salida. ![Material de arenisca estratificada generado a partir de la textura de entrada de la plantilla, mostrado en una esfera de vista previa](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-1.webp) ![El mismo material en secciones que muestran cada mapa generado en una esfera](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-2.webp)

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

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Comfy Tatami: Image to Material” en Template Library

**Materiales de entrada** Carga una superficie plana, cenital y iluminada de forma uniforme en el nodo `LoadImage`:

## Imagen de entrada: stratified_sandstone.png

Una textura cuadrada vista desde arriba. Al abrir la plantilla desde Template Library, se carga automáticamente; si importas el JSON descargado, descarga el archivo y selecciónalo en el nodo Load Image.

**Cómo ejecutarlo** : las texturas cuadradas de entre 1024 y 2048 px, tomadas directamente desde arriba, son las que mejor encajan con los datos de entrenamiento. Los nodos de repetición están activados de forma predeterminada para una textura que se repite; ponlos en false para una imagen que no se repita, así sus bordes opuestos no se mezclan entre sí. Los mapas se guardan en `ComfyUI/output/` con los prefijos `tatami_basecolor`, `tatami_normal`, `tatami_height`, `tatami_roughness` y `tatami_ao`. Requiere ComfyUI **0.49.0** o una versión posterior. **Modelos**

## Modelo de difusión: qwen_image_edit_2509_int8_convrot.safetensors

Qwen-Image-Edit-2509, INT8, 20.5 GB. Colócalo en `ComfyUI/models/diffusion_models/`

## LoRA: comfy_tatami_basecolor.safetensors

Mapa de color base, 1.7 GB. Colócalo en `ComfyUI/models/loras/`

## LoRA: comfy_tatami_normal.safetensors

Mapa normal, 1.7 GB. Colócalo en `ComfyUI/models/loras/`

## LoRA: comfy_tatami_height.safetensors

Mapa de altura, 1.7 GB. Colócalo en `ComfyUI/models/loras/`

## LoRA: comfy_tatami_roughness.safetensors

Mapa de rugosidad, 1.7 GB. Colócalo en `ComfyUI/models/loras/`

## LoRA: comfy_tatami_ao.safetensors

Mapa de oclusión ambiental, 1.7 GB. Colócalo en `ComfyUI/models/loras/`

## Embedding: marigold_v2_albedo_conditioning.safetensors

Acondicionamiento de albedo de Marigold v2, 2.5 MB. Colócalo en `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_depth_conditioning.safetensors

Acondicionamiento de profundidad de Marigold v2, 2.3 MB. Colócalo en `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_normals_conditioning.safetensors

Acondicionamiento de normales de Marigold v2, 2.4 MB. Colócalo en `ComfyUI/models/embeddings/`

## VAE: marigold_v2_albedo_vae.safetensors

VAE de albedo para color base y rugosidad, 254 MB. Colócalo en `ComfyUI/models/vae/`

## VAE: marigold_v2_depth_log_stage2_vae.safetensors

VAE de profundidad para altura y oclusión ambiental, 254 MB. Colócalo en `ComfyUI/models/vae/`

## VAE: marigold_v2_normals_vae.safetensors

VAE de normales para el mapa normal, 254 MB. Colócalo en `ComfyUI/models/vae/`

**Ubicación de almacenamiento de los modelos**
    
    
    📂 ComfyUI/
    └── 📂 models/
        ├── 📂 diffusion_models/
        │   └── qwen_image_edit_2509_int8_convrot.safetensors
        ├── 📂 loras/
        │   ├── comfy_tatami_ao.safetensors
        │   ├── comfy_tatami_basecolor.safetensors
        │   ├── comfy_tatami_height.safetensors
        │   ├── comfy_tatami_normal.safetensors
        │   └── comfy_tatami_roughness.safetensors
        ├── 📂 embeddings/
        │   ├── marigold_v2_albedo_conditioning.safetensors
        │   ├── marigold_v2_depth_conditioning.safetensors
        │   └── marigold_v2_normals_conditioning.safetensors
        └── 📂 vae/
            ├── marigold_v2_albedo_vae.safetensors
            ├── marigold_v2_depth_log_stage2_vae.safetensors
            └── marigold_v2_normals_vae.safetensors
    

### Comfy Tatami: Text to Material

Escribe un prompt, obtén una textura sin costuras y, después, los mismos cinco mapas PBR a partir de ella. ![Material de suelo forestal generado a partir del prompt de texto, mostrado en una esfera de vista previa](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-1.webp)

## Ejecutar en Comfy Cloud

Abrir en Comfy Cloud

## Descargar flujo de trabajo

Descarga el JSON o busca “Comfy Tatami: Text to Material” en Template Library

**Cómo ejecutarlo** : describe una superficie vista directamente desde arriba en el prompt de **MiniMax H3 Image Conditioning**. El prompt incluido empieza con “Seamless tileable texture, flat top-down orthographic view of”, seguido de las instrucciones de material, iluminación y perspectiva, y ese inicio es la clave para que la superficie generada sea repetible sin costuras. La semilla del sampler es fija, así que cámbiala para obtener otra variación del mismo prompt. El nodo **Offset Image** desplaza la textura la mitad de su ancho y su alto para que compruebes que los bordes se repiten sin costuras, y es opcional. La textura se guarda como `texture_image` y los cinco mapas usan los mismos prefijos que la plantilla Image to Material. Requiere ComfyUI **0.49.0** o una versión posterior. **Modelos** Esta plantilla necesita el conjunto de Tatami de la sección anterior y tres archivos más para el paso de generación de la textura. Los archivos van en las mismas carpetas.

## Modelo de difusión: minimax_h3_image_pruned_int8_convrot.safetensors

MiniMax H3 Image, INT8, 21 GB. Colócalo en `ComfyUI/models/diffusion_models/`

## Codificador de texto: qwen3vl_32b_minimax_h3_int8_convrot.safetensors

Codificador de texto Qwen3-VL para MiniMax H3, 27.1 GB. Colócalo en `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_image_vae_fp16.safetensors

VAE de MiniMax H3 Image, 1.17 GB. Colócalo en `ComfyUI/models/vae/`

Última modificación el 24 de diciembre de 2026

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/3d/comfy-tatami.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/3d/comfy-tatami)

[Direct3D-V3](https://docs.comfy.org/es/tutorials/3d/direct3d-v3)[Seed3D 3.0](https://docs.comfy.org/es/tutorials/3d/seed3d-3-0)
