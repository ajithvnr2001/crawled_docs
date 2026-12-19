---
url: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedance-2-6/
title: Seedance 2.6 - AI video generation with native 4K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:22.186960+00:00
---

# Seedance 2.6 - AI video generation with native 4K - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedance-2-6/

## On this page

Back to top

  * What Seedance 2.6 is good at
  * Available workflows
    * Text to video (T2V)
    * Image to video (I2V)
    * Reference to video (R2V)
    * Video editing and extension
  * Get started



ByteDance

# Seedance 2.6 - AI video generation with native 4K

Copy pageCopy page

Generate 30-second clips with synchronized audio, native 4K output, multimodal references, and video editing using Seedance 2.6 in ComfyUI

Copy pageCopy page

Seedance 2.6 is ByteDance’s video creation model, announced on December 16, 2026. Compared with Seedance 2.5, it renders fast-paced action more convincingly, produces more polished visuals, and follows prompts more precisely. It generates clips of up to 30 seconds in a single pass, with synchronized audio, at 720p, 1080p, or native 4K.

## What Seedance 2.6 is good at

  * **High-motion performance** : Renders fast-paced action more convincingly than Seedance 2.5
  * **Visual quality** : Produces more polished visuals
  * **Prompt adherence** : Follows prompts more precisely, including the order and timing of actions
  * **Native 4K** : Outputs 720p, 1080p, or native 4K video at 24 fps
  * **Audio-video sync** : Generates picture and sound together, with audio on by default
  * **Multimodal referencing** : Accepts up to 30 reference images, 10 video clips, and 10 audio clips in one request
  * **Editing and extension** : Edits an existing clip, or extends it forward or backward, from a prompt
  * **Duration** : 4 to 30 second clips in a single generation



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

## Available workflows

### Text to video (T2V)

Generate a clip from a prompt alone, at 720p, 1080p, or 4K, with synchronized sound and music.

## Run Text-to-Video on Cloud

Try the Text-to-Video workflow instantly on Comfy Cloud.

## Download Text-to-Video workflow

Download the JSON, or search “Seedance 2.6: Text to Video” in Template Library.

  1. Write the shot into **prompt**. Spoken lines go in double quotes to steer the generated dialogue
  2. Set `resolution` to `720p`, `1080p`, or `4k`, then pick `ratio` (`16:9` by default, `adaptive` available) and `duration` from 4 to 30 seconds
  3. Keep `generate_audio` enabled to render sound with the picture, then click **Queue**



### Image to video (I2V)

Animate one image into a moving shot. The workflow uses **ByteDance Seedance 2.6 First-Last-Frame to Video** with the image as the opening frame. The node also takes an optional last frame to lock both ends of the shot, and the output keeps the aspect ratio of the first frame.

## Run Image-to-Video on Cloud

Try the Image-to-Video workflow instantly on Comfy Cloud.

## Download Image-to-Video workflow

Download the JSON, or search “Seedance 2.6: Image to Video” in Template Library.

  1. Load the image into `first_frame`. Connect a second image to `last_frame` when the shot has to end on a specific frame
  2. Describe the motion, camera, and sound in **prompt**. The node has no `ratio` widget: it sends `adaptive`, so the output follows the first frame’s own aspect ratio
  3. Pick `resolution` and `duration`, then click **Queue**



### Reference to video (R2V)

Guide a new clip with reference media. Images carry subjects, props, and settings, a clip lends its motion or camera, and audio sets the voice or the score. The output includes synchronized sound and lip-synced dialogue.

## Run Reference-to-Video on Cloud

Try the Reference-to-Video workflow instantly on Comfy Cloud.

## Download Reference-to-Video workflow

Download the JSON, or search “Seedance 2.6: Reference to Video” in Template Library.

  1. Connect reference media to the **reference_images** , **reference_videos** , and **reference_audios** groups. A request takes up to 30 images, 10 videos, and 10 audio clips. Each reference video is 2 to 30 seconds long, and the reference videos total, like the reference audio total, stays within 30 seconds
  2. Address each reference in the prompt by name: `@image1` is the first image slot, `@image2` the second, `@video1` the first clip, and `@audio1` the first audio
  3. Keep `task_type` on `reference` to generate a new clip. Leave `auto_downscale` enabled so a reference clip that exceeds the pixel budget of the selected resolution is resized instead of rejected
  4. Pick `resolution`, `ratio`, and `duration`, then click **Queue**



### Video editing and extension

Edit an existing clip by describing the change in natural language. Replace a subject, add or remove objects, or change part of the frame. You can also extend a clip forward or backward. The workflow uses **ByteDance Seedance 2.6 Reference to Video** with `task_type` set to `edit`.

## Run Video Editing on Cloud

Try the Video Editing workflow instantly on Comfy Cloud.

## Download Video Editing workflow

Download the JSON, or search “Seedance 2.6: Video Editing” in Template Library.

  1. Connect the clip to edit into **reference_videos** , and any images, clips, or audio it should draw from into the reference groups. Name them in the prompt, for example `@video1` for the source clip and `@image1` for the replacement character
  2. Keep `task_type` on `edit`. The edited clip must be 4 to 30 seconds long, and the output keeps its length and aspect ratio, so `duration` and `ratio` are ignored
  3. To extend a clip instead, set `task_type` to `extend` and write “extend forward”, “extend backward”, or “continue” in the prompt. The output contains only the newly generated segment at the duration you set, and its aspect ratio follows the source clip
  4. Pick `resolution` (720p, 1080p, or 4k), then click **Queue**

Every `task_type` value except `auto` is validated when the task is submitted, so a mismatched setting fails before generation starts. With `auto`, the model reads the task from the prompt and inputs, and a setting that conflicts with that reading fails only after generation has started.

## Get started

  1. Update ComfyUI to the latest version (0.49.3 or later)
  2. Go to Template Library, search for `Seedance 2.6`



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bytedance/seedance-2-6.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bytedance/seedance-2-6)

[OmniHuman 2.0](https://docs.comfy.org/tutorials/partner-nodes/bytedance/omnihuman-2-0)[Seedance 2 5](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedance-2-5)
