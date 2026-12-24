---
url: https://docs.comfy.org/tutorials/image/netayume/netayume-lumina/
title: NetaYume Lumina: Anime Text-to-Image in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.278876+00:00
---

# NetaYume Lumina: Anime Text-to-Image in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/image/netayume/netayume-lumina/

## On this page

Back to top

  * NetaYume Lumina text-to-image workflow
    * NetaYume Lumina Text to Image
  * Model downloads



NetaYume

# NetaYume Lumina: Anime Text-to-Image in ComfyUI

Copy pageCopy page

Run NetaYume Lumina in ComfyUI: an Apache 2.0 anime text-to-image model fine-tuned from Neta Lumina, driven by Danbooru tags from one checkpoint file.

Copy pageCopy page

**NetaYume Lumina** is an open text-to-image model for anime-style images. It is a community fine-tune of [Neta Lumina](https://huggingface.co/neta-art/Neta-Lumina), built on [Lumina-Image-2.0](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0) and tuned on Danbooru-tagged art, so prompts can name characters and artists directly. The model ships as one all-in-one checkpoint: the image backbone, the Gemma-2-2B text encoder and the FLUX VAE load from a single file. **Model highlights:**

  * Sharp outlines, vibrant colors, and smooth shading for anime characters and scenes
  * Danbooru tag prompts, with `@name` tags for artist styles such as `@comfyanonymous`
  * Clearer accessories, clothing textures, hairstyles, and backgrounds on detailed characters
  * One checkpoint file covers the whole pipeline, with no separate text encoder or VAE download
  * Best output at 1024x1024; larger sizes such as 1024x1536 also work

**License** : [Apache 2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0) **Where the weights come from** : the fine-tune is published on Hugging Face as [duongve/NetaYume-Lumina-Image-2.0](https://huggingface.co/duongve/NetaYume-Lumina-Image-2.0), and the template loads its `NetaYumev35_pretrained_all_in_one.safetensors` checkpoint. The template uses a subgraph, which requires ComfyUI frontend 1.24.3 or later. Use ComfyUI 0.3.51 or later, which bundles frontend 1.25.9.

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

## NetaYume Lumina text-to-image workflow

### NetaYume Lumina Text to Image

Generate an anime-style image from a Danbooru-tagged prompt. The workflow runs as a subgraph that exposes the prompt, canvas size, seed, and checkpoint. The template adds the `You are an assistant designed to generate high quality anime images based on textual prompts. <Prompt Start> ` prefix automatically through an internal System prompt node, so enter only your description and tags in the Prompt field. ![NetaYume Lumina text-to-image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_netayume_lumina_t2i-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “NetaYume Lumina Text to Image” in Template Library

**Example output** ![NetaYume Lumina example output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_netayume_lumina_t2i.png)

## Model downloads

## Checkpoint: NetaYumev35_pretrained_all_in_one.safetensors

Place in `ComfyUI/models/checkpoints/`

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/image/netayume/netayume-lumina.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/image/netayume/netayume-lumina)

[NewBie-image-Exp0.1](https://docs.comfy.org/tutorials/image/newbie-image/newbie-image-exp-0-1)[ERNIE-Image](https://docs.comfy.org/tutorials/image/ernie-image/ernie-image)
