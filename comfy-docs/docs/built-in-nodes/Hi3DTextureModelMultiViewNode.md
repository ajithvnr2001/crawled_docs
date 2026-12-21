---
url: https://docs.comfy.org/built-in-nodes/Hi3DTextureModelMultiViewNode/
title: Hi3D: Texture Model (Multi-View) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:24.945450+00:00
---

# Hi3D: Texture Model (Multi-View) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Hi3DTextureModelMultiViewNode/

3d

# Hi3D: Texture Model (Multi-View) - ComfyUI Built-in Node Documentation

Copy pageCopy page

Paint an existing GLB model from a front view plus optional back, left and right views with Hi3D.

Copy pageCopy page

Paint an existing GLB model from a front view plus optional back, left and right views with Hi3D. The geometry is kept; the views only guide the texture.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| Any GLB model, textured or not. The geometry is kept.| FILE3D| Yes| GLB  
`front`| Front view of the model that supplies the new colours. Required.| IMAGE| Yes| Single image  
`back`| Optional back view of the model.| IMAGE| No| Single image  
`left`| Optional view of the model’s left side.| IMAGE| No| Single image  
`right`| Optional view of the model’s right side.| IMAGE| No| Single image  
`pbr`| Add a metallic-roughness map (default: True).| BOOLEAN| Yes| True / False  
`seed`| Seed that controls whether the node re-runs; results are non-deterministic regardless of the seed (default: 42).| INT| Yes| 0 to 2147483647  
  
**Note:** The input must be a GLB file. The node checks the format before upload and rejects anything else. Only `front` is required; wire any combination of `back`, `left` and `right`.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`GLB`| The repainted model in GLB format.| FILE3DGLB  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelMultiViewNode/en.md)

* * *

**Source fingerprint (SHA-256):** `6de4c671c100724b5c7a46483f559133adef1543045c37bff7d83f607ad8fb47`

Last modified on December 21, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Hi3DTextureModelMultiViewNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Hi3DTextureModelMultiViewNode)

[Hi3D: Split Model](https://docs.comfy.org/built-in-nodes/Hi3DSplitModelNode)[Hi3D: Texture Model](https://docs.comfy.org/built-in-nodes/Hi3DTextureModelNode)
