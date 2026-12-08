---
url: https://docs.comfy.org/built-in-nodes/TencentModelTo3DUVNode/
title: Hy3D: Model to UV - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:09.322435+00:00
---

# Hy3D: Model to UV - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/TencentModelTo3DUVNode/

Tencent

# Hy3D: Model to UV - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node uses the Tencent Hunyuan3D API to perform UV unfolding on a 3D model.

Copy pageCopy page

This node uses the Tencent Hunyuan3D API to perform UV unfolding on a 3D model. It takes a 3D model file as input, sends it to the API for processing, and returns the processed model in OBJ and FBX formats along with a generated UV texture image. The input model must have fewer than 30,000 faces.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| Input 3D model (GLB, OBJ, or FBX). The model must have less than 30000 faces.| FILE3D| Yes| GLB  
OBJ  
FBX  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed. (default: 1)| INT| No| 0 to 2147483647  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`OBJ`| The processed 3D model file in OBJ format.| FILE3D  
`FBX`| The processed 3D model file in FBX format.| FILE3D  
`uv_image`| The generated UV texture image.| IMAGE  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentModelTo3DUVNode/en.md)

* * *

**Source fingerprint (SHA-256):** `b69519df055043555ab7f4d75cfb3b77b9011d5a8e93d0b3ba30c7a8674bd2cb`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/TencentModelTo3DUVNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/TencentModelTo3DUVNode)

[Hy3D: Image(s) to Model](https://docs.comfy.org/built-in-nodes/TencentImageToModelNode)[Hy3D: Smart Topology](https://docs.comfy.org/built-in-nodes/TencentSmartTopologyNode)
