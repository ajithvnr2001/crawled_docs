---
url: https://docs.comfy.org/tutorials/partner-nodes/fal/recast-pro/
title: Recast Pro in ComfyUI: Replace People in a Video with Photos - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:38.883361+00:00
---

# Recast Pro in ComfyUI: Replace People in a Video with Photos - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/fal/recast-pro/

## On this page

Back to top

  * Recast Pro: Character Replacement
  * What to know
  * Node controls
  * Get started



fal

# Recast Pro in ComfyUI: Replace People in a Video with Photos

Copy pageCopy page

Swap one or two people or animals in a 5 to 45 second clip for characters from your photos with Recast Pro in ComfyUI, keeping motion and audio.

Copy pageCopy page

**Recast Pro** replaces one or two people or animals in a video with the ones in your photos. The clip keeps its motion, camera, cuts and original audio. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally.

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

## Recast Pro: Character Replacement

Load a clip and one or more photos, describe the swap, and the node writes a new video with the original sound.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Recast Pro: Character Replacement” in Template Library

**Input materials**

## singer_on_stage.mp4

Load into the `LoadVideo` node. 5 to 45 seconds, at least 256 x 256

## singer_recast_reference.png

Load into the `LoadImage` node. `@Image1` in the prompt

## What to know

  * **Name the photos in the prompt** : refer to each photo as `@Image1`, `@Image2`, and so on in connection order. Name every connected photo or none; naming only some raises an error.
  * **One or two subjects** : the node replaces at most two people or animals per run. Without a prompt every photo must show the same person or animal, and the first photo replaces the main subject.
  * **Outfits** : `keep_original_outfit` on keeps the source wardrobe. With it off, the new person may still keep the source clothes unless the prompt asks for the outfit of the photos, for example `including outfits from @Image1`.
  * **Limits** : the video runs 5 to 45 seconds at 256 x 256 or larger. Reference photos need at least 256 x 256 and an aspect ratio from 0.4 to 2.5. The prompt accepts up to 20,000 characters.



## Node controls

Control| Values| Effect  
---|---|---  
`video`| clip| Source footage, 5 to 45 seconds, at least 256 x 256  
`reference_images`| 1 to 10 photos| The new person or animal, or the two new ones  
`prompt`| text, optional| Who becomes whom. Name photos as `@Image1` to `@Image10`  
`keep_original_outfit`| on or off, default off| On keeps the replaced people’s wardrobe  
`resolution`| `480p`, `720p`, `1080p`| Output resolution, `720p` by default. Match the source clip  
`seed`| integer| Rerun control only. Results stay non-deterministic  
  
## Get started

  1. Update ComfyUI to a nightly build after 0.49.1: the Recast Pro node is not in 0.49.1 or earlier builds. On Desktop, set the update channel to **Latest on GitHub**
  2. Go to Template Library and search for `Recast Pro`
  3. Load a clip and your photos, write the swap in the prompt, pick a `resolution`, then click **Queue**



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/fal/recast-pro.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/fal/recast-pro)

[Creatify](https://docs.comfy.org/tutorials/partner-nodes/creatify/creatify-video)[Gemini Omni Flash 1.2](https://docs.comfy.org/tutorials/partner-nodes/google/gemini-omni-flash-1-2)
