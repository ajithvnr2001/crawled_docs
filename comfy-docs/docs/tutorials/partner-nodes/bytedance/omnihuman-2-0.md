---
url: https://docs.comfy.org/tutorials/partner-nodes/bytedance/omnihuman-2-0/
title: ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.299398+00:00
---

# ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bytedance/omnihuman-2-0/

## On this page

Back to top

  * OmniHuman 2.0: Talking Avatar
  * What to know



ByteDance

# ByteDance OmniHuman 2.0: Talking Avatar in ComfyUI

Copy pageCopy page

Turn one portrait and one audio track into a lip-synced talking or singing video with the ByteDance OmniHuman 2.0 partner node in ComfyUI.

Copy pageCopy page

ByteDance OmniHuman 2.0 animates a still portrait from a speech or song track. The node returns a video as long as the audio, with lip sync, blinks and head motion generated from the image.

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

## OmniHuman 2.0: Talking Avatar

One portrait plus one audio track becomes a video of that person speaking or singing. The clip keeps the portrait’s framing, and a short prompt can direct gesture, emotion and camera. With several people in the frame, name who speaks, for example “Only the woman on the right is speaking.” A dialogue track with two voices is split between two on-screen people automatically. ![ByteDance OmniHuman 2.0: Talking Avatar workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_omnihuman_2_0-1.webp)

## Download Workflow

Download JSON or search “ByteDance OmniHuman 2.0: Talking Avatar” in Template Library

Example output from the template: a portrait narrating a short passage. **Input materials**

## curly_hair_portrait.png

Load into the `LoadImage` node. One front-facing portrait

## window_notes_narration.mp3

Load into the `LoadAudio` node. The speech or song that drives the mouth

## What to know

  * **Image limits** : at least 300 px on each side, aspect ratio between 1:2.5 and 2.5:1.
  * **Audio limits** : 4 to 300 seconds. The video is as long as the audio, rounded up to whole seconds.
  * **Seed** : only controls whether the node re-runs. Results stay non-deterministic, so the same seed does not give the same video.
  * **Prompt guidance** : keep the prompt short and do not write the spoken words, because the audio carries them. When several people are in frame, name who speaks.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bytedance/omnihuman-2-0.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bytedance/omnihuman-2-0)

[Flux Video Upscale](https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-video-upscale)[Seedance 2 5](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedance-2-5)
