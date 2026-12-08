---
url: https://docs.comfy.org/built-in-nodes/Tencent3DPartNode/
title: Hy3D: 3D Part - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:09.649570+00:00
---

# Hy3D: 3D Part - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Tencent3DPartNode/

Tencent

# Hy3D: 3D Part - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node uses the Tencent Hunyuan3D API to automatically identify and generate components of a 3D model based on its structure.

Copy pageCopy page

This node uses the Tencent Hunyuan3D API to automatically identify and generate components of a 3D model based on its structure. It accepts an FBX model, processes it, and returns a new FBX file.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| 3D model in FBX format. Model should have less than 30000 faces.| FILE3D| Yes| FBX, Any  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed. (default: 0)| INT| Yes| 0 to 2147483647  
  
**Note:** The `model_3d` input only supports files in the FBX format. If a different 3D file format is provided, the node will raise an error.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`FBX`| The processed 3D model, returned as an FBX file.| FILE3DFBX  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Tencent3DPartNode/en.md)

* * *

**Source fingerprint (SHA-256):** `827b42559f4b2c341f08c58f53778d27c1c6afce607c36c8d1eae7c208c6a738`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Tencent3DPartNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Tencent3DPartNode)

[Rodin 3D Generate - Smooth Generate](https://docs.comfy.org/built-in-nodes/Rodin3D_Smooth)[Hy3D: 3D Texture Edit](https://docs.comfy.org/built-in-nodes/Tencent3DTextureEditNode)
