---
url: https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-p1/
title: Tripo P1 in ComfyUI: Text, Image, and Multiview 3D Generation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:55.787950+00:00
---

# Tripo P1 in ComfyUI: Text, Image, and Multiview 3D Generation - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-p1/

## On this page

Back to top

  * What Tripo P1 is good at
  * Tripo P1: Text to Model
    * Steps to Run
    * Key Processing Nodes
  * Tripo P1: Image to Model
    * Steps to Run
  * Tripo P1: Multiview to Model
    * Steps to Run
    * Input Tips



Tripo

# Tripo P1 in ComfyUI: Text, Image, and Multiview 3D Generation

Copy pageCopy page

Generate 3D models with Tripo P1 in ComfyUI from text, a single image, or multiview references: clean topology, texturing, rigging, and retargeting.

Copy pageCopy page

The [Tripo P1](https://docs.comfy.org/built-in-nodes/TripoP1ImageToModelNode) Partner Nodes enable fast, high-quality 3D model generation from text prompts, single images, or multi-view references. The generated models come with clean topology, optimized polygon budgets, and support for texturing, rigging, and retargeting — ready for use in game engines and 3D applications.

## What Tripo P1 is good at

  * **Flexible inputs** : Generate 3D models from text prompts, single images, or multi-view references
  * **Clean topology** : Models come with clean topology and optimized polygon budgets
  * **Texturing, rigging, and retargeting** : Generated models support texturing, rigging, and retargeting
  * **Game-ready output** : Assets are ready for use in game engines and 3D applications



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

## Tripo P1: Text to Model

Generate a 3D model from a text description. ![Tripo P1 Text to Model Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_p1_text_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo P1: Text to Model” in Template Library

### Steps to Run

  1. **Enter your prompt** — describe the 3D model in the **TripoP1TextToModelNode**
  2. **Select texture mode** — choose between Textured, None, or PBR
  3. **Enable refinement** — toggle quad remeshing for cleaner topology
  4. **Set seed** — control reproducibility
  5. **Click Queue** — press `Ctrl+Enter` to generate
  6. **Preview and export** — use the **Preview3D** node to inspect, and **SaveGLB** to export



### Key Processing Nodes

After the initial generation, the workflow automatically processes the model through:

  * **TripoTextureNode** — applies materials and textures
  * **TripoConversionNode** — converts to GLTF format (or other export formats)
  * **TripoRigNode** — adds a skeleton for animation
  * **TripoRetargetNode** — applies a preset animation (default: idle)



## Tripo P1: Image to Model

Generate a 3D model from a single reference image. ![Tripo P1 Image to Model Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_p1_image_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo P1: Image to Model” in Template Library

### Steps to Run

  1. **Upload a reference image** — use the **LoadImage** node to load a front-view image of your subject
  2. **Select texture mode** — choose Textured, None, or PBR
  3. **Enable refinement** — toggle quad remeshing
  4. **Choose texture type** — options include `original_image` or `standard`
  5. **Click Queue** — press `Ctrl+Enter` to generate



## Tripo P1: Multiview to Model

Generate a 3D model from multiple viewpoint images for better accuracy. ![Tripo P1 Multiview to Model Workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_tripo_p1_mv_to_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Tripo P1: Multiview to Model” in Template Library

### Steps to Run

  1. **Upload multi-view images** — use multiple **LoadImage** nodes for front, left, back, and other angles
  2. **Select texture mode** — choose Textured, None, or PBR
  3. **Choose detail level** — options include `standard` and `detailed`
  4. **Set texture references** — choose which image drives the texture
  5. **Click Queue** — press `Ctrl+Enter` to generate



### Input Tips

  * Provide at least **front-facing and profile views** for best results
  * Ensure consistent lighting and pose across all reference images
  * Higher-quality input images produce better textured output



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/tripo/tripo-p1.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/tripo/tripo-p1)

[Tripo P2](https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-p2)[Tripo 3.1](https://docs.comfy.org/tutorials/partner-nodes/tripo/tripo-3-1)
