---
url: https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-3-1-video/
title: FLUX 3.1 Video in ComfyUI: text, image, and reference to video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-10T23:50:06.150892+00:00
---

# FLUX 3.1 Video in ComfyUI: text, image, and reference to video - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-3-1-video/

## On this page

Back to top

  * What FLUX 3.1 Video is good at
  * Use it
  * Text to video
  * Image to video
  * Reference to video
  * Settings
  * Prompt and reference notes
  * Get started



Black Forest Labs

# FLUX 3.1 Video in ComfyUI: text, image, and reference to video

Copy pageCopy page

Run FLUX 3.1 Video in ComfyUI for text to video, image to video, and reference to video, with synchronized audio up to 20 seconds

Copy pageCopy page

FLUX 3.1 Video is Black Forest Labs’ video model, available in ComfyUI as Partner Nodes. It turns a prompt into one continuous shot with synchronized audio, and it can also start from a frame you supply or take direction from up to eight references. Three nodes cover the three tasks, and one template ships with each of them.

## What FLUX 3.1 Video is good at

  * **Synchronized audio** : every clip carries ambience, effects, speech, or music, directed from the same prompt
  * **Three ways in** : text only, a start frame, or up to eight references made of images, clips, and audio
  * **Quality or fast mode** : `quality` handles references and fine detail best, `fast` returns sooner and costs less per second
  * **Length and frame** : 5 to 20 seconds, aspect ratios from 9:21 to 21:9, and 720p to 2160p
  * **Reference addressing** : name each reference in the prompt as `@Image1`, `@Video1`, or `@Audio1`
  * **One continuous shot** : the node expands your prompt into a single shot with motion, physics, and sound rather than a sequence of clips



## Use it

## Call it from code

Call it over HTTP through Comfy Router, with copy-paste Python, TypeScript, Swift and cURL snippets

These nodes run through the Black Forest Labs API, so they need a Comfy account with credits and download no local model. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for per-second rates and [Concurrency limits](https://docs.comfy.org/tutorials/partner-nodes/concurrency-limits) for how many requests you can have in flight.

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

## Text to video

Generate a clip from a prompt alone. No input files are required.

## Download Workflow

Download JSON or search “FLUX 3.1 Video: Text to Video” in Template Library

  1. Write the shot into **FLUX 3.1 Text to Video** , including what the camera does and what the scene sounds like
  2. Set `mode` to `quality` or `fast`, then pick `aspect_ratio`, `duration`, and `resolution`
  3. Click **Queue**



## Image to video

The image you connect becomes the opening frame, and the prompt directs what moves from there.

## Download Workflow

Download JSON or search “FLUX 3.1 Image to Video” in Template Library

  1. Load the still into `start_frame`
  2. Describe how the scene moves and what it sounds like. Say what stays still, so the frame you supplied does not drift
  3. Set the frame to match the image (`1:1` for a square still, `3:4` or `9:16` for a portrait), then pick `duration` and `resolution`
  4. Click **Queue**



## Reference to video

Direct a clip from references. Images carry subjects and settings, a clip lends its motion or is edited in place, and audio becomes the score or the voice.

## Download Workflow

Download JSON or search “FLUX 3.1 Video: Reference to Video” in Template Library

  1. Connect references into the **images** , **videos** , or **audios** groups. The Autogrow slots add one input at a time, up to eight references in total
  2. Address them in the prompt by position: `@Image1` is the first image slot, `@Image2` the second, `@Video1` the first clip, `@Audio1` the first audio
  3. Give each reference a job in one sentence, for example “@Image1 is the pilot, @Image2 is the place, @Image3 is the opponent”
  4. Keep `mode` on `quality` when references matter. The reference pass holds their designs better than `fast`
  5. Click **Queue**

The template ships with three image references wired in this order, so the prompt can name a subject, a setting, and a second character. Swapping a reference means replacing the image in its slot; the numbering in the prompt stays the same.

## Settings

Setting| What it does  
---|---  
`mode`| `quality` for the best result, especially with references; `fast` returns sooner and costs less per second  
`aspect_ratio`| `auto` picks a frame from the prompt and inputs, or set one from `9:21` to `21:9`  
`duration`| Clip length in seconds, from `5` to `20`  
`resolution`| `720p`, `1080p`, `1440p`, or `2160p`. Sizes are multiples of 32, so `720p` at 16:9 renders 1280 by 704  
`safety_tolerance`| Moderation tolerance from 0 to 4, where 0 is the strictest  
`seed`| Rerun trigger only. FLUX picks its own seed, so the same value can return a different clip  
  
## Prompt and reference notes

  * **Plain language first, then expansion.** The node asks for “what you want, in plain language”, and the prompt is interpreted and expanded before generation
  * **Describe sound separately.** Ambient sound, music, and speech are described separately, so layered audio comes back cleanly
  * **Address references by number.** Name each one as `@Image1`, `@Video1`, or `@Audio1`. The reference node takes 1 to 8 references, uses only the first 20 seconds of a reference clip, and up to 60 seconds of reference audio
  * **`auto` is resolved from the prompt and any inputs.** Set `aspect_ratio` explicitly when the frame has to match a start image
  * **Sizes are multiples of 32.** At 16:9, `720p` renders 1280 by 704
  * **`seed` only decides whether the node re-runs.** FLUX picks its own seed, so the same value can return a different clip



## Get started

  1. Update ComfyUI to the latest version (0.48.2 or later)
  2. Open the Template Library and search for `FLUX 3.1 Video`
  3. Drag a template onto the canvas, replace the sample inputs if it has any, then click **Queue**



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/black-forest-labs/flux-3-1-video.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/black-forest-labs/flux-3-1-video)

[Flux 3 Max](https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-3-max)[Flux 3 Video](https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-3-video)
