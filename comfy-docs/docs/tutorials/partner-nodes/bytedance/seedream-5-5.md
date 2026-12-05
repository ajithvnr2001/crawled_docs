---
url: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedream-5-5/
title: Seedream 5.5 in ComfyUI: Text to Image and Image Edit - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-05T16:11:19.058674+00:00
---

# Seedream 5.5 in ComfyUI: Text to Image and Image Edit - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedream-5-5/

## On this page

Back to top

  * What it does
  * Seedream 5.5 text to image
  * Seedream 5.5 image edit
  * Size and transparency
  * Get started



ByteDance

# Seedream 5.5 in ComfyUI: Text to Image and Image Edit

Copy pageCopy page

Run ByteDance Seedream 5.5 in ComfyUI through the partner API: text to image, multi-reference editing and native transparent output at 1K to 4K.

Copy pageCopy page

Seedream 5.5 is ByteDance Seed’s image model, released on November 9, 2026 as the successor to Seedream 5.0 Pro. It runs in ComfyUI through the partner API, so there is nothing to download: each run is billed to your Comfy API account. Three things changed from 5.0 Pro. Unedited areas stay at the pixel level through long edit chains, so a picture survives dozens of rounds without color drift or faces sagging. The model returns real transparency instead of a fake backdrop. And text inside the image renders more reliably, which matters for posters, packaging and stickers. ByteDance says a Pro version of the 5.5 series will follow.

## What it does

  * **Text to image** : one prompt in, one image out, at any preset from 1K to 4K
  * **Image edit** : up to 10 reference images, one output, source resolution kept when you feed the size back in
  * **Transparent output** : choose `transparent` on the node and the returned image carries an alpha channel
  * **Typography** : captions, labels and headline text render inside the picture, no separate overlay step
  * **One image per run** : batch and sequential generation are not exposed for this model



To use the Partner Nodes, you need to ensure that you are logged in properly and using a permitted network environment. Please refer to the [Partner Nodes Overview](https://docs.comfy.org/tutorials/partner-nodes/overview) section of the documentation to understand the specific requirements for using the Partner Nodes.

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

## Seedream 5.5 text to image

A prompt goes in and one image comes back. The template opens at `(1K) 1024x1024 (1:1)`. ![Seedream 5.5 text to image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_5_t2i-1.webp)

## Download Workflow

Download JSON or search “Seedream 5.5” in Template Library

## Seedream 5.5 image edit

Load a picture, describe the change, and repeat what must stay the same. The template reads the source size with `Get Image Size` and feeds it back, so the result comes out at the source resolution and aspect ratio. ![Seedream 5.5 image edit workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seedream_5_5_image_edit-1.webp)

## Download Workflow

Download JSON or search “Seedream 5.5” in Template Library

**Input materials** Download the sample picture to try the edit as shipped:

## api_bytedance_seedream_5_5_image_edit_input.png

Source portrait the template edits

## Size and transparency

The size preset covers 1K, 1.5K, 2K and 4K in eight aspect ratios each, plus `Custom`. Three `Auto` presets, `(1K) Auto`, `(1.5K) Auto` and `(2K) Auto`, let the model choose the aspect ratio: it usually keeps the shape of a single reference image and otherwise picks one that fits the prompt. Custom width and height accept 240 to 11520 px, but the model only renders between 0.92 MP and 8.29 MP, so a small canvas is rejected before the request goes out. Aspect ratio must stay between 1:16 and 16:1. At the 8.29 MP ceiling a square tops out at 2880 x 2880 px, which is the `(4K) 2880x2880 (1:1)` preset. The edit template inherits that floor: a source picture below 0.92 MP has to be scaled up before it can be edited. `background` has three values: `auto` decides from the prompt and returns transparency mainly for stickers and logos, `opaque` paints a backdrop, and `transparent` forces an alpha channel. Transparent works best when the prompt describes an isolated subject on a plain background. Save the result as PNG to keep the alpha channel; JPEG drops it.

## Get started

  1. Update ComfyUI to the latest version. The Auto presets are newer than 0.47.0.
  2. Open the Template Library, search `Seedream 5.5`, and open either workflow.
  3. On the node, pick the model `seedream 5.5` and a size preset, then run.

Switch the model dropdown on the node to another Seedream version to reuse the same workflow. Seedream 5.0 Pro offers `(1K) Auto` and `(2K) Auto`, and 5.0 Flash all three Auto tiers, while 5.0 Lite and 4.5 expose 3K and 4K rows instead.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bytedance/seedream-5-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bytedance/seedream-5-5)

[Seedream 5 Flash](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedream-5-flash)[Seedream 5 Pro](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedream-5-pro)
