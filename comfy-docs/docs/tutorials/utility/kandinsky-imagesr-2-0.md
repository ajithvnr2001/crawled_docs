---
url: https://docs.comfy.org/tutorials/utility/kandinsky-imagesr-2-0/
title: Kandinsky ImageSR 2.0: 4x AI image upscaling in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:52.213848+00:00
---

# Kandinsky ImageSR 2.0: 4x AI image upscaling in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/utility/kandinsky-imagesr-2-0/

## On this page

Back to top

  * Model highlights
  * Image Upscale: Kandinsky ImageSR 2.0
    * Settings and limits
    * Model downloads
    * How to run
  * Related pages



Upscale & Restore

# Kandinsky ImageSR 2.0: 4x AI image upscaling in ComfyUI

Copy pageCopy page

Upscale images up to 4x in ComfyUI with Kandinsky ImageSR 2.0, a one-step diffusion upscaler that rebuilds texture without a prompt and tiles large outputs to stay in VRAM.

Copy pageCopy page

Kandinsky ImageSR 2.0 is a one-step diffusion upscaler from the Kandinsky team. It sharpens an image without a text prompt: the model resizes the picture to the target factor, predicts fine texture in a single diffusion step, then matches the colours back to the original. The idea is faithful enhancement rather than regeneration. The source keeps its composition, so the job is to add back the detail a resize throws away, or invent plausible hair, fabric and foliage texture at 2x and 4x.

## Model highlights

  * **Upscale by 1, 2 or 4** : factor 1 enhances at the original size, 2 and 4 enlarge, and a 4x run yields sixteen times the pixels
  * **No prompt needed** : the model reads the picture, so there is nothing to describe and nothing to get wrong
  * **One sampling step** : a single Euler step, with creativity setting how much new detail it is allowed to add
  * **Colours stay put** : the result is matched back to the source, and the match strength is adjustable when you want the model’s own colour
  * **Tiling for large outputs** : the image is cut into overlapping tiles, so a big upscale stays inside the VRAM you have

**Licence** : MIT. **Where the weights come from** : the model is published by kandinskylab in [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0), and the INT8 ConvRot export this workflow loads is in [kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-INT8-ConvRot). The workflow runs on built-in ComfyUI nodes, with no custom node pack. **Version requirement** : the template needs ComfyUI 0.50.0 or later.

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

## Image Upscale: Kandinsky ImageSR 2.0

Enlarge a photo of a blue and gold macaw and rebuild the feather detail. The template loads the smaller INT8 ConvRot weights, and the two panes of **Compare Images** show the source beside the result. ![Kandinsky ImageSR 2.0 image upscale workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_kandinsky_imagesr_2_0_upscale_image-1.webp)

## Download Workflow

Download JSON or search “Image Upscale: Kandinsky ImageSR 2.0” in Template Library

**Input materials**

## blue_gold_macaw.png

Load into `LoadImage`. Any picture works as a starting point

Opening the template from Template Library loads the file for you. If you import the downloaded JSON instead, download `blue_gold_macaw.png` and select it in `LoadImage`. **Example output**

![Input image](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/input/blue_gold_macaw.png)![Kandinsky ImageSR 2.0 upscale example output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_kandinsky_imagesr_2_0_upscale_image.png)

### Settings and limits

  * **Upscale factor** : `1`, `2` or `4`. Factor 1 keeps the canvas and only adds detail
  * **Creativity** (0 to 8, template value 4): higher values invent more texture. Lower it for text, faces and logos, and check the result in **Compare Images**
  * **Enable tiling** : off in the template. It cuts peak memory on large outputs. Start with 1024 px tiles and a 256 px overlap, which is a quarter of the tile, to soften seams
  * **Color match strength** : on `1` the result matches the source exactly. Lower it to keep more of the model’s own colour



### Model downloads

## Diffusion Model: Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors

Place in `ComfyUI/models/diffusion_models/`. The INT8 ConvRot transform the template loads

## VAE: ae.safetensors

Place in `ComfyUI/models/vae/`. The FLUX.1 VAE the upscaler encodes and decodes with
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors
    │   └── 📂 vae/
    │       └── ae.safetensors
    

### How to run

  1. Update ComfyUI to 0.50.0 or later
  2. Open the template from Template Library, or import the JSON and select the two downloaded files
  3. Choose the upscale factor and creativity, then queue the workflow

The workflow is a subgraph: use **Enter subgraph** on it to reach the loaders, the scheduler and the tile settings. The saved file is written at the scaled size.

## Related pages

  * [Image Upscale](https://docs.comfy.org/tutorials/utility/image-upscale): the other image upscalers in ComfyUI
  * [SeedVR2](https://docs.comfy.org/tutorials/utility/seedvr2): a one-step diffusion upscaler for images and videos
  * [Kandinsky 5](https://docs.comfy.org/tutorials/video/kandinsky/kandinsky-5): the video model from the same team



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/utility/kandinsky-imagesr-2-0.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/utility/kandinsky-imagesr-2-0)

[Image upscale](https://docs.comfy.org/tutorials/utility/image-upscale)[Video upscale](https://docs.comfy.org/tutorials/utility/video-upscale)
