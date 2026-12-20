---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/image-enhance-bloom-2/
title: Topaz Image Enhance Bloom 2 - AI creative image upscaling - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:56.650469+00:00
---

# Topaz Image Enhance Bloom 2 - AI creative image upscaling - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/image-enhance-bloom-2/

## On this page

Back to top

  * What Topaz Image Enhance Bloom 2 is good at
  * Example outputs
  * Topaz Image Enhance Bloom 2
    * Workflow overview
    * Steps to run
  * Get started



Topaz

# Topaz Image Enhance Bloom 2 - AI creative image upscaling

Copy pageCopy page

Upscale and enhance images with Topaz Image Enhance Bloom 2 in ComfyUI: creative upscaling that adds new detail, texture, and visual elements

Copy pageCopy page

Topaz Image Enhance Bloom 2 is a creative upscaling model available in ComfyUI through the Topaz partner nodes. It adds new detail, texture, and visual elements to your images, with a creativity control from 1 to 9 for subtle refinement or bold reinterpretation. It preserves the input aspect ratio and supports upscale factors from 1x to 6x.

## What Topaz Image Enhance Bloom 2 is good at

  * **Creative upscaling** : Adds new detail, texture, and visual elements to your images
  * **Adjustable creativity** : A control from 1 for restrained enhancement to 9 for pronounced reinterpretation
  * **Automatic prompting** : If the prompt is empty, the model creates one automatically
  * **Flexible output** : Preserves the input aspect ratio and supports upscale factors from 1x to 6x



## Example outputs

Creative upscaling of an AI-generated image, with new detail and texture added: ![Topaz Image Enhance Bloom 2 output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/Upscaled_topaz_bloom2.png)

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

## Topaz Image Enhance Bloom 2

Enhance AI-generated images with Bloom 2’s creative upscaling model, which adds new detail, texture, and visual elements. The Creativity control ranges from 1 for restrained enhancement to 9 for pronounced reinterpretation. If the prompt is empty, the model creates one automatically. ![Topaz Image Enhance Bloom 2 workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_topaz_image_enhance_bloom2-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Topaz Image Enhance Bloom 2” in Template Library

![Topaz Image Enhance Bloom 2 output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/Upscaled_topaz_bloom2.png)

### Workflow overview

This workflow uses four nodes:

  * **LoadImage** : provides the source image
  * **TopazImageEnhanceV2** : the core node, configured with the `Bloom 2` enhancement model
  * **SaveImageAdvanced** : saves the enhanced output as PNG
  * **ImageCompare** : shows the enhanced result next to the original for comparison



### Steps to run

  1. **Load an image** : upload or select your input image in the **LoadImage** node
  2. **Select the model** : keep `Bloom 2` on the **TopazImageEnhanceV2** node
  3. **Set creativity** : from 1 for restrained enhancement to 9 for pronounced reinterpretation
  4. **Optional prompt** : leave empty to let the model create one automatically
  5. **Click Queue** : press `Ctrl+Enter` to generate



## Get started

  1. Update ComfyUI to the latest version
  2. Go to Template Library, search for `Topaz Image Enhance Bloom 2`



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/image-enhance-bloom-2.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/image-enhance-bloom-2)

[Image Enhance Wonder 4](https://docs.comfy.org/tutorials/partner-nodes/topaz/image-enhance-wonder-4)[Overview](https://docs.comfy.org/tutorials/partner-nodes/video/overview)
