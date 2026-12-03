---
url: https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-h3/
title: VEED Fabric H3 in ComfyUI: Talking Photo from a Still Image - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:47.129096+00:00
---

# VEED Fabric H3 in ComfyUI: Talking Photo from a Still Image - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/veed/veed-fabric-h3/

## On this page

Back to top

  * Fabric H3: Talking Photo
  * What to know
  * Node controls
  * Tips
  * Get started



VEED

# VEED Fabric H3 in ComfyUI: Talking Photo from a Still Image

Copy pageCopy page

Animate one portrait with the VEED Fabric H3 partner node: 1 to 14 seconds of lip-synced video from a photo and a speech track, rendered at 768p up to 2K.

Copy pageCopy page

VEED Fabric H3 turns a still image and a speech track into a talking, lip-synced video. It keeps the photo’s expression and framing and follows the audio with the mouth, so a portrait that was never filmed can deliver a line. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally.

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

## Fabric H3: Talking Photo

The template animates one front-facing portrait with a short narration and writes the result straight to a video file. ![VEED Fabric H3: Talking Photo workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_veed_fabric_h3-1.webp)

## Download Workflow

Download JSON or search “VEED Fabric H3: Talking Photo” in Template Library

**Input materials**

## woman_with_hawk_portrait.png

Load into the `LoadImage` node. One clearly visible face

## hawk_portrait_narration.mp3

Load into the `LoadAudio` node. Sets the lip movement and the clip length

## What to know

  * **Prompt the performance, not the words** : the optional `prompt` directs gestures, object handling, emotion and one camera move, for example `Lifts the mug, takes a sip, then keeps talking. Static camera.` The audio carries the dialogue, so do not write it into the prompt. Leave the prompt empty to let the audio alone drive the shot.
  * **Length follows the audio** : the speech runs 1 to 14 seconds and the video is exactly as long. Split longer narration into clips, or use [Fabric 1.0](https://docs.comfy.org/tutorials/partner-nodes/veed/veed-video) for a take up to 300 seconds.
  * **Resolution** : `resolution` sets the short side of the output: `768p`, `1080p` or `2k`. The model renders at 768p, and the two higher options are upscaled from it. The node bills per second, so the price rises with the resolution.
  * **One face per run** : use a front-facing portrait with an unobstructed mouth. The video keeps the image’s aspect ratio, at least 128 px on the shorter side and no wider than 4:1.
  * **Seed** : only decides whether the node re-runs. Results stay non-deterministic, so the same seed gives a new take, not a copy.



## Node controls

Control| Values| Effect  
---|---|---  
`image`| image| The face that speaks. At least 128 px on the shorter side, aspect ratio within 4:1  
`audio`| track| The speech to sync to, 1 to 14 seconds. Sets the clip length  
`prompt`| text, optional| Gestures, objects, emotion and one camera move. Not the spoken words  
`resolution`| `768p`, `1080p`, `2k`| Short side of the output. 1080p and 2k are upscaled from the 768p render  
`seed`| integer| Rerun control only  
  
## Tips

  * **Send a clean, front-facing portrait.** An unobstructed mouth and even light are where the lip sync holds; profiles and crowded frames lose detail.
  * **Keep the prompt to one or two actions.** The audio sets the timing, so a long description of movement drifts out of step with the speech.
  * **Cut the audio before the run.** The clip is exactly as long as the speech, and there is no trim afterwards inside the node.
  * **Feed generated speech straight in.** Connect a text-to-speech node to `audio` and the portrait follows it without an export step.



## Get started

  1. Update ComfyUI to the latest version
  2. Go to Template Library, search for `VEED Fabric H3`



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/veed/veed-fabric-h3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/veed/veed-fabric-h3)

[Astra 2](https://docs.comfy.org/tutorials/partner-nodes/topaz/astra-2)[Dubbing](https://docs.comfy.org/tutorials/partner-nodes/veed/veed-dubbing)
