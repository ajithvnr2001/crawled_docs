---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-astra/
title: Topaz Astra Video Creative Upscale - AI video upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:56.302818+00:00
---

# Topaz Astra Video Creative Upscale - AI video upscaling - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-astra/

## On this page

Back to top

  * What Topaz Astra Video Creative Upscale is good at
  * Topaz Astra: Video Creative Upscale
    * Workflow overview
    * Steps to run
  * Get started



Topaz

# Topaz Astra Video Creative Upscale - AI video upscaling

Copy pageCopy page

Upscale and enhance videos with Topaz Astra in ComfyUI: Starlight (Astra) Fast upscaling with optional apo-8 frame interpolation

Copy pageCopy page

Topaz Astra Video Creative Upscale is available in ComfyUI through the Topaz partner nodes. It upscales and enhances video with the Starlight (Astra) Fast model, optionally combined with apo-8 frame interpolation to raise the frame rate. The workflow accepts MP4 input and produces enhanced MP4 output.

## What Topaz Astra Video Creative Upscale is good at

  * **Creative video upscaling** : Upscales and enhances video with the Starlight (Astra) Fast model
  * **Optional frame interpolation** : Switch to the apo-8 interpolation model to raise the frame rate and smooth motion
  * **Resolution targets** : Output at FullHD (1080p) or 4K (2160p)
  * **Simple I/O** : Accepts MP4 input and produces enhanced MP4 output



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

## Topaz Astra: Video Creative Upscale

Upscale and enhance a video with the Starlight (Astra) Fast model, with optional apo-8 frame interpolation to smooth motion. ![Topaz Astra Video Creative Upscale workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_video_enhance-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Topaz Astra” in Template Library

### Workflow overview

This workflow uses three nodes:

  * **LoadVideo** : provides the source video
  * **TopazVideoEnhanceV2** : the core node, configured with the `Starlight (Astra) Fast` upscaler model
  * **SaveVideo** : saves the enhanced video



### Steps to run

  1. **Load a video** : connect your MP4 video to the **LoadVideo** node
  2. **Select the upscaler** : keep `Starlight (Astra) Fast` on the **TopazVideoEnhanceV2** node
  3. **Set resolution** : `FullHD (1080p)` or `4K (2160p)`
  4. **Optional frame interpolation** : switch the interpolation model to `apo-8` to raise the frame rate
  5. **Click Queue** : press `Ctrl+Enter` to generate



## Get started

  1. Update ComfyUI to the latest version
  2. Go to Template Library, search for `Topaz Astra`



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/video-enhance-astra.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/video-enhance-astra)

[Starlight Precise 2.5](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)[Astra 2](https://docs.comfy.org/tutorials/partner-nodes/topaz/astra-2)
