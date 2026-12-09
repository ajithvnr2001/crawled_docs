---
url: https://docs.comfy.org/tutorials/utility/remove-background-birefnet-v2/
title: BiRefNet v2 in ComfyUI: background removal that keeps hair, wires and thin edges - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:12:00.195396+00:00
---

# BiRefNet v2 in ComfyUI: background removal that keeps hair, wires and thin edges - ComfyUI

> Source: https://docs.comfy.org/tutorials/utility/remove-background-birefnet-v2/

## On this page

Back to top

  * Model highlights
  * BiRefNet v2 remove background workflow
  * BiRefNet v2 model downloads
  * Get started



Segmentation & Background

# BiRefNet v2 in ComfyUI: background removal that keeps hair, wires and thin edges

Copy pageCopy page

Remove any background in ComfyUI with BiRefNet v2. Four checkpoints, an RGBA cutout plus the raw matte, and an expand control for the mask edge.

Copy pageCopy page

BiRefNet v2 is the second generation of BiRefNet, a background removal model that keeps thin structure: single hair strands, wires, mesh, the fine edges that usually disappear. Load a photo and it returns the cutout with a transparent background plus the matte, so you can check what was kept.

## Model highlights

  * **Finer edges** : hair, fur, wires and mesh survive the cutout
  * **One clear subject** : it works best on a picture with a subject you can point at
  * **Four checkpoints** : general cutouts, a fast lite build, large photos, and subjects that blend into the background
  * **Edge control** : `expand` grows or shrinks the matte, and `0` keeps it exactly as the model produced it
  * **Runs locally** : supported natively in ComfyUI, no extra nodes to install

**Licence** : the model code is MIT. The checkpoints are repackaged from the author’s [BiRefNet-V2](https://huggingface.co/ZhengPeng7/BiRefNet-V2-DIS5K) weights, which are built on a DINOv3 backbone that carries its own licence. **What is released** : these four are the weights of the paper’s benchmarks (DIS5K, high resolution salient objects, camouflaged objects). General-use weights for everyday background removal and matting are not published yet, and the author still points at BiRefNet v1 for those, which has [its own page](https://docs.comfy.org/tutorials/utility/remove-background-birefnet). Paper and code: [arXiv 2611.11272](https://arxiv.org/abs/2611.11272) and [ZhengPeng7/BiRefNet-V2](https://github.com/ZhengPeng7/BiRefNet-V2). Four checkpoints cover different jobs. The template loads the general one; swap the value in the model loader to change it.

Checkpoint| Size| Use it for  
---|---|---  
`birefnet_v2_dis5k_bf16`| 596 MB| General cutouts with fine detail. The default  
`birefnet_v2_lite_dis5k_bf16`| 68 MB| Same task, about twice as fast, slightly less precise  
`birefnet_v2_hrsod_bf16`| 596 MB| The main subject of a large photo  
`birefnet_v2_cod_bf16`| 596 MB| Subjects that blend into their surroundings  
  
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

## BiRefNet v2 remove background workflow

Load a photo and the workflow returns the cutout with a transparent background plus the matte, so you can check what was kept. ![BiRefNet v2 remove background workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_birefnet_v2_remove_background-1.webp) ![BiRefNet v2 remove background example output](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/utility_birefnet_v2_remove_background.png)

## Download Workflow

Download JSON or search “Remove Background: BiRefNet v2” in Template Library

## Input image: snowboarder_airborne.png

The photo to cut out, or use your own. Opening the template from Template Library loads it for you; if you import the downloaded JSON, download the file and select it in the Load Image node.

**Edge control** : `expand` grows the matte on a positive value and shrinks it on a negative one. `0` keeps the mask exactly as the model produced it. **Large photos** : the cutout is computed at 1024 pixels by default. For the HRSOD checkpoint on a high resolution photo, raise `resolution` inside the subgraph to 2048 or more, otherwise the mask is computed at the smaller size and scaled up. **Matting** : for soft hair matting rather than a hard cutout, use BiRefNet v1 instead.

## BiRefNet v2 model downloads

You only need the checkpoint you intend to use. All four sit in the same folder.

## Model: birefnet_v2_dis5k_bf16.safetensors

General cutouts, 596 MB. Place in `ComfyUI/models/background_removal/`

## Model: birefnet_v2_lite_dis5k_bf16.safetensors

Fast variant, 68 MB. Place in `ComfyUI/models/background_removal/`

## Model: birefnet_v2_hrsod_bf16.safetensors

High resolution photos, 596 MB. Place in `ComfyUI/models/background_removal/`

## Model: birefnet_v2_cod_bf16.safetensors

Camouflaged subjects, 596 MB. Place in `ComfyUI/models/background_removal/`

## Get started

  1. Update ComfyUI to version 0.48.0 or newer, or use the latest [Comfy Desktop](https://www.comfy.org/download)
  2. In Template Library, search for `BiRefNet v2`
  3. Download the `dis5k` checkpoint and the sample photo
  4. Load your own image in the Load Image node and run



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/utility/remove-background-birefnet-v2.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/utility/remove-background-birefnet-v2)

[WeVisOne-VL](https://docs.comfy.org/tutorials/utility/wevisone-vl)[BiRefNet](https://docs.comfy.org/tutorials/utility/remove-background-birefnet)
