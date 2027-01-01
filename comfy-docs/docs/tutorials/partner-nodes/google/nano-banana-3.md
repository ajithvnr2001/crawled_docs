---
url: https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-3/
title: Nano Banana 3: AI Image Generation, Editing and Layers in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:40:27.940869+00:00
---

# Nano Banana 3: AI Image Generation, Editing and Layers in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-3/

## On this page

Back to top

  * What Nano Banana 3 is good at
  * Use it
  * Workflows
    * Text to Image
    * Image Edit
    * Layer Decomposition
    * Image to SVG
    * Layered SVG
    * Upscale
  * Settings that matter
  * Which model should you pick?
  * Get started



Google

# Nano Banana 3: AI Image Generation, Editing and Layers in ComfyUI

Copy pageCopy page

Generate and edit images with Nano Banana 3 in ComfyUI using ready-made workflows: 1K to 8K output, native alpha, layer decomposition and editable SVG output

Copy pageCopy page

Nano Banana 3 (`gemini-nano-banana-3`) is available in ComfyUI through Partner Nodes. Three nodes cover it: `Nano Banana 3` generates and edits images, `Nano Banana 3 SVG` turns a design into an editable SVG document, and `Gemini Nano Banana 3 Upscale` upscales an image at 2K, 4K or 8K.

## What Nano Banana 3 is good at

  * **Generation and editing in one node** : start from a prompt, or connect reference images and describe the change. Up to 14 references are accepted per call, and an optional `mask` limits an edit to the painted area
  * **1K to 8K output** : pick a preset, or set exact pixel sizes with `custom` for anything from a square icon to a tall poster.
  * **Native alpha** : with `background` set to `transparent` the node returns a real RGBA image, so cut-outs, stickers and logos drop straight into a composite.
  * **Layer decomposition** : ask for a split and one run returns a clean background plate plus each subject on its own full-canvas transparent layer.
  * **Editable SVG output** : the second node returns an SVG document plus the model’s own render of it, for design work that has to stay vector.
  * **Upscaling** : the `Gemini Nano Banana 3 Upscale` node redraws a low-resolution image at `2K`, `4K` or `8K`, and a template upscales with `Nano Banana 3` at 8K.
  * **Adjustable thinking level** : `MINIMAL`, `MEDIUM` and `HIGH` trade speed and credits for more reasoning before the model draws, and `HIGH` also adds vector detail on SVG runs.



## Use it

This runs on the same Comfy account and is billed in the same credits as running it in ComfyUI below. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for per-model rates and [Concurrency limits](https://docs.comfy.org/tutorials/partner-nodes/concurrency-limits) for how many requests you can have in flight.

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

## Workflows

### Text to Image

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Nano Banana 3: Text to Image” in Template Library

Write the description of the image you want and run the workflow. No input files are needed: the prompt is the only input, and the result is saved as a PNG. ![Studio scene of a chubby toy hand gripping a giant banana, surrounded by floating 3D toy props on a yellow sunburst background](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro_3_t2i.png)

### Image Edit

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Nano Banana 3: Image Edit” in Template Library

**Input materials**

## Download Sample Image

The pool photograph used by the workflow

The template runs a single edit node: `Load Image` feeds `Nano Banana 3`, and `Image Compare` shows the result next to the original. Load your own image, describe the change, and run the workflow. To chain edits, add a second `Nano Banana 3` node, wire the first node’s image output into its `images` input, and describe the next change there.

![Mid-century house with a swimming pool in the foreground and two people on the deck](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/nano_banana_3_pool_base.jpg)![The same pool scene with a large pink doodle creature standing behind the house and two small orange doodles on the deck](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_pro_3_image_edit.png)

### Layer Decomposition

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Layer Decomposition: Nano Banana 3” in Template Library

## Download Sample Image

The rainy street scene used by the workflow

Load an image and ask for a split in the prompt, for example “split this scene into a background plate, the vending cart, the ice cream cone, the jackal and the small black dog”. One run returns several images: one clean background plate and one full-canvas transparent layer per subject. Same-size results arrive as a single batch, so use `Image From Batch` to pick a layer. Layer counts come from the prompt, not from a widget. Ask for a single subject instead and the same node isolates it onto a transparent PNG. ![The layers the workflow returns: a clean background, the vending cart, the ice cream cone, the jackal and the small black dog, each isolated on its own transparent canvas](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_nano_banana_pro_3_layer_split.png)

### Image to SVG

`Nano Banana 3 SVG` takes an image plus an instruction and returns an SVG document on its `svg` output and the model’s own render on its `image` output. Connect `Save SVG` for the vector file and `Save Image` for the preview. Flat graphics convert to real paths, so a poster, a logo or a label comes back editable. Photographs inside the design stay as embedded high-resolution image layers, which is how the model keeps them intact. Dense artwork can come back simplified, so ask for dense vector detail and use `thinking_level` `HIGH` when fidelity matters. SVG runs take several minutes and cost more than an image run.

### Layered SVG

This template runs the same `Nano Banana 3 SVG` node as Image to SVG above, so there is no separate layering switch. What makes the result layered is the prompt: this one names four top-level groups with descriptive ids for the background, the sun, the monstera leaf and the strelitzia flower, which is what opens in a vector editor as four layers you can toggle. `Save SVG` writes the editable document and `Save Image` writes the model’s own render of it. ![The layered SVG the workflow returns: a botanical print shown as four stacked sheets, a bird of paradise flower on the top one and a monstera leaf and sun disc on a sheet below](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_nano_banana_pro_3_svg_layering.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Nano Banana 3: Layered SVG” in Template Library

**Input materials**

## Download Sample Image

The flat botanical print the workflow converts

Two settings on this node behave differently from the image nodes, so they are worth knowing before you edit the prompt. `resolution` is `1K` or `2K` here and only sets how sharp the photographs embedded in the SVG stay when zoomed or printed; both look the same at normal size. The template runs `1K` at `thinking_level` `MEDIUM`, and `HIGH` is the level to reach for when the artwork is dense. The node also accepts up to 14 input images, so removing `Load Image` and describing the artwork in the prompt creates a new layered SVG from nothing, while extra references guide an edit of the design you already have.

### Upscale

Upscale a low-resolution image to 8K. The template sends the image to `Nano Banana 3` at `8K` with the prompt `upscale this. refine details. preserve text. retain composition.` and saves the result next to the source. ![Brutalist pavilion upscaled with Nano Banana 3 at 8K](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_nano_banana_3_upscale.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Nano Banana 3: Image Upscale” in Template Library

## Download Sample Image

The low-resolution photograph used by the workflow

The model redraws fine detail when it upscales, so small text and textures can change. For an upscale without a prompt, add the `Gemini Nano Banana 3 Upscale` node from the node library and connect one image. It has a single `resolution` setting: `2K` doubles the size up to about 4 MP, `4K` (default) scales 4x for inputs up to about 2 MP and otherwise 2x up to about 16.7 MP, and `8K` scales 4x and needs an input larger than about 2 MP or with a 4096 px long side. Each image in a batch is upscaled and billed separately, and an input already at the limit comes back at the limit size, which can be smaller than the input.

## Settings that matter

Setting| What it does  
---|---  
`resolution`| `1K`, `2K`, `4K` or `8K`, each with an aspect ratio, or `custom` for exact width and height between 512 and 5632 pixels in steps of 32, as long as width × height stays at or below 2048 × 2048 and the aspect ratio is no wider than 8:1. Presets are the way past that area limit. Higher resolutions cost more per image  
`aspect_ratio`| With `auto` on an edit, the output follows the first reference image’s ratio when that ratio is in the list, otherwise it follows the input’s size. The other values are fixed ratios: `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`  
`background`| `auto` lets the model decide, `opaque` forces a filled background, and `transparent` returns an RGBA image with real transparency  
`mask`| Optional mask for an edit of image 1. Paint what should change in white, including shadows, and describe only that change. Gray above 50% counts as white, so soft edges have no effect, and the edit can blend slightly past the edge. The output keeps image 1’s size, resized into the 512 x 512 to 2048 x 2048 range if needed, and `resolution` is ignored  
`thinking_level`| `MINIMAL` is the fastest and adds no reasoning cost; `MEDIUM` and `HIGH` spend more time and credits before the model draws  
`images`| Up to 14 reference images per call. Each one is wired into a numbered input and passed to the model in order  
`response_modalities`| `IMAGE` returns the picture. `IMAGE+TEXT` also returns the model’s text on the `text` output  
`input_detail`| How much detail the model reads from each input image: `auto`, `low`, `medium`, `high` or `ultra_high`. `auto` uses Google’s default (`high`). It rarely changes results, and higher levels cost slightly more. With a mask, image 1 always uses the default  
`seed`| The model ignores the value. Change it to run the node again with the same inputs  
`system_prompt`| Foundational instructions that shape how the model answers. The default already tells it to always produce an image. Not sent with a mask  
  
8K output produces files between roughly 70 and 120 MB and takes about a minute per image, and a single run cannot return more than one 8K image. Keep templates and batch jobs at 1K to 4K.

## Which model should you pick?

Model| Output resolutions| Thinking levels| Best for  
---|---|---|---  
**Nano Banana 3**|  1K, 2K, 4K, 8K, custom| MINIMAL, MEDIUM, HIGH| Work that needs the sharpest detail, native alpha, layers or vector output  
**[Nano Banana 2.1](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-2-1)**|  1K, 2K, 4K| MINIMAL, MEDIUM, HIGH| Everyday generation and editing at a lower cost  
**[Nano Banana 2](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-2)**|  1K, 2K, 4K| MINIMAL, HIGH| Balanced quality and speed at larger sizes  
**[Nano Banana 2 Lite](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-2-lite)**|  1K| MINIMAL, HIGH| Fast, cheap drafts and high-volume runs  
  
## Get started

  1. Update ComfyUI to 0.47.5 or newer: the workflows use the `Nano Banana 3` node
  2. Double-click the canvas and search for “Nano Banana 3”, or open the Template Library and pick Text to Image, Image Edit, Layer Decomposition, Layered SVG or Image Upscale
  3. Enter a prompt. For editing, load an image into the `Load Image` node first
  4. Choose the resolution and thinking level, then run the workflow

The prompt syntax and the model’s own reference material are documented in Google’s [Nano Banana cookbook](https://github.com/google-gemini/cookbook/blob/main/quickstarts/Get_Started_Nano_Banana.ipynb#nano-banana-3).

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/google/nano-banana-3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/google/nano-banana-3)

[Nano Banana 2.1](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-2-1)[Nano Banana Pro](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-pro)
