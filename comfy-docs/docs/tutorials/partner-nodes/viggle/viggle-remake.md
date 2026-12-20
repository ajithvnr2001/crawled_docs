---
url: https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake/
title: Viggle Remake in ComfyUI: Replace People with Characters - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:54.923635+00:00
---

# Viggle Remake in ComfyUI: Replace People with Characters - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake/

## On this page

Back to top

  * Video Remake: Viggle
  * Modes
  * What to know
  * Other Viggle nodes
  * Get started



Viggle

# Viggle Remake in ComfyUI: Replace People with Characters

Copy pageCopy page

Replace people in a clip with characters from images in ComfyUI with Viggle Remake: 5 to 60 second driving clips, three modes and 24 fps output.

Copy pageCopy page

**Viggle Remake** replaces people in a video with characters from images. The clip keeps its motion, camera, timing and audio, so the performance stays and the cast changes. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally.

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

## Video Remake: Viggle

The template replaces one dancer in a short clip with a character image in `planner` mode.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Remake: Viggle” in Template Library

**Input materials**

## viggle_remake_ballet_driving.mp4

Load into the `LoadVideo` node. The driving clip, 5 to 16 seconds

## viggle_remake_goose_character.png

Load into the `LoadImage` node. The character that replaces the person

## Modes

Mode| Clip length| Output| How you direct the edit  
---|---|---|---  
`planner` (default)| 5 to 16 seconds| About 736p, up to 10 characters| `targets` has one line per character in connection order, naming the person it replaces  
`normal`| 5 to 16 seconds| 480p, the cheapest, one character| The character image alone. No text prompt  
`agent`| 5 to 60 seconds| About 736p, up to 10 characters| `instruction` describes the edit in plain words  
  
  * **Planner** : write one line per character, for example `the dancer in the white dress`. Leave `targets` empty to replace the main person with character 1; the other characters are then unused.
  * **Normal** : the fastest and cheapest mode. It may restyle the scene, so use it for drafts rather than for a clean swap.
  * **Agent** : an instruction such as `replace the dancer in white with the first character` runs the whole edit. It accepts driving clips up to 60 seconds.



## What to know

  * **Limits** : the driving clip can be up to 100 MB. `normal` and `planner` take 5 to 16 seconds; `agent` takes 5 to 60 seconds. The output is 24 fps and as long as the driving clip.
  * **Odd sizes** : a source with an odd width or height is cropped by one pixel before upload.
  * **Seed** : only decides whether the node re-runs. Results stay non-deterministic, so the same seed gives a new take, not a copy.



## Other Viggle nodes

**Viggle Video Remix** and **Viggle Video Remix (Transparent)** replace the main person in a clip with a character from one image, without a template. Add them from the node library. `model` picks `V4` (default, keeps the character’s proportions and details) or `V3` (slims the character toward human proportions). **Viggle Video Remix** takes clips up to 90 seconds and returns a video with the original scene or a solid background color. The transparent variant takes clips up to 60 seconds and returns frames at 25 fps plus a mask for **Join Image with Alpha** and **Save WEBM**.

## Get started

  1. Update ComfyUI to 0.47.4 or newer: this workflow uses the Viggle Remake node
  2. Go to Template Library and search for `Viggle`
  3. Load a clip and one character image, set the mode and its fields, then click **Queue**



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/viggle/viggle-remake.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/viggle/viggle-remake)

[Vidu Q4 Preview](https://docs.comfy.org/tutorials/partner-nodes/vidu/vidu-q4-preview)[HappyWan](https://docs.comfy.org/tutorials/partner-nodes/wan/happywan)
