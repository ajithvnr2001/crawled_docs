---
url: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-image-to-relief/
title: Meshy Image to Relief in ComfyUI: Photo to Carved 3D Model - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-29T16:04:38.950573+00:00
---

# Meshy Image to Relief in ComfyUI: Photo to Carved 3D Model - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-image-to-relief/

## On this page

Back to top

  * Image to relief workflow
  * Set up the piece
  * Outputs
  * Limits



Meshy

# Meshy Image to Relief in ComfyUI: Photo to Carved 3D Model

Copy pageCopy page

Turn one photo into a bas-relief 3D model and a 16-bit depth map with Meshy Image to Relief in ComfyUI for 3D printing, laser engraving, and CNC carving.

Copy pageCopy page

The Meshy Image to Relief Partner Node turns one front-facing photo into a bas-relief mesh and a 16-bit depth map. Relief height follows the photo’s brightness, so dark artwork on a light background comes out raised. That makes it a tool for 3D printing, laser engraving, and CNC carving rather than a way to model an object in the round.

## Image to relief workflow

![Meshy Image to Relief workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_image_to_relief-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Meshy: Image to Relief” in Template Library

## Download Sample Input Image

Get the example artwork for this workflow.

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

## Set up the piece

  1. Load a front-facing image. Put a dark subject on a light background, and flatten any transparency onto white first
  2. Choose `relief_type`: `low` carves 3 mm for laser engraving, CNC, and plaques, `high` carves 6 mm for 3D-printed pieces
  3. Set `size_mm` for the longer side of the photo on the model (20 to 250 mm), and pick `emboss` or `engrave`
  4. Choose a `base`: `plate` adds a backing plate with `base_thickness_mm`, `none` cuts the background away
  5. Set `bend` to `off`, `convex`, or `concave` to wrap the relief around a cylinder
  6. Connect the outputs you need, then click **Run**



## Outputs

Connect only what you need. Meshy generates and downloads the formats wired to the outputs: GLB, STL, OBJ, FBX, USDZ, 3MF, the depth map, or a preview render.

  * The depth map is 16-bit. Save it with **Save Image (Advanced)** as a 16-bit PNG for a laser or CNC height map
  * `mesh_resolution` runs from 512 to 2048 and sets the mesh density. At 1024 the GLB is about 50 MB, and a bend roughly doubles it
  * `color_mapping` colors the GLB, OBJ, FBX, and USDZ from the photo. STL and 3MF stay white



## Limits

  * Height comes from brightness: a busy or dark background flattens the relief
  * One artwork per call, front elevation only. To build an object in the round, use [Meshy 7](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7) image to 3D instead
  * The seed only decides whether the node re-runs. Results are not reproducible



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/meshy/meshy-image-to-relief.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/meshy/meshy-image-to-relief)

[Hunyuan3D 3 0](https://docs.comfy.org/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[T2.5 Smart Topology](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-t2-5)
