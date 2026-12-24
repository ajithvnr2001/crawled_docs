---
url: https://docs.comfy.org/tutorials/3d/seed3d-3-0/
title: Seed3D 3.0: AI image to 3D meshes and 8K PBR textures in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.342032+00:00
---

# Seed3D 3.0: AI image to 3D meshes and 8K PBR textures in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/3d/seed3d-3-0/

## On this page

Back to top

  * Model highlights
    * Seed3D 3.0: Image to Mesh
    * Seed3D 3.0: Image to 3D



3D

# Seed3D 3.0: AI image to 3D meshes and 8K PBR textures in ComfyUI

Copy pageCopy page

Turn photos of one object into a 3D asset with ByteDance Seed3D 3.0 in ComfyUI: an untextured mesh for 3D printing, or a textured model with 4K and 8K PBR maps.

Copy pageCopy page

**ByteDance Seed3D 3.0** turns photographs of one object into a 3D asset. Two templates cover the two jobs: an untextured base mesh for 3D printing or retopology, and a textured model with PBR maps for renders and games. Both templates call the hosted Seed3D 3.0 model through Comfy API partner nodes, so there are no weights to download and the generation runs on the API. Each run is billed in credits by the geometry tier you pick, listed on the [API pricing page](https://docs.comfy.org/tutorials/partner-nodes/pricing).

## Model highlights

  * **Up to six views of one object** : the front view is required, and optional back, left, right, top and bottom views fix the surfaces the front cannot show
  * **Five geometry tiers** : `low`, `medium`, `high`, `xhigh` and `ultra`, each with its own target face count you can set, from 10,000 faces up to 3.5 million
  * **Two output paths from one photo** : an untextured mesh, or a textured model that returns base colour, metallic and roughness maps
  * **Textures at 4K or 8K** : the textured path writes 4K by default and doubles the texture tokens for 8K
  * **Print-ready files** : STL and 3MF exports are scaled so the longest side matches the millimetre size you set
  * **Fine relief control** : from `high` upward a `geometry_detail` choice keeps micro surface relief or favours smoother surfaces



### Seed3D 3.0: Image to Mesh

One photo in, one untextured mesh out. This is the 3D print and base-mesh path: no textures and no PBR maps are generated.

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

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed3D 3.0: Image to Mesh” in Template Library

**Input materials** Upload this file to the `LoadImage` node:

## Input image: 3d_seed3d_3_0_image_to_mesh_input_image.png

Front view of the object, here an antlered archer on a plain light background. Opening the template from Template Library loads it for you; if you import the downloaded JSON, download the file and select it in the Load Image node.

**Running it** : pick the `geometry_quality` tier you need, then choose `glb` for DCC work or `stl` / `3mf` with a `size_mm` value for printing, where the mesh is scaled so its longest side matches that size. The mesh is written to `ComfyUI/output/3d/` with the prefix `seed3d_3_0_mesh`. Needs ComfyUI **0.48.3** or newer.

### Seed3D 3.0: Image to 3D

The same photo goes in, and a textured model comes out with the colour and material maps alongside it.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed3D 3.0: Image to 3D” in Template Library

**Input materials** Upload this file to the `LoadImage` node:

## Input image: 3d_seed3d_3_0_image_to_model_input_image.png

Front view of the object, here a scaled creature on a plain dark background. Opening the template from Template Library loads it for you; if you import the downloaded JSON, download the file and select it in the Load Image node.

**Running it** : fine surface relief starts at `high`; `low` and `medium` are for quick drafts. `texture_resolution` is 4k by default, and the model is exported as `glb` or `usdz` next to the base colour, metallic and roughness PNGs. The model is written to `ComfyUI/output/3d/` with the prefix `seed3d_3_0`. Needs ComfyUI **0.49.0** or newer.

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/3d/seed3d-3-0.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/3d/seed3d-3-0)

[Comfy Tatami](https://docs.comfy.org/tutorials/3d/comfy-tatami)[Idol](https://docs.comfy.org/tutorials/3d/idol)
