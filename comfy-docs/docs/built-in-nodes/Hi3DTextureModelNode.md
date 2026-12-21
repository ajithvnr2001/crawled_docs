---
url: https://docs.comfy.org/built-in-nodes/Hi3DTextureModelNode/
title: Hi3D: Texture Model - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:25.338961+00:00
---

# Hi3D: Texture Model - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Hi3DTextureModelNode/

3d

# Hi3D: Texture Model - ComfyUI Built-in Node Documentation

Copy pageCopy page

Paint an existing GLB model from one reference image with Hi3D.

Copy pageCopy page

Paint an existing GLB model from one reference image with Hi3D. The geometry is kept, only the surface changes, so it re-skins a scan or a clay model without remeshing.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| Any GLB model, textured or not. The geometry is kept.| FILE3D| Yes| GLB  
`image`| Reference image that supplies the new colours.| IMAGE| Yes| Single image  
`model`| Texture tier. `"Flash"` writes a 4096 px texture, `"Quality"` 8192 px (default: `"Quality"`).| COMBO| Yes| `"Flash"`  
`"Quality"`  
`pbr`| Add a metallic-roughness map (default: True).| BOOLEAN| Yes| True / False  
`seed`| Seed that controls whether the node re-runs; results are non-deterministic regardless of the seed (default: 42).| INT| Yes| 0 to 2147483647  
  
**Note:** The input must be a GLB file. The node checks the format before upload and rejects anything else.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`GLB`| The repainted model in GLB format.| FILE3DGLB  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DTextureModelNode/en.md)

* * *

**Source fingerprint (SHA-256):** `50dad7242d6389d6dc99b4fbbb1ec3d750efb3d6d71a279ebe3ea9f7e3fa0cc3`

Last modified on December 21, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Hi3DTextureModelNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Hi3DTextureModelNode)

[Hi3D: Texture Model (Multi-View)](https://docs.comfy.org/built-in-nodes/Hi3DTextureModelMultiViewNode)[ByteDance Seed Audio 1.0](https://docs.comfy.org/built-in-nodes/ByteDanceSeedAudio)
