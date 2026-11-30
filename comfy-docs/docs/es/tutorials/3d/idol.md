---
url: https://docs.comfy.org/es/tutorials/3d/idol/
title: Idol en ComfyUI: de imagen a splat gaussiano 3D - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:36.932249+00:00
---

# Idol en ComfyUI: de imagen a splat gaussiano 3D - ComfyUI

> Source: https://docs.comfy.org/es/tutorials/3d/idol/

## En esta página

Volver arriba

  * Idol: Image to Gaussian Splat
  * Qué cambiar
  * Antes de ejecutar
  * Descargas de modelos



3D

# Idol en ComfyUI: de imagen a splat gaussiano 3D

Copiar páginaCopiar página

Idol es el fine-tune TripoSplat de Comfy-Org: convierte una imagen en un splat gaussiano 3D, con BiRefNet recortando el fondo y exportación a SPZ, GLB y video.

Copiar páginaCopiar página

**Idol** es el fine-tune de TripoSplat de Comfy-Org. Entra una imagen de un sujeto, sale un splat gaussiano 3D, y los personajes y accesorios estilizados se ven más nítidos que en el modelo base. El flujo de trabajo ejecuta los mismos nodos que [TripoSplat](https://docs.comfy.org/es/tutorials/3d/triposplat): solo cambian los checkpoints, así que las configuraciones explicadas allí también se aplican aquí. Requiere ComfyUI 0.23.0 o superior.

## Idol: Image to Gaussian Splat

Carga un solo sujeto sobre un fondo limpio y luego envía a la cola. Tres ramas se ejecutan a la vez y generan un video en órbita, un splat `.spz` y una malla `.glb`. ![Idol convierte una foto de un oso polar tocando el bajo en un splat gaussiano 3D](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_idol_image_to_gaussian_splat-1.webp)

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

Descarga el JSON o busca “Idol: Image to Gaussian Splat” en la Biblioteca de plantillas

**Material de entrada**

## polar_bear_bass_player.png

Nodo `LoadImage` 99

## Qué cambiar

  * Subgrafo **Image to Gaussian Splat** : `auto_remove_background` ejecuta BiRefNet en la entrada, así que desactívalo cuando la imagen ya tenga canal alfa. `num_gaussians` tiene un valor predeterminado de 262144, que coincide con el presupuesto de puntos de la plantilla; un valor mayor solo sobremuestrea la misma superficie y consume VRAM y tiempo.
  * La semilla está fijada en 46. Cámbiala para obtener variaciones del detalle de la superficie. La silueta siempre proviene de la imagen.
  * Los selectores de modelo cargan los checkpoints de Idol. Sustituye por los archivos TripoSplat originales para comparar ambos modelos en la misma imagen.



## Antes de ejecutar

  * Una vista de entrada, una vista de salida. El frente se ve bien y los laterales y la parte trasera se infieren, así que las partes delgadas como rieles, cordones o mechones de pelaje se adelgazan o toman color del fondo que se eliminó.
  * La rama GLB ejecuta SplatToMesh con resolución 384 y devuelve una malla de varios millones de triángulos. Es lenta y pesada, así que sáltala cuando el splat sea el resultado final.



## Descargas de modelos

Cinco archivos, 3.52 GB en total.

## Modelo de difusión: idol_fp16.safetensors

Checkpoint Idol, 707 MB. Colócalo en `ComfyUI/models/diffusion_models/`

## VAE: idol_decoder_fp16.safetensors

Decodificador de splats, 550 MB. Colócalo en `ComfyUI/models/vae/`

## VAE: flux2-vae.safetensors

VAE FLUX.2 para los latents de imagen, 321 MB. Colócalo en `ComfyUI/models/vae/`

## Codificador de visión: dino_v3_vit_h_bf16.safetensors

Codificador de imagen DINOv3, 1.57 GB. Colócalo en `ComfyUI/models/clip_vision/`

## Eliminación de fondo: birefnet.safetensors

Matte de BiRefNet, 424 MB. Colócalo en `ComfyUI/models/background_removal/`

**Ubicación de almacenamiento de los modelos**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── idol_fp16.safetensors
    │   ├── 📂 vae/
    │   │   ├── idol_decoder_fp16.safetensors
    │   │   └── flux2-vae.safetensors
    │   ├── 📂 clip_vision/
    │   │   └── dino_v3_vit_h_bf16.safetensors
    │   └── 📂 background_removal/
    │       └── birefnet.safetensors
    

Pesos: [Comfy-Org/Idol](https://huggingface.co/Comfy-Org/Idol) o el [espejo de ModelScope](https://modelscope.cn/models/Comfy-Org/Idol). Modelo original: [speridlabs/idol](https://huggingface.co/speridlabs/idol). Modelo base: [VAST-AI-Research/TripoSplat](https://github.com/VAST-AI-Research/TripoSplat), [arXiv:2605.16355](https://arxiv.org/abs/2605.16355).

¿Esta página le ayudó?

SíNo

[Sugerir cambios](https://github.com/comfy-org/docs/edit/main/es/tutorials/3d/idol.mdx)[Reportar problema](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/es/tutorials/3d/idol)

[OmniGen2](https://docs.comfy.org/es/tutorials/image/omnigen/omnigen2)[UltraTex](https://docs.comfy.org/es/tutorials/3d/ultratex)
