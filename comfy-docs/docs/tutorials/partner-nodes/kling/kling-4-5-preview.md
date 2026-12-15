---
url: https://docs.comfy.org/tutorials/partner-nodes/kling/kling-4-5-preview/
title: Kling 4.5 Preview in ComfyUI: Text and Image to Video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:20:00.363610+00:00
---

# Kling 4.5 Preview in ComfyUI: Text and Image to Video - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/kling/kling-4-5-preview/

## On this page

Back to top

  * What Kling 4.5 Preview is good at
  * Use it
  * Kling 4.5 Preview: Text to Video
  * Kling 4.5 Preview: Image to Video
  * Draft and final
  * Prompt notes
  * Settings
  * Get started



Kling

# Kling 4.5 Preview in ComfyUI: Text and Image to Video

Copy pageCopy page

Generate multi-shot video with Kling 4.5 Preview in ComfyUI from text or frames, 3 to 45 seconds with native audio: draft at 480p, finish at 1080p.

Copy pageCopy page

**Kling 4.5 Preview** is Kling AI’s preview video model, available in ComfyUI as Partner Nodes. It generates up to 45 seconds of video in a single generation, follows complex prompts with greater precision, and renders dialogue, music and sound effects natively. Two templates ship with it, and a third node, **Kling 4.5 Draft to Final** , turns a 480p draft into the same video at 1080p.

## What Kling 4.5 Preview is good at

  * **Up to 45 seconds in one generation** : set `duration` from 3 to 45 in 1-second steps
  * **Stronger prompt understanding** : follows a prompt of up to 16,000 tokens that specifies shot order, visual details, character actions and narrative pacing, and fills in unspecified details while preserving the core intent
  * **Motion and camera work** : tracking shots, orbits and fly-throughs stay steady, and characters convey emotion through expressions, tone and gestures, reacting naturally in dialogue
  * **Dialogue, music and sound effects** : multilingual dialogue with precise lip sync and natural delivery, music across a wide range of styles, and layered ambient sound and action effects
  * **Draft mode** : test an idea with a lower-cost 480p draft, then render the final video at 1080p
  * **Frames or text** : Text to Video works from a prompt alone; Image to Video uses a first frame, or first and last frames
  * **Frame references** : name connected frames in the prompt as `@Image1` and `@Image2`



## Use it

These nodes run through the Kling API, so they need a Comfy account with credits and download no model files locally. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for per-second rates and [Concurrency limits](https://docs.comfy.org/tutorials/partner-nodes/concurrency-limits) for how many requests you can have in flight.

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

## Kling 4.5 Preview: Text to Video

Generates a multi-shot clip from a prompt alone. No input files are required.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Kling 4.5 Preview: Text to Video” in Template Library

  1. Write the prompt into **Kling 4.5 Text to Video**. A prompt of up to 16,000 tokens can specify shot order, visual details, character actions and narrative pacing
  2. Pick `aspect_ratio` and `duration`, and keep `resolution` at `480p` for a draft
  3. Click **Queue**



## Kling 4.5 Preview: Image to Video

Animates from still frames: an optional first frame, an optional last frame, or both. The clip takes the aspect ratio of the first frame, or of the last frame when it is the only one connected.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Kling 4.5 Preview: Image to Video” in Template Library

**Input material**

## samurai_standoff_battlefield.png

Load into `first_frame`

  1. Connect a `first_frame`, a `last_frame`, or both
  2. Describe the action, the camera, and the sound. Name connected frames in the prompt as `@Image1` and `@Image2`; a `last_frame` connected alone is `@Image1`. A prompt is required when only `last_frame` is connected
  3. Pick `duration`, and keep `resolution` at `480p` for a draft
  4. Click **Queue**



## Draft and final

A `480p` run is a draft. The **Kling 4.5 Text to Video** and **Kling 4.5 Image to Video** nodes return a `draft_id` output, and **Kling 4.5 Draft to Final** renders that draft as the same video at `1080p`, with the same shots, motion, and audio. Both templates already wire the draft path:

  1. Run the workflow at `480p`. The `Save Text` node shows the `draft_id`
  2. Copy the `draft_id`
  3. Select the **Kling 4.5 Draft to Final** node and press `Ctrl-B` to enable it
  4. Paste the `draft_id` into the node
  5. Run only that node with [Partial Execution](https://docs.comfy.org/interface/features/partial-execution)



  * Set the source node’s seed control to `fixed` before the next run, otherwise it generates a new draft instead of reusing the one you reviewed
  * A draft can be finalized for 14 days
  * Each **Kling 4.5 Draft to Final** run is billed again at the 1080p rate for the draft’s length
  * Only `480p` runs produce a `draft_id`. If you set `resolution` to `1080p`, disconnect the `draft_id` output



## Prompt notes

Kling’s official prompting guidance covers what to put in a prompt:

  * **Order the prompt by motion** : format and duration, opening frame and subject position, the start, development and end of the action, one primary camera move and its speed, environment and physical effects, lighting and lens, continuity anchors such as identity, wardrobe, product structure, logo and architecture, then necessary constraints such as no extra subjects, deformation, text or watermark
  * **Plan shots by length** : 5 seconds fits one action and one camera move; 10 seconds fits one action with setup and result, or two simple connected beats; use 15 seconds or more for a compact multi-beat sequence
  * **Write multi-shot prompts shot by shot** : give each shot a duration, framing, one narrative task, the subject action, the camera movement and a continuity anchor, and keep the shot durations summing to the total duration
  * **Prompt length** : up to 16,000 tokens



## Settings

Setting| What it does  
---|---  
`resolution`| `480p` (default) or `1080p`. A `480p` result is a draft for **Kling 4.5 Draft to Final**  
`duration`| Clip length in seconds, from 3 to 45. Default 5  
`aspect_ratio`| Text to Video only: `16:9`, `9:16`, `1:1`, `21:9`, `4:3`, or `3:4`. Image to Video follows the frame instead  
`prompt`| The prompt for the shot, up to 16,000 tokens. Required in Text to Video and when Image to Video has only `last_frame` connected  
`first_frame`| Image to Video: the opening frame  
`last_frame`| Image to Video: the closing frame. Refers to connected frames in order as `@Image1` and `@Image2`  
`seed`| Controls whether the node re-runs; results are non-deterministic regardless of the seed  
`draft_id`| Draft to Final: the `draft_id` output of a `480p` run, or a pasted draft ID  
  
Images can be up to 30 MB, must be at least 300 x 300 px, and must have an aspect ratio between 2:5 and 5:2.

## Get started

  1. Update ComfyUI to 0.49.0 or newer: these workflows use the Kling 4.5 nodes
  2. Open the Template Library and search for `Kling 4.5 Preview`
  3. Drag a template onto the canvas, replace the sample inputs if it has any, then click **Queue**



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/kling/kling-4-5-preview.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/kling/kling-4-5-preview)

[HitPaw Video Enhance](https://docs.comfy.org/tutorials/partner-nodes/hitpaw/hitpaw-video-enhance)[Kling Image 4.0](https://docs.comfy.org/tutorials/partner-nodes/kling/kling-image-4-0)
