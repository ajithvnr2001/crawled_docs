---
url: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7-5/
title: Meshy 7.5 in ComfyUI: Text, Image, and Multi-Image to 3D - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:39.475471+00:00
---

# Meshy 7.5 in ComfyUI: Text, Image, and Multi-Image to 3D - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7-5/

## On this page

Back to top

  * What Meshy 7.5 is good at
  * Meshy 7.5 text-to-model workflow
  * Meshy 7.5 image-to-model workflow
  * Meshy 7.5 multi-image-to-model workflow
  * Meshy 7.5 toolset
  * Node controls
  * Get started



Meshy

# Meshy 7.5 in ComfyUI: Text, Image, and Multi-Image to 3D

Copy pageCopy page

Generate textured 3D models with Meshy 7.5 in ComfyUI: text-to-3D, image-to-3D and multi-image workflows, with Ultra Mode at 2k or 4k.

Copy pageCopy page

Meshy 7.5 is the newest Meshy 3D generation model available through the Meshy Partner Nodes. It is the `meshy-7.5` option on **Meshy: Text to Model** , **Meshy: Image to Model** , **Meshy: Multi-Image to Model** and **Meshy: Refine Draft Model** , and three workflow templates ship for it: Text to Model, Image to Model and Multi-Image to Model. All three templates start on `meshy-7.5`. For the older model options and the rest of the Meshy nodes, see [Meshy 7](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7).

## What Meshy 7.5 is good at

  * **Text, image and multi-image to 3D** : Build a mesh from a text prompt, a single image, or two to four views of the same subject
  * **Ultra Mode** : An extra refinement pass for higher-fidelity geometry with finer surface detail. Text to Model and Image to Model run it at `2k` (2048³) or `4k` (4096³); Multi-Image to Model offers both settings as well, with `4k` limited to Meshy 7.5 and `latest`
  * **PBR texturing** : Generate metallic, roughness and normal maps with 2K to 8K base color textures
  * **Full asset pipeline** : The templates include a bypassed Meshy Toolset group for refining, texturing, rigging and animating the generated model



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

## Meshy 7.5 text-to-model workflow

Describe the object in a prompt and Meshy 7.5 builds a draft mesh, which the template saves as a GLB file. The template starts on `meshy-7.5` with `ultra_mode` off and `ultra_resolution` set to `2k`.

## Run on Comfy Cloud

Run the text-to-model workflow instantly on Comfy Cloud.

## Download Workflow

Download the workflow JSON file for local use.

![Meshy 7.5 Text to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_text_to_model-1.webp)

## Meshy 7.5 image-to-model workflow

Convert a single 2D image into a 3D model. Texturing is on by default and can run at 2K, 4K or 8K; `ultra_mode` is off by default.

## Run on Comfy Cloud

Run the image-to-model workflow instantly on Comfy Cloud.

## Download Workflow

Download the workflow JSON file for local use.

![Meshy 7.5 Image to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_image_to_model-1.webp)

## Download Sample Input Image

Get the example input image for this workflow.

## Meshy 7.5 multi-image-to-model workflow

Connect two to four views of the same subject and Meshy 7.5 fuses them into one textured mesh, using the back and sides that a single image has to guess. The template wires three views (front, side and back) and starts with `ultra_mode` on at `4k`, which on this node is limited to Meshy 7.5 and `latest`.

## Run on Comfy Cloud

Run the multi-image-to-model workflow instantly on Comfy Cloud.

## Download Workflow

Download the workflow JSON file for local use.

![Meshy 7.5 Multi-Image to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy7_5_multi_image_to_model-1.webp)

## Download Front View

Front view of the sample subject.

## Download Side View

Side view of the sample subject.

## Download Back View

Back view of the sample subject.

## Meshy 7.5 toolset

Each template includes a **Meshy Toolset** group holding the **Meshy: Refine Draft Model** , **Meshy: Texture Model** , **Meshy: Rig Model** and **Meshy: Animate Model** nodes, bypassed by default. Connect the Text to Model draft’s `meshy_task_id` to Refine Draft Model, and any generation node’s `meshy_task_id` to Texture Model or Rig Model. Texture Model also needs either a `text_style_prompt` or an `image_style` image, because the template leaves both empty. Rig Model only accepts a textured humanoid or four-legged model with at most 380,000 triangles (a quad counts as two), so remesh a denser draft first and run **Meshy: Rigging Check** to confirm it can be rigged. Connect Rig Model’s `rig_task_id` output to Animate Model. Select the group and press Ctrl+B to enable it. The generation node also outputs `GLB` and `FBX` files.

## Node controls

Control| Values| Applies to| Effect  
---|---|---|---  
`model`| `meshy-7.5`, `meshy-7.1`, `meshy-7`, `meshy-6`, `latest`| all four Meshy nodes| Pick `meshy-7.5` for the model this page covers  
`ultra_mode`| `true`, `false`| Text to Model, Image to Model, Multi-Image to Model| Adds an extra refinement pass for finer surface detail  
`ultra_resolution`| `2k`, `4k`| Text to Model, Image to Model, Multi-Image to Model| Resolution of the ultra pass: 2048³ or 4096³. `4k` needs Meshy 7.5, Meshy 7.1 or `latest` on Text to Model and Image to Model, and only Meshy 7.5 or `latest` on Multi-Image to Model  
`should_texture`| `true`, `false`| Image to Model, Multi-Image to Model| Whether to texture the mesh after generation  
`enable_pbr`| off by default| Image to Model, Multi-Image to Model, texturing on| Adds metallic, roughness and normal maps to the base color  
`texture_resolution`| `2k`, `4k`, `8k`| Image to Model, Multi-Image to Model, texturing on| Base color texture resolution  
`target_polycount`| 100 to 300000, default 300000| Text to Model, Image to Model, Multi-Image to Model, remeshing on| Target polygon count of the remeshed model  
`images`| two to four images| Multi-Image to Model| Views of the same subject from different sides  
`pose_mode`| empty, `A-pose`, `T-pose`| Text to Model, Image to Model, Multi-Image to Model| Fixes a character stance  
  
The generation nodes output `meshy_task_id`, `GLB` and `FBX`. They are cloud API nodes: they need a Comfy account with credits and download no model files locally.

## Get started

  1. Update ComfyUI to the latest version
  2. Go to Template Library, search for `Meshy 7.5`
  3. Pick Text to Model, Image to Model or Multi-Image to Model. If you start from another Meshy template, set `model` to `meshy-7.5`



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/meshy/meshy-7-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/meshy/meshy-7-5)

[Hy3D 3.0](https://docs.comfy.org/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Image to Relief](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-image-to-relief)
