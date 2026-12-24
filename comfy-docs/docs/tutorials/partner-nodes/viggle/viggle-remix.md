---
url: https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remix/
title: Viggle Video Remix in ComfyUI: swap the lead of a clip for a character, up to 90 seconds - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:52.043596+00:00
---

# Viggle Video Remix in ComfyUI: swap the lead of a clip for a character, up to 90 seconds - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remix/

## On this page

Back to top

  * Model highlights
  * Video Remix: Viggle
  * Video Remix: Viggle Transparent
  * What to know
  * Get started
  * Related pages



Viggle

# Viggle Video Remix in ComfyUI: swap the lead of a clip for a character, up to 90 seconds

Copy pageCopy page

Replace the main person in a video with a character from one image using Viggle Video Remix in ComfyUI: clips up to 90 seconds, V3 or V4, and a transparent variant that exports an alpha WebM.

Copy pageCopy page

**Viggle Video Remix** replaces the main person in a clip with a character from a single image. The clip keeps its motion and timing, so the performance stays and the character performing it changes. Only the person in front of the camera is swapped: other people in the shot remain. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally. Two templates ship, one that keeps the original scene and one that returns the character with a mask so you can export a transparent video.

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

## Model highlights

  * **One character image is enough** : no rig, no multi-view reference and no text prompt
  * **Motion comes from the clip** : what the performer does is kept, including gestures and timing
  * **Two model versions** : `V4` keeps the character’s own proportions and details, `V3` slims it toward human proportions
  * **Clips up to 90 seconds** : the standard node takes up to a minute and a half, and the transparent variant up to a minute
  * **Original or flat background** : keep the scene the clip was shot in, or paint one solid colour behind the character
  * **Transparent output** : the transparent variant adds a mask so the performance can be composited over anything



## Video Remix: Viggle

Transfer a contemporary dance to a performer in a silver jacket while keeping the midnight-blue stage. The template runs the `V4` model with the original background.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Remix: Viggle” in Template Library

**Input materials**

## viggle_midnight_stage.mp4

Load into `LoadVideo`. The clip that supplies the movement and timing

## viggle_silver_jacket.png

Load into `LoadImage`. The character that replaces the person

Opening the template from Template Library loads both files for you. If you import the downloaded JSON instead, download the two files and select them in `LoadVideo` and `LoadImage`. **Choosing a version and a background** Keep `model` on `V4` to preserve the character’s proportions. Try `V3` when a more human silhouette suits the motion better. Set `background` to `original` to keep the scene the clip was shot in, or to `solid` and pick a colour to drop the character onto a flat backdrop. The template saves an MP4. **For steadier motion** Use one clear, full-body character image and a clip with a single performer in it. Keep hands and feet visible, and pick opaque, fitted clothing: sheer fabric and overlapping limbs are what cause flicker and distorted edges.

## Video Remix: Viggle Transparent

Transfer a victory pose to a racing driver and export a WebM with a real alpha channel. The transparent variant returns the frames and a mask instead of a finished video. ![Viggle Video Remix transparent workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_viggle_video_remix_transparent-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Video Remix: Viggle Transparent” in Template Library

**Input materials**

## viggle_victory.mp4

Load into `LoadVideo`. The clip that supplies the movement and timing

## viggle_podium_driver.png

Load into `LoadImage`. The character that replaces the person

Opening the template from Template Library loads both files for you. If you import the downloaded JSON instead, download the two files and select them in `LoadVideo` and `LoadImage`. The node returns colour frames at 25 fps plus a mask in which white marks the background. Both outputs reach **Join Image with Alpha** , which turns the white areas transparent, and **Save WEBM** writes the file. Keep `vp9` and 25 fps in **Save WEBM** : the clip carries no audio, and a player may show black behind the character. Place the WebM over a coloured layer in an editor that supports alpha to check the edges.

## What to know

Limit| Video Remix| Video Remix Transparent  
---|---|---  
Clip length| 0.5 to 90 seconds| 0.5 to 60 seconds  
Clip size| up to 100 MB| up to 100 MB  
Character image| exactly one| exactly one  
Output| a video, original scene or solid colour| frames at 25 fps plus a mask  
Model versions| `V4` (default) or `V3`| `V4` (default) or `V3`  
  
  * **Who gets replaced** : the main person, near the front and centre of the frame. Other people stay in the scene
  * **Odd sizes** : a clip with an odd width or height is cropped by one pixel before upload
  * **One image per run** : a batch of images is rejected, so pick one
  * **Seed** : only decides whether the node re-runs. Results stay non-deterministic, so the same seed gives a new take
  * **Credits** : both nodes bill by output duration



## Get started

  1. Update ComfyUI to 0.48.0 or later: both Remix templates use these nodes
  2. Go to Template Library and search for `Viggle`
  3. Load a clip and one character image, choose the model version and background, then click **Queue**



## Related pages

  * [Viggle Remake](https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake): replaces people in a clip with up to ten characters, in three modes and with driving clips up to 60 seconds
  * [Partner node pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) and [concurrency limits](https://docs.comfy.org/tutorials/partner-nodes/concurrency-limits)



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/viggle/viggle-remix.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/viggle/viggle-remix)

[Vidu Q4 Preview](https://docs.comfy.org/tutorials/partner-nodes/vidu/vidu-q4-preview)[Viggle Remake](https://docs.comfy.org/tutorials/partner-nodes/viggle/viggle-remake)
