---
url: https://docs.comfy.org/built-in-nodes/TencentSmartTopologyNode/
title: Hy3D: Smart Topology - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:09.251744+00:00
---

# Hy3D: Smart Topology - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/TencentSmartTopologyNode/

Tencent

# Hy3D: Smart Topology - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node performs smart retopology on a 3D model, automatically creating a new, cleaner mesh with optimized polygon count.

Copy pageCopy page

This node performs smart retopology on a 3D model, automatically creating a new, cleaner mesh with optimized polygon count. It connects to a Tencent Hunyuan 3D API to process the model, supporting GLB and OBJ file formats up to 200MB. The node returns the processed model as an OBJ file.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| Input 3D model (GLB or OBJ). The file must be in GLB or OBJ format and cannot exceed 200MB.| FILE3D| Yes| -  
`polygon_type`| Surface composition type.| STRING| Yes| `"triangle"`  
`"quadrilateral"`  
`face_level`| Polygon reduction level.| STRING| Yes| `"medium"`  
`"high"`  
`"low"`  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed. (default: 0)| INT| No| 0 to 2147483647  
  
**Note:** The `seed` parameter is used to trigger a re-run of the node, but the final output is not guaranteed to be the same for the same seed value.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`OBJ`| The processed 3D model with optimized topology, returned in OBJ format.| FILE3D  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TencentSmartTopologyNode/en.md)

* * *

**Source fingerprint (SHA-256):** `effbccb4d239ffb6b575fc547dd54cbb61aa4508502345cb5bef1d66b320926b`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/TencentSmartTopologyNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/TencentSmartTopologyNode)

[Hy3D: Model to UV](https://docs.comfy.org/built-in-nodes/TencentModelTo3DUVNode)[Hy3D: Text to Model](https://docs.comfy.org/built-in-nodes/TencentTextToModelNode)
