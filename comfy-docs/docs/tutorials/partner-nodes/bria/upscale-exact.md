---
url: https://docs.comfy.org/tutorials/partner-nodes/bria/upscale-exact/
title: Bria Upscale Exact in ComfyUI: 4x Image Upscale - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:45.931207+00:00
---

# Bria Upscale Exact in ComfyUI: 4x Image Upscale - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bria/upscale-exact/

## On this page

Back to top

  * Bria Upscale Exact
  * What to know



Bria

# Bria Upscale Exact in ComfyUI: 4x Image Upscale

Copy pageCopy page

Upscale an image up to 4x with the Bria Upscale Exact partner node in ComfyUI, keeping the original detail with a 70-megapixel output cap.

Copy pageCopy page

Bria Upscale Exact enlarges an image by a factor you choose, from 1x to 4x, and rebuilds fine texture and hard edges along the way. It does not regenerate the picture, so the enlarged frame stays faithful to the source. There is no text prompt: the node reconstructs detail, it does not draw new content.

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

## Bria Upscale Exact

The template upscales a 512x512 product photo 4x to 2048x2048 and puts the input and the result side by side in an **Image Compare** node. ![Bria Upscale Exact workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_bria_upscale_exact-1.webp)

## Download Workflow

Download JSON or search “Image Upscale: Bria Upscale Exact” in Template Library

**Input material**

## pocket_watch_on_linen.png

Load into the `LoadImage` node. A 512x512 source, upscaled 4x in the template

![Input image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/pocket_watch_on_linen.png)![Bria Upscale Exact output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_bria_upscale_exact.png)

## What to know

  * **Factor** : `upscale_factor` takes any value from 1.0 to 4.0 in steps of 0.1 and multiplies both sides. The output is capped at 70 megapixels.
  * **Over the cap** : with `auto_downscale` off, an image that would exceed the cap stops with an error naming the largest supported factor. Turn it on to let the node pick that factor, or to shrink an input over 16,777,216 pixels (4096x4096) first.
  * **Input limits** : at least 256x256, at most 16,777,216 pixels (4096x4096), and an aspect ratio of at most 15.9:1.
  * **Seed** : only changes the fine detail the model adds. The same seed and the same image give the same result.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bria/upscale-exact.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bria/upscale-exact)

[Beeble Switchx](https://docs.comfy.org/tutorials/partner-nodes/beeble/beeble-switchx)[Product Try-On](https://docs.comfy.org/tutorials/partner-nodes/bria/product-compositing)
