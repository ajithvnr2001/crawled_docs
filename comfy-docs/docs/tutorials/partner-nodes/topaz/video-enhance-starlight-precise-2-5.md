---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/
title: Topaz Starlight Precise 2.5 - AI video upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:02.575795+00:00
---

# Topaz Starlight Precise 2.5 - AI video upscaling - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5/

## On this page

Back to top

  * What Topaz Starlight Precise 2.5 is good at
  * Example outputs
  * Running Starlight Precise 2.5
    * Steps to run
  * Get started



Topaz

# Topaz Starlight Precise 2.5 - AI video upscaling

Copy pageCopy page

Upscale videos with Topaz Starlight Precise 2.5 on the legacy Topaz Video Enhance node in ComfyUI, with sharper 4K output and reduced artifacts for live-action footage

Copy pageCopy page

Topaz Starlight Precise 2.5 is a video upscaling model available in ComfyUI through the Topaz partner nodes. It upscales videos up to 4K resolution with sharper output and fewer artifacts.

Starlight Precise 2.5 now runs only on the legacy **Topaz Video Enhance (Legacy)** node. The template that used to ship this model, `api_topaz_starlight_precise25`, was retargeted and now runs Starlight 2.7 in its action preset. For the current workflows, see [Topaz Starlight 2.7](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7) and [Topaz Starlight Fast 3](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3).

## What Topaz Starlight Precise 2.5 is good at

  * **4K upscaling** : Upscales videos up to 4K resolution
  * **Sharper results** : Sharper output with fewer artifacts
  * **Live-action footage** : Reduced artifacts make it a good fit for live-action video
  * **Resolution options** : Output at FullHD (1080p) or 4K (2160p)



## Example outputs

Video upscaling with the Starlight Precise 2.5 model, showing the sharper enhanced result:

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

## Running Starlight Precise 2.5

Add the **Topaz Video Enhance (Legacy)** node from the node library, load a clip in front of it, and pick `Starlight Precise 2.5` in the `upscaler_model` dropdown. The same dropdown also lists `Astra 2`, `Starlight (Astra) Fast`, `Starlight (Astra) Creative` and `Disabled`. The newer Starlight 2.7 and Starlight Fast 3 models belong to the current **Topaz Video Enhance** node.

### Steps to run

  1. **Load a video** : upload or select your clip in **LoadVideo**
  2. **Select the upscaler** : set `upscaler_model` to `Starlight Precise 2.5` on the **Topaz Video Enhance (Legacy)** node (`TopazVideoEnhanceV2`)
  3. **Set resolution** : `FullHD (1080p)` or `4K (2160p)`
  4. **Click Queue** : press `Ctrl+Enter` to run



## Get started

  1. Update ComfyUI to the latest version
  2. Add **Topaz Video Enhance (Legacy)** from the node library and set `upscaler_model` to `Starlight Precise 2.5`



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)

[Starlight 2.7](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)[Video Enhance Astra](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-astra)
