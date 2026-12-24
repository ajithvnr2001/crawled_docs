---
url: https://docs.comfy.org/tutorials/partner-nodes/creatify/boreal-h3/
title: Creatify Boreal-H3 in ComfyUI: 15-second video ads with sound, up to 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.551722+00:00
---

# Creatify Boreal-H3 in ComfyUI: 15-second video ads with sound, up to 2K - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/creatify/boreal-h3/

## On this page

Back to top

  * Model highlights
  * Generation settings shared by all three templates
  * Creatify Boreal-H3: Text to Video
  * Creatify Boreal-H3: Image to Video
  * Creatify Boreal-H3: Reference to Video
  * Other Creatify nodes



Creatify

# Creatify Boreal-H3 in ComfyUI: 15-second video ads with sound, up to 2K

Copy pageCopy page

Generate video ads with Creatify Boreal-H3 in ComfyUI: text to video, image to video with first and last frames, or reference to video from up to 12 images, videos and audio clips.

Copy pageCopy page

**Creatify Boreal-H3** is Creatify’s post-trained H3 model for video ads. It generates a clip with synchronized sound from a prompt, optionally starting from a first frame and optionally ending on a last frame, or builds the scene from reference images, videos and audio. The model runs on Creatify’s servers through the Comfy API. Nothing is downloaded and no local GPU is used; you need a Comfy account with credits, and every render is billed by resolution and length.

To use the Partner Nodes, you need to ensure that you are logged in properly and using a permitted network environment. Please refer to the [Partner Nodes Overview](https://docs.comfy.org/tutorials/partner-nodes/overview) section of the documentation to understand the specific requirements for using the Partner Nodes.

These nodes need a current ComfyUI build. If they are missing from the node menu, [update ComfyUI](https://docs.comfy.org/installation/update_comfyui).

## Model highlights

  * **Ads by default** : the model is post-trained on commercial footage, and the `ads` prompt rewrite can add spoken lines to a script
  * **Picture and sound together** : one render returns the video with its dialogue, ambience or music already on the track
  * **Three ways in** : from a prompt, from a first frame (with an optional last frame), or from reference media
  * **Up to 12 references** : nine images, three videos and three audio clips in one prompt, each addressed by name
  * **Clips from 1 to 15 seconds** : 1 to 14 seconds at 2k
  * **Three resolutions** : 768p, 1088p and 2k



## Generation settings shared by all three templates

  * **Resolution** : `768p` (default), `1088p` or `2k`
  * **Duration** : 1 to 15 seconds, or up to 14 seconds at 2k. The templates start between 5 and 8 seconds
  * **Aspect ratio** : `auto`, `16:9`, `9:16`, `1:1`, `4:3` or `3:4`. A connected first frame forces `auto`, because the video follows that image’s own ratio
  * **Prompt enhancement** : `auto` and `ads` rewrite the prompt as a video ad and can add spoken lines, `general` rewrites it for any other video, and `none` renders the prompt as written. All three templates ship `none`
  * **Seed** : the node only uses it to decide whether to re-run. Creatify picks its own randomness, so re-running with the same inputs can produce a different video



## Creatify Boreal-H3: Text to Video

Follow two performers from a quiet backstage glance through the red curtain to a packed opera house. The prompt carries the whole ad: subject, action, camera, and any spoken lines.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Creatify Boreal-H3: Text to Video” in Template Library

This template takes no input files. Give each shot a time range inside the duration you set, repeat the wardrobe and set details between shots, and say what fills the screen at each cut. Leave both frame inputs empty.

## Creatify Boreal-H3: Image to Video

Start with one photo of two friends in a convertible and cut to a sweeping view of the Riviera. The template animates the image and keeps `aspect_ratio` on `auto`.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Creatify Boreal-H3: Image to Video” in Template Library

**Input materials**

## boreal_riviera.png

Load into the opening image. The first frame of the video

Opening the template from Template Library loads the file for you. If you import the downloaded JSON instead, download `boreal_riviera.png` and select it in the opening image node. The same node takes a last frame: connect both and the motion runs between the two fixed images. A last frame needs a first frame, and a first frame needs `aspect_ratio` on `auto`. Describe what moves first, then how one shot hands over to the next.

## Creatify Boreal-H3: Reference to Video

Combine a felt lighthouse keeper and a lantern room from two images in a stop-motion scene. References guide the scene without fixing its first or last frame.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Creatify Boreal-H3: Reference to Video” in Template Library

**Input materials**

## boreal_keeper.png

The felt lighthouse keeper. Referred to in the prompt as `@Image1`

## boreal_lens.png

The lantern room. Referred to in the prompt as `@Image2`

Opening the template from Template Library loads both files for you. If you import the downloaded JSON instead, download the two files and select them in the two image nodes. **Naming references in the prompt** Address each reference by its kind and number, in connection order: `@Image1` to `@Image9`, `@Video1` to `@Video3`, and `@Audio1` to `@Audio3`. The node checks the prompt against what is connected and stops with an error when a tag names an input that is not there.

  * At least one image or video is required. Up to 12 references are accepted in total, and up to 9 of them can be images
  * Reference videos need at least 1 second each, and up to 15 seconds of reference video is billed in total. Their sound carries over when the prompt asks to continue it, and a new line in the prompt replaces it
  * Reference audio guides the voice instead of dictating the words, and instrumental music can become the soundtrack
  * `aspect_ratio` on `auto` follows the first reference image, or the first reference video when no image is connected



## Other Creatify nodes

**Creatify Aurora 2.0 Avatar** turns one photo plus a speech or song clip into a talking or singing video. Both it and the Boreal-H3 nodes are covered on the [Creatify overview page](https://docs.comfy.org/tutorials/partner-nodes/creatify/creatify-video). Boreal-H3 bills by resolution and duration, and connected references add to the cost. See [Partner node pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for the current credits.

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/creatify/boreal-h3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/creatify/boreal-h3)

[Crystal Video Upscale](https://docs.comfy.org/tutorials/partner-nodes/clarityai/crystal-video-upscale)[Creatify](https://docs.comfy.org/tutorials/partner-nodes/creatify/creatify-video)
