---
url: https://docs.comfy.org/tutorials/partner-nodes/moss/moss-image/
title: MOSS Image API in ComfyUI: text to image and layout to image up to 2K - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.295061+00:00
---

# MOSS Image API in ComfyUI: text to image and layout to image up to 2K - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/moss/moss-image/

## On this page

Back to top

  * Model highlights
  * MOSS Image: Text to Image (API)
  * MOSS Image: Layout to Image (API)
  * Settings
  * Get started
  * Other MOSS Image pages



MOSS

# MOSS Image API in ComfyUI: text to image and layout to image up to 2K

Copy pageCopy page

Generate images through the MOSS Image partner node in ComfyUI: a prompt alone, or a prompt plus drawn layout boxes that place each object and each line of text, at 1K or 2K.

Copy pageCopy page

**MOSS Image** generates an image from a prompt, and optionally from layout boxes that say where each object and each line of text belongs. It runs as one partner node with two templates: one for a prompt alone, one that also takes boxes. The node calls MOSS Image on Comfy’s servers, so nothing is downloaded and no local GPU is used. Every render uses Comfy credits. This page covers the API node. For the open-weights model that runs locally with its own checkpoints, see [MOSS-Image](https://docs.comfy.org/tutorials/image/moss-image/moss-image).

To use the Partner Nodes, you need to ensure that you are logged in properly and using a permitted network environment. Please refer to the [Partner Nodes Overview](https://docs.comfy.org/tutorials/partner-nodes/overview) section of the documentation to understand the specific requirements for using the Partner Nodes.

## Model highlights

  * **Text that renders** : a box marked as text carries the characters to draw, and the SFT checkpoint renders lettering more reliably
  * **Layout boxes** : draw a box per element, caption each one, and the model builds the scene from the boxes plus one scene prompt
  * **Two checkpoints** : `MOSS-Image-SFT-1.0` (default) lays out scenes more cleanly, `MOSS-Image-Base-1.0` has its own look
  * **Eleven aspect ratios** : from `21:9` to `9:21`, including square, in 1K or 2K
  * **Optional prompt enhancement** : short prompts can be expanded before generation, and the option is skipped and not charged when boxes are connected
  * **Adjustable guidance and steps** : guidance scale runs from 1 to 10 and steps from 1 to 100, both under advanced settings



## MOSS Image: Text to Image (API)

Create a fashion portrait with directional light and a bold color contrast. The template sends a long prompt at 1:1 and 2K with the SFT checkpoint. ![MOSS Image text to image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_t2i-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “MOSS Image: Text to Image (API)” in Template Library

This template takes no input files. Write the finished picture rather than a request: the model was trained on captions, so lighting, lens, material and composition belong in the prompt. Put what you do not want in the negative prompt, which has no effect at a guidance scale of 1.

## MOSS Image: Layout to Image (API)

Design a perfume poster with separate boxes for the brand name, the glass bottle and a floral collage. The template ships a square canvas with three boxes already drawn. ![MOSS Image layout to image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_moss_image_layout-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “MOSS Image: Layout to Image (API)” in Template Library

**Drawing the boxes** Open **Create Bounding Boxes** with Nodes 2.0 to edit the boxes. Each box carries a type, `text` or `object`, a caption describing what sits inside it, and for a text box the characters to render. Positions are relative to the canvas, so give the canvas the aspect ratio of the image you want and keep the aspect ratio on the node in step with it. Prompt and boxes together work best below 10,000 characters. The prompt describes the whole scene and its style, while the boxes place the individual pieces; MOSS builds the layout from both. With boxes connected the node ignores `prompt_enhance`, so the layout reaches the model unchanged. Connect nothing to the boxes input and the same node behaves as the text to image template.

## Settings

Setting| Values| Notes  
---|---|---  
`model`| `MOSS-Image-SFT-1.0` (default), `MOSS-Image-Base-1.0`| SFT renders lettering more reliably and lays out scenes more cleanly  
`resolution`| `1K` (default), `2K`| 1K square is 1024x1024, 2K square is 1440x1440. Both templates ship 2K  
`aspect_ratio`| `21:9`, `2:1`, `16:9`, `3:2`, `4:3`, `1:1`, `3:4`, `2:3`, `9:16`, `1:2`, `9:21`| Both templates ship `1:1`  
`guidance_scale`| 1.0 to 10.0, default 3.0| Recommended range is 3 to 6, higher for short prompts  
`steps`| 1 to 100, default 50| At least 50 is recommended  
`prompt_enhance`| off by default| Rewrites short prompts with more detail. Not used and not charged while boxes are connected  
`watermark`| off by default| Adds an AI generated watermark to the image  
  
`seed` pins a render while the prompt stays as written and `prompt_enhance` stays off. With enhancement on, the rewrite can change the result even at a fixed seed.

## Get started

  1. Update ComfyUI to 0.49.4 or later: this node ships the MOSS Image partner node
  2. Go to Template Library and search for `MOSS Image`
  3. Write the prompt, or draw the boxes, then click **Queue**



## Other MOSS Image pages

  * [MOSS-Image](https://docs.comfy.org/tutorials/image/moss-image/moss-image): the open-weights model, with text to image, image edit, layout boxes and depth control running on local checkpoints
  * [Partner node pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for the current credits



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/moss/moss-image.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/moss/moss-image)

[MiniMax H3 Image](https://docs.comfy.org/tutorials/partner-nodes/minimax/minimax-h3-image)[GPT Image 2.6](https://docs.comfy.org/tutorials/partner-nodes/openai/gpt-image-2-6)
