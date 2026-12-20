---
url: https://docs.comfy.org/tutorials/utility/sam3d-body/
title: SAM 3D Body: Extract 3D Human Mesh From Video in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:54.011876+00:00
---

# SAM 3D Body: Extract 3D Human Mesh From Video in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/utility/sam3d-body/

## On this page

Back to top

  * SAM 3D Body: 3D Human Mesh Extraction From Video
  * How it works
  * Steps to run
  * Model downloads
    * Model storage location



Pose & Detection

# SAM 3D Body: Extract 3D Human Mesh From Video in ComfyUI

Copy pageCopy page

Extract a full-body 3D human mesh from a video using SAM 3D Body, with pose and shape estimation, face expressions, and a rendered mesh overlay video.

Copy pageCopy page

**SAM 3D Body** is an open-source model that recovers a full-body 3D human mesh from a single video. It combines video tracking, person detection, and mesh prediction to reconstruct the human body with pose, shape, and face expressions, then renders the recovered rig back onto the video. The workflow is useful for motion capture prototyping, biomechanics analysis, and character animation previsualization.

### SAM 3D Body: 3D Human Mesh Extraction From Video

Load a video of a person. Extract a full-body 3D human mesh with pose, shape, and face expressions, rendered as an overlay video. ![SAM 3D Body workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/utility_sam3d_body-1.webp)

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

Run this workflow instantly on Comfy Cloud

## Download Workflow

Download JSON or search “SAM 3D Body: 3D Human Mesh Extraction From Video” in Template Library

**Input materials** Upload this file to the `LoadVideo` node:

## woman_holding_water_glass.mp4

`LoadVideo` node 85 · `woman_holding_water_glass.mp4`

## How it works

  1. **Video tracking** : SAM3 tracks the person across the video frames. Tracking is practically required when multiple people appear in the clip, and improves detection accuracy in general
  2. **Person detection** : RT-DETR detects the person bounding boxes, guided by the text prompt (`person`)
  3. **Mesh prediction** : SAM 3D Body predicts the full-body 3D mesh from the tracked frames, with optional MoGe camera FOV for more accurate alignment with the source video
  4. **Face expressions** : a MediaPipe-based step adds face expressions, which the base model does not detect
  5. **Smoothing** : the mesh sequence is smoothed over time
  6. **Rendering** : a pose file (GLB) is built and the mesh is rendered back onto the video, then saved as an output video



## Steps to run

  1. **Load a video** : use the `LoadVideo` node to load a video of a person
  2. **Queue the workflow** : press Ctrl (Cmd on macOS) + Enter
  3. **Wait for the pipeline** : tracking, detection, mesh prediction, and rendering run in sequence
  4. **View the result** : inspect the mesh in the `Preview3D` node. The overlay video is saved to `ComfyUI/output/video/SAM3D_body/`



## Model downloads

Download the SAM 3D Body model and required files. Place them in the corresponding `models/` subdirectories.

## SAM3 multiplex checkpoint

sam3.1_multiplex_fp16.safetensors: SAM3 multiplex checkpoint for video tracking

## SAM 3D Body detection

sam_3d_body_dinov3_bf16.safetensors: SAM 3D Body detection model (DINOv3 backbone)

## MoGe geometry

moge_2_vitl_normal_fp16.safetensors: optional camera FOV estimation for alignment

## RT-DETR person detector

rt_detr_v4-x-hgnet_fp32.safetensors: RT-DETR person detection model

### Model storage location
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │      └── sam3.1_multiplex_fp16.safetensors
    │   ├── 📂 detection/
    │   │      └── sam_3d_body_dinov3_bf16.safetensors
    │   ├── 📂 geometry_estimation/
    │   │      └── moge_2_vitl_normal_fp16.safetensors
    │   └── 📂 diffusion_models/
    │          └── rt_detr_v4-x-hgnet_fp32.safetensors
    

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/utility/sam3d-body.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/utility/sam3d-body)

[RMBG 3.0](https://docs.comfy.org/tutorials/utility/rmbg-3-0)[MediaPipe Face Detection](https://docs.comfy.org/tutorials/utility/face-detection/mediapipe)
