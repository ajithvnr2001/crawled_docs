---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/
title: Topaz Starlight 2.7: AI video upscaling to 4K with adjustable sharpness - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.597467+00:00
---

# Topaz Starlight 2.7: AI video upscaling to 4K with adjustable sharpness - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7/

## On this page

Back to top

  * What Topaz Starlight 2.7 is good at
  * Topaz Starlight 2.7
    * Controls
    * Steps to run
  * Topaz Starlight 2.7 (Action)
  * Get started



Topaz

# Topaz Starlight 2.7: AI video upscaling to 4K with adjustable sharpness

Copy pageCopy page

Upscale video to 1080p or 4K with Topaz Starlight 2.7 in ComfyUI, with a sharpness control, HDR input support and optional apo-8 frame interpolation.

Copy pageCopy page

Topaz Starlight 2.7 is a video upscaling model available in ComfyUI through the Topaz partner nodes. It enlarges a clip to FullHD or 4K with a sharpness control, so fine detail in the source comes back defined instead of soft. It runs on the **Topaz Video Enhance** node and accepts HDR sources.

## What Topaz Starlight 2.7 is good at

  * **4K upscaling** : Enlarges SD and HD footage to FullHD (1080p) or 4K (2160p)
  * **Sharpness you control** : A slider from 1 to 5, to soften edges or push the new detail further
  * **HDR sources** : Accepts HDR input, which the other two upscalers in the dropdown reject
  * **Restoring fine detail** : Made for archival film, fabric, foliage and grain the source can no longer resolve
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

## Topaz Starlight 2.7

Upscale a clip with the Starlight 2.7 preset. The workflow loads a video, upscales it at the selected resolution and saves the result.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Upscale: Topaz Starlight 2.7” in Template Library

### Controls

Control| What it does  
---|---  
`upscaler_model`| Set to `Starlight 2.7` on the **Topaz Video Enhance** node. The same dropdown lists `Starlight Fast 3`, `Astra 2` and `Disabled`  
`upscaler_resolution`| `FullHD (1080p)` or `4K (2160p)`. 4K is limited to 2000 input frames, about 66 seconds at 30 fps  
`sharpness`| Starlight 2.7 only. 1 to 5, default 5. Lower it if edges develop bright outlines  
`interpolation_model`| `Disabled` by default, which keeps the source frame rate. `apo-8` turns on frame interpolation with `interpolation_frame_rate` from 15 to 240, default 60  
  
The upscale fits the clip inside the target frame at its own aspect ratio, so a 4:3 source lands inside the 1080p or 4K box rather than being stretched to fill it. The saved file is an MP4 encoded as H265 Main10 with the audio track carried over.

### Steps to run

  1. **Load a video** : upload or select your clip in **LoadVideo**
  2. **Select the upscaler** : keep `Starlight 2.7` on the **Topaz Video Enhance** node
  3. **Set resolution** : `FullHD (1080p)` or `4K (2160p)`
  4. **Adjust sharpness** : lower `sharpness` if the upscaled edges look over-sharp
  5. **Click Queue** : press `Ctrl+Enter` to run



## Topaz Starlight 2.7 (Action)

The same model ships a second clip preset for action footage, where sharpness has to hold on fast detail rather than on grain.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Upscale: Topaz Starlight 2.7 (Action)” in Template Library

The template file is still named `api_topaz_starlight_precise25.json` from the Starlight Precise 2.5 release it shipped with. The workflow itself runs `Starlight 2.7` on the **Topaz Video Enhance** node with the same 1080p preset the controls above describe.

## Get started

  1. Update ComfyUI to 0.50.0 or newer
  2. Go to Template Library, search for `Video Upscale: Topaz Starlight 2.7`, or `Video Upscale: Topaz Starlight 2.7 (Action)` for the action preset



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/video-enhance-starlight-2-7)

[Starlight Fast 3](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)[Starlight Precise 2.5](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-precise-2-5)
