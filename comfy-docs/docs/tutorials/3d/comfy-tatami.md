---
url: https://docs.comfy.org/tutorials/3d/comfy-tatami/
title: Comfy Tatami: image and text to 5 PBR material maps in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.046564+00:00
---

# Comfy Tatami: image and text to 5 PBR material maps in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/3d/comfy-tatami/

## On this page

Back to top

  * Model highlights
    * Comfy Tatami: Image to Material
    * Comfy Tatami: Text to Material



3D

# Comfy Tatami: image and text to 5 PBR material maps in ComfyUI

Copy pageCopy page

Turn a texture photo or a text prompt into basecolor, normal, height, roughness and ambient occlusion maps in ComfyUI with Comfy Tatami, five LoRAs on Qwen-Image-Edit-2509.

Copy pageCopy page

**Comfy Tatami** turns a surface texture into the five maps a PBR material needs: basecolor, normal, height, roughness and ambient occlusion. It is a set of five LoRAs for Qwen-Image-Edit-2509, one LoRA per map, each fine-tuned from the Marigold v2 LoRA of its base task, and it runs locally in ComfyUI. Two templates use it. Image to Material takes a texture image you already have. Text to Material writes the texture first: MiniMax H3 Image generates a 2048 px seamless surface from your prompt, and Comfy Tatami turns that into the maps.

## Model highlights

  * **Five maps per run** : basecolor, normal, height, roughness and ambient occlusion, each saved as its own PNG
  * **One LoRA per map** : every map has a dedicated LoRA and reuses the Marigold v2 conditioning embedding and VAE of its base task
  * **Seamless tiling built in** : the templates tile the maps while they generate, and the tiling can be switched off for a texture that does not repeat
  * **Trained on top-down crops** : 1024 px crops of 2048 px top-down material renders, so flat, evenly lit square textures in that range match it best
  * **Maps drop straight into a shader** : basecolor and normal as 8-bit PNG, height as 16-bit grayscale, roughness and ambient occlusion as 8-bit grayscale
  * **Two ways in** : an existing texture image, or a text prompt that generates the seamless texture first

**Licence** : Comfy Tatami is Apache 2.0, and so is the Qwen-Image-Edit-2509 checkpoint it runs on. The Text to Material template also loads MiniMax H3 Image and its Qwen3-VL text encoder, which carry the MiniMax H3 community licences. **Where the weights come from** : [Comfy-Org/Comfy-Tatami](https://huggingface.co/Comfy-Org/Comfy-Tatami) holds the five LoRAs, the Marigold v2 embeddings and VAEs, and the repackaged Qwen-Image-Edit-2509 checkpoint. The Marigold V2 base is [huawei-bayerlab/marigold-v2-0](https://huggingface.co/huawei-bayerlab/marigold-v2-0). The Text to Material weights are in [Comfy-Org/MiniMax-H3-Image](https://huggingface.co/Comfy-Org/MiniMax-H3-Image) and [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3).

### Comfy Tatami: Image to Material

One texture image in, five PBR maps out. ![Stratified sandstone material generated from the template's input texture, shown on a preview sphere](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-1.webp) ![The same material in slices that show each generated map on one sphere](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_i2mat-2.webp)

  * Local users

  * Cloud users




Make sure your ComfyUI is updated.

  * [Download ComfyUI](https://www.comfy.org/download)
  * [Update Guide](https://docs.comfy.org/installation/update_comfyui)

Workflows in this guide can be found in the [Workflow Templates](https://docs.comfy.org/interface/features/template). If you can’t find them in the template, your ComfyUI may be outdated.If nodes are missing when loading a workflow, possible reasons:

  1. You are not using the latest ComfyUI version (Nightly version)
  2. Some nodes failed to import at startup



  * [Cloud](https://cloud.comfy.org) will update after ComfyUI stable release.

So, if you find any core node missing in this document, it might be because the new core nodes have not yet been released in the latest stable version. Please wait for the next stable release.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Comfy Tatami: Image to Material” in Template Library

**Input materials** Load a flat, top-down, evenly lit surface in the `LoadImage` node:

## Input image: stratified_sandstone.png

A square top-down texture. Opening the template from Template Library loads it for you; if you import the downloaded JSON, download the file and select it in the Load Image node.

**Running it** : square textures around 1024 to 2048 px, shot straight from above, match the training data best. The tiling nodes default to on for a texture that repeats; set them to false for an image that does not, so its opposite edges do not blend into each other. The maps are written to `ComfyUI/output/` with the prefixes `tatami_basecolor`, `tatami_normal`, `tatami_height`, `tatami_roughness` and `tatami_ao`. Needs ComfyUI **0.49.0** or newer. **Models**

## Diffusion model: qwen_image_edit_2509_int8_convrot.safetensors

Qwen-Image-Edit-2509, INT8, 20.5 GB. Place in `ComfyUI/models/diffusion_models/`

## LoRA: comfy_tatami_basecolor.safetensors

Basecolor map, 1.7 GB. Place in `ComfyUI/models/loras/`

## LoRA: comfy_tatami_normal.safetensors

Normal map, 1.7 GB. Place in `ComfyUI/models/loras/`

## LoRA: comfy_tatami_height.safetensors

Height map, 1.7 GB. Place in `ComfyUI/models/loras/`

## LoRA: comfy_tatami_roughness.safetensors

Roughness map, 1.7 GB. Place in `ComfyUI/models/loras/`

## LoRA: comfy_tatami_ao.safetensors

Ambient occlusion map, 1.7 GB. Place in `ComfyUI/models/loras/`

## Embedding: marigold_v2_albedo_conditioning.safetensors

Marigold v2 albedo conditioning, 2.5 MB. Place in `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_depth_conditioning.safetensors

Marigold v2 depth conditioning, 2.3 MB. Place in `ComfyUI/models/embeddings/`

## Embedding: marigold_v2_normals_conditioning.safetensors

Marigold v2 normals conditioning, 2.4 MB. Place in `ComfyUI/models/embeddings/`

## VAE: marigold_v2_albedo_vae.safetensors

Albedo VAE for basecolor and roughness, 254 MB. Place in `ComfyUI/models/vae/`

## VAE: marigold_v2_depth_log_stage2_vae.safetensors

Depth VAE for height and ambient occlusion, 254 MB. Place in `ComfyUI/models/vae/`

## VAE: marigold_v2_normals_vae.safetensors

Normals VAE for the normal map, 254 MB. Place in `ComfyUI/models/vae/`

**Model storage location**
    
    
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

Write a prompt, get a seamless texture, then the same five PBR maps from it. ![Forest floor material generated from the text prompt, shown on a preview sphere](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_tatami_t2mat-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Comfy Tatami: Text to Material” in Template Library

**Running it** : describe a surface seen from directly above in the **MiniMax H3 Image Conditioning** prompt. The shipped prompt opens with “Seamless tileable texture, flat top-down orthographic view of”, then the material, lighting and perspective instructions, and that opening is what keeps the generated surface tileable. The sampler seed is fixed, so change it to get another variation of the same prompt. The **Offset Image** node shifts the texture by half its width and height so you can check that the edges tile, and it is optional. The texture is saved as `texture_image` and the five maps use the same prefixes as the Image to Material template. Needs ComfyUI **0.49.0** or newer. **Models** This template needs the Tatami set from the section above plus three more files for the texture generation step. The files go in the same folders.

## Diffusion model: minimax_h3_image_pruned_int8_convrot.safetensors

MiniMax H3 Image, INT8, 21 GB. Place in `ComfyUI/models/diffusion_models/`

## Text encoder: qwen3vl_32b_minimax_h3_int8_convrot.safetensors

Qwen3-VL text encoder for MiniMax H3, 27.1 GB. Place in `ComfyUI/models/text_encoders/`

## VAE: minimax_h3_image_vae_fp16.safetensors

MiniMax H3 Image VAE, 1.17 GB. Place in `ComfyUI/models/vae/`

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/3d/comfy-tatami.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/3d/comfy-tatami)

[Direct3D-V3](https://docs.comfy.org/tutorials/3d/direct3d-v3)[Seed3D 3.0](https://docs.comfy.org/tutorials/3d/seed3d-3-0)
