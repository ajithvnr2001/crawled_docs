---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/
title: Topaz Starlight Fast 3: fast AI video upscaling to 4K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.821599+00:00
---

# Topaz Starlight Fast 3: fast AI video upscaling to 4K - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3/

## On this page

Back to top

  * What Topaz Starlight Fast 3 is good at
  * Topaz Starlight Fast 3
    * Controls
    * Steps to run
  * Get started



Topaz

# Topaz Starlight Fast 3: fast AI video upscaling to 4K

Copy pageCopy page

Upscale SDR video to 1080p or 4K with Topaz Starlight Fast 3 in ComfyUI, a quick upscaling pass with no detail sliders to re-tune per clip.

Copy pageCopy page

Topaz Starlight Fast 3 is a video upscaling model available in ComfyUI through the Topaz partner nodes. It is the quick pass in the Starlight line: pick a resolution and run, with no detail sliders to tune between clips. It runs on the **Topaz Video Enhance** node and takes SDR video.

## What Topaz Starlight Fast 3 is good at

  * **Quick upscaling** : Reaches FullHD (1080p) or 4K (2160p) without a per-clip tuning step
  * **Batch work** : The same setting works across a folder of SDR clips
  * **4K output** : Goes up to 2160p, the same ceiling as the slower Starlight models
  * **SDR footage** : Built for standard dynamic range video
  * **Optional frame interpolation** : Add `apo-8` to raise the frame rate and smooth motion
  * **Aspect ratio kept** : Output fits inside the 1080p or 4K frame instead of being stretched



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

## Topaz Starlight Fast 3

Upscale a clip with the Starlight Fast 3 preset. The workflow loads a video, upscales it at the selected resolution and saves the result at the source frame rate.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Upscale: Topaz Starlight Fast 3” in Template Library

### Controls

Control| What it does  
---|---  
`upscaler_model`| Set to `Starlight Fast 3` on the **Topaz Video Enhance** node. The same dropdown lists `Starlight 2.7`, `Astra 2` and `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` or `4K (2160p)`  
`interpolation_model`| `Disabled` by default, which keeps the source frame rate. `apo-8` turns on frame interpolation with `interpolation_frame_rate` from 15 to 240, default 60  
  
Resolution is the only setting this model adds: there is no sharpness slider. HDR input is rejected here, so send SDR clips to Starlight Fast 3 or switch `upscaler_model` to `Starlight 2.7` for HDR sources. The upscale fits the clip inside the target frame at its own aspect ratio, and the saved file is an MP4 encoded as H265 Main10 with the audio track carried over.

### Steps to run

  1. **Load a video** : upload or select your clip in **LoadVideo**
  2. **Select the upscaler** : keep `Starlight Fast 3` on the **Topaz Video Enhance** node
  3. **Set resolution** : `FullHD (1080p)` or `4K (2160p)`
  4. **Click Queue** : press `Ctrl+Enter` to run



## Get started

  1. Update ComfyUI to 0.50.0 or newer
  2. Go to Template Library, search for `Video Upscale: Topaz Starlight Fast 3`



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)

[Hyperion 3](https://docs.comfy.org/tutorials/partner-nodes/topaz/hyperion-3)[Starlight 2.7](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)
