---
url: https://docs.comfy.org/tutorials/partner-nodes/rodin/polygen/
title: Rodin 3D Smart Low-Poly: 2,000-triangle low-poly meshes from 5 photos in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.527179+00:00
---

# Rodin 3D Smart Low-Poly: 2,000-triangle low-poly meshes from 5 photos in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/rodin/polygen/

## On this page

Back to top

  * What Rodin 3D Smart Low-Poly is good at
  * Rodin 3D Smart Low-Poly workflow
  * What to know



Rodin

# Rodin 3D Smart Low-Poly: 2,000-triangle low-poly meshes from 5 photos in ComfyUI

Copy pageCopy page

Rebuild any object as a clean low-poly 3D mesh in ComfyUI with Rodin 3D Smart Low-Poly: 1 to 5 photos, a prompt or an existing model, fresh PBR textures and a triangle budget you set.

Copy pageCopy page

Rodin 3D Smart Low-Poly rebuilds a detailed object as a clean low-poly mesh. One to five photos, a text prompt, the task id of a Rodin Gen-2.5 run or a model you already own go in, and a GLB, FBX, OBJ or STL with fresh textures comes out. The triangle budget is a number you set, so the result lands inside a real-time or game-engine limit instead of being whatever the remesher chose.

## What Rodin 3D Smart Low-Poly is good at

  * **Four ways in** : one to five photos of the same object, a text prompt, a Rodin Gen-2.5 task id, or a GLB, FBX, OBJ, STL or USDZ file you supply
  * **A triangle budget you set** : `face_count` runs from 200 to 10,000 triangles and defaults to 4,000, with a quad counting as two
  * **Three topology styles** : `Quad` for even loops that deform well, `Triangle` for the raw triangulated mesh, and `NGon` for flat surfaces built from fewer faces
  * **Fresh textures** : `PBR` or `Shaded` materials at five texture budgets from `extreme-low` to `extreme-high`, at 2K with `Basic` resolution and 4K with `High`
  * **The original texture when it exists** : with `source` on `3D model`, `transfer_texture` carries the model’s own maps across instead of baking new ones
  * **Formats that keep the topology** : `fbx` and `obj` keep quads and n-gons, while `glb` and `stl` always store triangles. `obj` and `stl` come without textures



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

## Rodin 3D Smart Low-Poly workflow

Photos in, low-poly mesh out. The template loads one photo of a vintage rangefinder camera and asks for 2,000 triangles, so the result is a faceted mesh with a fresh PBR texture. Switch the viewport to wireframe in a 3D editor to inspect the topology. ![Rodin 3D Smart Low-Poly workflow: a rangefinder camera shown as a textured render on one side and as a faceted low-poly wireframe on the other](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_rodin3d_polygen-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Rodin 3D: Smart Low-Poly” in Template Library

**Input material**

## rangefinder.png

Load into the `Load Image` node. The object to rebuild

Opening the template from Template Library loads the image for you. Importing the downloaded JSON does not, so download `rangefinder.png` and select it in the `Load Image` node.

## What to know

  * **`source`** : `images` takes 1 to 5 views of the same object and more views keep the silhouette closer to the original, `text` takes a prompt of up to 1,024 characters, `Rodin task` takes the task id from a Rodin Gen-2.5 node and makes the textures again from that task’s images or prompt, and `3D model` takes a file standing +Y up, or +Z up for STL
  * **Geometry only** : `material` set to `None` returns the mesh on its own and ignores the texture settings
  * **Texture transfer caveat** : a model made with material `Shaded` comes out black when `transfer_texture` carries its texture across. Use `source` `Rodin task` for those
  * **Texture size** : `texture_mode` on `extreme-high` raises the 2K and 4K sizes to 6K and 12K. `uhd_texture` sharpens fine detail and doubles the base colour texture, except at `extreme-high`; leave it off if the result shows artifacts
  * **NGon returns less** : an `NGon` mesh usually comes back under the `face_count` you asked for
  * **Seed** : not sent to Rodin. Change it to run the node again with the same inputs
  * **Version** : the workflow needs ComfyUI 0.49.3 or later

To rig the low-poly result with a skeleton and a stock animation, see [Rodin 3D Rigging](https://docs.comfy.org/tutorials/partner-nodes/rodin/rigging). For the generation nodes that build a model from scratch, see [Rodin model generation](https://docs.comfy.org/tutorials/partner-nodes/rodin/model-generation).

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/rodin/polygen.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/rodin/polygen)

[Texture Nodes](https://docs.comfy.org/tutorials/partner-nodes/patina/material-generation)[Rigging](https://docs.comfy.org/tutorials/partner-nodes/rodin/rigging)
