---
url: https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-2/
title: VEED Fabric 2.0 in ComfyUI: Long-Take Talking Photo - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:56.013300+00:00
---

# VEED Fabric 2.0 in ComfyUI: Long-Take Talking Photo - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-2/

## On this page

Back to top

  * Fabric 2.0: Talking Photo
  * What to know
  * Node controls
  * Get started



VEED

# VEED Fabric 2.0 in ComfyUI: Long-Take Talking Photo

Copy pageCopy page

Animate one portrait with VEED Fabric 2.0 in ComfyUI: up to 5 minutes of lip-synced speech from one photo and an audio track, at 720p, 1080p or 2k.

Copy pageCopy page

VEED Fabric 2.0 turns one still photo and one speech track into a talking, lip-synced video. It is built for long takes: the clip runs as long as the audio, up to 5 minutes. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally. For Fabric 1.0, lip sync and background removal, see [VEED Video Nodes](https://docs.comfy.org/tutorials/partner-nodes/veed/veed-video).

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

## Fabric 2.0: Talking Photo

The template pairs one front-facing portrait with a narration track and writes the finished clip to a video file.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “VEED Fabric 2.0: Talking Photo” in Template Library

**Input materials**

## sea_captain_portrait.png

Load into the `LoadImage` node. One clearly visible, front-facing face

## sea_captain_narration.flac

Load into the `LoadAudio` node. The speech sets the lip movement and the clip length

## What to know

  * **Length follows the audio** : the speech runs 1 to 300 seconds and the video is exactly as long. Split longer narration into clips.
  * **One face per run** : use a front-facing portrait with an unobstructed mouth. The clip comes out 16:9, 9:16, 1:1 or close to 3:2 or 2:3, and any other shape is cropped to the nearest of these.
  * **No prompt** : the photo and the audio define the performance. For gesture direction, use [Fabric H3](https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-h3) with a take under 14 seconds.
  * **Resolution** : `720p`, `1080p` (default) or `2k`. The template opens at `720p`; switch it in the node when you want `1080p` or `2k`. The node bills per second, so the rate rises with the resolution.
  * **Seed** : change the value to run the node again. With unchanged inputs the same seed can reuse the cached video; when the node runs, the result is non-deterministic regardless of the seed.



## Node controls

Control| Values| Effect  
---|---|---  
`image`| image| The face that speaks, cropped to the nearest output shape  
`audio`| track| The speech to sync to, 1 to 300 seconds. Sets the clip length  
`resolution`| `720p`, `1080p`, `2k`| Output resolution. The node defaults to `1080p`; the template starts at `720p`  
`seed`| integer| Rerun control only  
  
## Get started

  1. Update ComfyUI to a nightly build after 0.49.1: the VEED Fabric 2.0 node is not in 0.49.1 or earlier builds. On Desktop, set the update channel to **Latest on GitHub**
  2. Go to Template Library and search for `VEED Fabric 2.0`
  3. Load a portrait and a speech track into the `LoadImage` and `LoadAudio` nodes, pick a `resolution`, then click **Queue**



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/veed/veed-fabric-2.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/veed/veed-fabric-2)

[Astra 2](https://docs.comfy.org/tutorials/partner-nodes/topaz/astra-2)[Fabric H3](https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-h3)
