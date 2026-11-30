---
url: https://docs.comfy.org/tutorials/3d/idol/
title: Idol in ComfyUI: Image to 3D Gaussian Splat - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-30T20:02:37.023999+00:00
---

# Idol in ComfyUI: Image to 3D Gaussian Splat - ComfyUI

> Source: https://docs.comfy.org/tutorials/3d/idol/

## On this page

Back to top

  * Idol: Image to Gaussian Splat
  * What to change
  * Before you run
  * Model downloads



3D

# Idol in ComfyUI: Image to 3D Gaussian Splat

Copy pageCopy page

Idol is Comfy-Org’s TripoSplat fine-tune: turn one image into a 3D Gaussian splat, with BiRefNet cutting the backdrop and SPZ, GLB and video exports.

Copy pageCopy page

**Idol** is Comfy-Org’s fine-tune of TripoSplat. One image of a subject goes in, a 3D Gaussian splat comes out, and stylized characters and props read sharper than they do on the base model. The workflow runs the same nodes as [TripoSplat](https://docs.comfy.org/tutorials/3d/triposplat): only the checkpoints change, so the settings explained there apply here too. It needs ComfyUI 0.23.0 or newer.

## Idol: Image to Gaussian Splat

Load one subject on a clean background, then queue. Three branches run at once and write an orbit video, a `.spz` splat and a `.glb` mesh. ![Idol turning one photo of a polar bear playing a bass into a 3D Gaussian splat](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/3d_idol_image_to_gaussian_splat-1.webp)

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

## Download Workflow

Download JSON or search “Idol: Image to Gaussian Splat” in Template Library

**Input material**

## polar_bear_bass_player.png

`LoadImage` node 99

## What to change

  * **Image to Gaussian Splat** subgraph: `auto_remove_background` runs BiRefNet on the input, so turn it off when the image already has alpha. `num_gaussians` defaults to 262144, which matches the template’s point budget; a larger value only oversamples the same surface and costs VRAM and time.
  * **seed** is fixed at 46. Change it for variations of the surface detail. The silhouette always comes from the image.
  * Model selectors load the Idol checkpoints. Swap in the stock TripoSplat files to compare the two models on the same image.



## Before you run

  * One view in, one view out. The front reads well and the sides and back are inferred, so thin parts such as rails, strings or fur strands thin out or pick up colour from the removed backdrop.
  * The GLB branch runs SplatToMesh at resolution 384 and returns a multi-million-triangle mesh. It is slow and heavy, so skip it when the splat is the deliverable.



## Model downloads

Five files, 3.52 GB in total.

## Diffusion model: idol_fp16.safetensors

Idol checkpoint, 707 MB. Place in `ComfyUI/models/diffusion_models/`

## VAE: idol_decoder_fp16.safetensors

Splat decoder, 550 MB. Place in `ComfyUI/models/vae/`

## VAE: flux2-vae.safetensors

FLUX.2 VAE for image latents, 321 MB. Place in `ComfyUI/models/vae/`

## Vision encoder: dino_v3_vit_h_bf16.safetensors

DINOv3 image encoder, 1.57 GB. Place in `ComfyUI/models/clip_vision/`

## Background removal: birefnet.safetensors

BiRefNet matte, 424 MB. Place in `ComfyUI/models/background_removal/`

**Model Storage Location**
    
    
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
    

Weights: [Comfy-Org/Idol](https://huggingface.co/Comfy-Org/Idol) or the [ModelScope mirror](https://modelscope.cn/models/Comfy-Org/Idol). Upstream model: [speridlabs/idol](https://huggingface.co/speridlabs/idol). Base model: [VAST-AI-Research/TripoSplat](https://github.com/VAST-AI-Research/TripoSplat), [arXiv:2605.16355](https://arxiv.org/abs/2605.16355).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/3d/idol.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/3d/idol)

[OmniGen2](https://docs.comfy.org/tutorials/image/omnigen/omnigen2)[UltraTex](https://docs.comfy.org/tutorials/3d/ultratex)
