---
url: https://docs.comfy.org/tutorials/image/ming-image/ming-image-0-1-design/
title: Ming Image 0.2 Design: Text to Image and Image Editing in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:23.724164+00:00
---

# Ming Image 0.2 Design: Text to Image and Image Editing in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/image/ming-image/ming-image-0-1-design/

## On this page

Back to top

  * What Ming Image 0.2 Design is good at
  * Example outputs
  * Ming Image 0.2 Design text-to-image workflow
    * Steps to run the workflow
    * Model downloads
    * Compare settings
  * Ming Image 0.2 Design image edit workflow
  * Prompt guide
  * Get started



Ming Image

# Ming Image 0.2 Design: Text to Image and Image Editing in ComfyUI

Copy pageCopy page

Generate design layouts with legible text and transparent backgrounds, or edit a photo into a designed layout, with Ming Image 0.2 Design in ComfyUI.

Copy pageCopy page

**Ming Image 0.2 Design** is a 6B open-weights text-to-image and image editing model from inclusionAI (Ant Group), released under the MIT license. It targets design work rather than photographic realism: UI screens, infographics, posters, and other layouts that carry a lot of text. Outputs are RGBA with a real alpha channel, so a transparent result can be dropped straight into a design file. The workflow puts a prompt-rewriting stage in front of the sampler. Qwen3.8-27B expands a short idea into a structured layout caption before sampling, and the enhancer can be switched off when you want your text sent exactly as typed. **Related links**

  * [inclusionAI/Ming-Image (GitHub)](https://github.com/inclusionAI/Ming-Image)
  * [Comfy-Org/Ming-Image (Hugging Face)](https://huggingface.co/Comfy-Org/Ming-Image)
  * [inclusionAI/Ming-Image-0.2-Design (Hugging Face)](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)



## What Ming Image 0.2 Design is good at

  * **Long, structured layouts** : pages, posters, and infographics with many sections, composed section by section
  * **Text rendering** : strings quoted in the prompt are followed closely, so labels, prices, and headings stay legible
  * **Transparent output** : RGBA images with a real alpha channel for compositing isolated elements
  * **Image editing** : restage a photo or rebuild it as a designed composition from reference images and bounding boxes
  * **Prompt rewriting** : an instruction-following vision language model expands a short brief into a detailed layout caption
  * **Open weights** : MIT licensed, so the checkpoints can be used and fine-tuned freely



## Example outputs

Text-to-image generation of a text-heavy layout, saved as a single PNG: ![Ming Image 0.2 Design text to image example](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/image_ming_image_01_design_t2i.png)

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

## Ming Image 0.2 Design text-to-image workflow

Generate a design composition from a text prompt, with the model handling layout, typography, and background transparency. ![Ming Image 0.2 Design text-to-image workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_t2i-1.webp)

## Download Workflow

Download JSON or search “Ming Image 0.2 Design” in Template Library

### Steps to run the workflow

  1. Enter the **Text to Image (Ming Image 0.2 Design)** subgraph with the **Enter subgraph** button at the bottom of that node
  2. Write your prompt in the `prompt` field, describing the layout section by section and putting any copy you want rendered inside quotes
  3. Choose the canvas with the `ResolutionSelector` node: 2048 x 2048 gives the best quality, 1024 x 1024 is faster
  4. Leave the prompt enhancer on to let Qwen3.8-27B expand your prompt, or switch `enable_PE` off to send your text exactly as typed
  5. Queue the prompt. The decoded image appears in the `PreviewImage` node
  6. For a transparent background, prepend one RGBA phrase to your prompt, for example `RGBA, 4-channel, transparent background`



### Model downloads

## ming_image_0.2_design_int8_convrot.safetensors

Diffusion model for Ming Image 0.2 Design (loaded by the template).

## ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors

Text encoder for Ming Image 0.2 Design (loaded by the template).

## qwen3.8_27b_w4a8.safetensors

Prompt-rewriting text encoder used by the prompt enhancer.

## ming_image_vae_bf16.safetensors

VAE for Ming Image 0.2 Design.

**Model Storage Location**
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── ming_image_0.2_design_int8_convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── ming_image_0.2_ling_mini_2.0_int8_convrot.safetensors
    │   │   └── qwen3.8_27b_w4a8.safetensors
    │   └── 📂 vae/
    │       └── ming_image_vae_bf16.safetensors
    

The same repository also publishes a bf16 build of the diffusion model, [ming_image_0.2_design_bf16.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/diffusion_models/ming_image_0.2_design_bf16.safetensors), and a w4a8 text encoder, [ming_image_0.2_ling_mini_2.0_w4a8.safetensors](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/text_encoders/ming_image_0.2_ling_mini_2.0_w4a8.safetensors).

### Compare settings

The grid below shows the same prompt and seed at different CFG values and step counts, with the sampler and scheduler fixed at euler and simple. The outlined image uses the template’s default settings. The template has no CFG setting, which matches CFG 1 here. Read across a row to see what CFG changes, and down a column to see what more steps change. ![Ming Image at CFG 1 to 10 and four step counts, with euler and simple. The template default is outlined.](https://mintcdn.com/dripart/tStRIs6oUaNlTo1a/images/tutorial/settings-grids/ming-image.webp?fit=max&auto=format&n=tStRIs6oUaNlTo1a&q=85&s=34e8aee810056c23bff4fa678765fcd5) The full grid on the Comfy Hub has every combination of CFG, steps, sampler and scheduler. Choose which two settings to lay out as rows and columns, set the other two, then click an image to see it larger or compare two side by side. Drag any image into ComfyUI to load its workflow with those settings.

## Open the full settings grid

4,400 images of this workflow on the Comfy Hub, one prompt and seed.

## Ming Image 0.2 Design image edit workflow

Edit an existing picture or restage a photo as a designed layout. Connect reference images, draw boxes on them, and the bundled subgraph rewrites your boxes and layout JSON into the caption the model reads. ![Ming Image 0.2 Design image edit workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/image_ming_image_01_design_image_edit-1.webp)

## Download Workflow

Download JSON or search “Ming Image 0.2 Design: Image Edit” in Template Library

## yellow_arch_daisy_field.png

Example photo to edit. Replace it with your own picture

Opening the template from Template Library loads the file for you. If you import the downloaded JSON instead, download `yellow_arch_daisy_field.png` and select it in the **LoadImage** node.

  * **Reference images** : up to eight (`image_1` to `image_8`); only `image_1` is required
  * **Input size** : enable the `Resize Image/Mask` node (select it and press `Ctrl-B`) when the picture is larger than 2048 x 2048
  * **Weights** : the edit template loads the diffusion model, text encoder and VAE from Model downloads. The prompt-rewriting encoder is not used
  * **Prompt** : describe the edit in plain language, or keep the bounding-box builder and let it write Ming’s Figma-style caption



## Prompt guide

  * [Text-to-image prompt rewriting](https://github.com/inclusionAI/Ming-Image#text-to-image-prompt-rewriting): the official prompt structure and the rewriter system prompt that this workflow’s enhancer runs
  * [Transparent-background generation tip](https://github.com/inclusionAI/Ming-Image#transparent-background-generation-tip): the fixed RGBA phrases to prepend to a prompt



## Get started

  1. Update ComfyUI to the latest version. Ming Image 0.2 support is in the newest ComfyUI builds
  2. Go to Template Library, search for `Ming Image 0.2 Design`



Comfy Desktop and Comfy Cloud follow stable releases, so a model that is only supported in the newest ComfyUI build may not be available there yet.

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/image/ming-image/ming-image-0-1-design.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/image/ming-image/ming-image-0-1-design)

[Mage-Flow](https://docs.comfy.org/tutorials/image/mage-flow/mage-flow)[Chroma1](https://docs.comfy.org/tutorials/image/chroma/chroma1)
