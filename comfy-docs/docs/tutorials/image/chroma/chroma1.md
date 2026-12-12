---
url: https://docs.comfy.org/tutorials/image/chroma/chroma1/
title: Chroma1-HD and Chroma1 Radiance in ComfyUI: FLUX-based open text to image - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.448362+00:00
---

# Chroma1-HD and Chroma1 Radiance in ComfyUI: FLUX-based open text to image - ComfyUI

> Source: https://docs.comfy.org/tutorials/image/chroma/chroma1/

## On this page

Back to top

  * Chroma1-HD text to image
  * Chroma1 Radiance text to image
  * Model downloads



Chroma1

# Chroma1-HD and Chroma1 Radiance in ComfyUI: FLUX-based open text to image

Copy pageCopy page

Run the Chroma1-HD and Chroma1 Radiance text-to-image templates in ComfyUI: what each model is, the files it needs, and where to put them.

Copy pageCopy page

Chroma1 is an open-weight text-to-image family released under Apache 2.0. Both models are built on the FLUX.1 architecture and share one T5-XXL text encoder, so you download the encoder once and reuse it for both templates.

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

## Chroma1-HD text to image

Chroma1-HD is an 8.9B parameter model based on FLUX.1-schnell, published as a base checkpoint for finetuning rather than a finished style. ![Chroma1-HD text-to-image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma_text_to_image-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Chroma: Text to Image” in Template Library

Enter a prompt and run it. The template generates at 1024x1024 and takes a negative prompt, which you can edit without touching the rest of the graph.

## Chroma1 Radiance text to image

Chroma1 Radiance generates in pixel space instead of compressed latents, so it decodes without a VAE file. It is experimental: the published checkpoint is still being trained, so expect detail artifacts that later releases should remove. ![Chroma1 Radiance text-to-image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_chroma1_radiance_text_to_image-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Chroma1 Radiance Text to Image” in Template Library

The workflow is a single subgraph. Open it to reach the prompt, the output size, and the scheduler step count.

## Model downloads

**Chroma1-HD**

## Diffusion model: Chroma1-HD-fp8mixed

Place in `ComfyUI/models/diffusion_models/`

## VAE: ae.safetensors

Place in `ComfyUI/models/vae/`

**Chroma1 Radiance**

## Diffusion model: chroma-radiance-x0

Place in `ComfyUI/models/diffusion_models/`

**Text encoder for both templates**

## Text encoder: t5xxl_fp8_e4m3fn_scaled

Place in `ComfyUI/models/text_encoders/`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/image/chroma/chroma1.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/image/chroma/chroma1)

[Ming Image 0.2](https://docs.comfy.org/tutorials/image/ming-image/ming-image-0-1-design)[Cosmos-Predict2](https://docs.comfy.org/tutorials/image/cosmos/cosmos-predict2-t2i)
