---
url: https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-3-5/
title: Tripo H3.5 in ComfyUI: 3D from Text, Image and Views - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.664393+00:00
---

# Tripo H3.5 in ComfyUI: 3D from Text, Image and Views - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-3-5/

## On this page

Back to top

  * Tripo H3.5: Text to Model
  * Tripo H3.5: Image to Model
  * Tripo H3.5: Multi-View to Model
  * What to know



Tripo

# Tripo H3.5 in ComfyUI: 3D from Text, Image and Views

Copy pageCopy page

Generate 3D models with Tripo H3.5 partner nodes in ComfyUI: better thin parts and recessed shapes than 3.1, plus input upscaling on all three templates.

Copy pageCopy page

Tripo H3.5 is a new model version inside the Tripo partner nodes, not a separate node. Select `v3.5-20261108` in `model_version` and the same text, image and multiview nodes run the newer model. It resolves thin parts and recessed shapes better than `v3.1-20260211`.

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

## Tripo H3.5: Text to Model

Describe the object and the node first draws a concept image, then models the geometry from it. The template writes a detailed prompt and returns a GLB or FBX mesh plus a task id for the Tripo Rig and Retarget nodes. ![Tripo H3.5: Text to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_text_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo H3.5: Text to Model” in Template Library

## Tripo H3.5: Image to Model

Upload one reference image. A single clear view of the subject works best. ![Tripo H3.5: Image to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_image_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo H3.5: Image to Model” in Template Library

**Input material**

## api_tripo3_5_image_to_model_input.png

Load into the `LoadImage` node

## Tripo H3.5: Multi-View to Model

Upload up to four views of the same object. Extra views cover the shape more completely, including recessed and hidden areas. ![Tripo H3.5: Multiview to Model workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo3_5_multiview_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo H3.5: Multiview to Model” in Template Library

**Input materials**

## front.png

Front view

## left.png

Left view

## right.png

Right view

## back.png

Back view

## What to know

  * **Version ids** : `v3.5-20261108` is H3.5, `v3.1-20260211` is the previous model, and `v3.0-20250812` is the lightest option.
  * **Input upscaling** : `upscale` enlarges the input before modelling. It only exists on H3.5, and the real gain is on sources under roughly 256 px.
  * **Geometry budget** : `face_limit` set to -1 lets Tripo decide. On H3.5, that is about 1.9M faces for standard geometry and about 4.7M for detailed geometry. Standard accepts up to 2M faces and detailed up to 5M.
  * **Quad output** : `quad` requests a quad mesh, which Tripo clamps at 150,000 faces.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/tripo/tripo-3-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/tripo/tripo-3-5)

[Model Generation](https://docs.comfy.org/tutorials/partner-nodes/rodin/model-generation)[Tripo P2](https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-p2)
