---
url: https://docs.comfy.org/built-in-nodes/Hi3DMulticolorModelNode/
title: Hi3D: Multicolor Model - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:25.136186+00:00
---

# Hi3D: Multicolor Model - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Hi3DMulticolorModelNode/

3d

# Hi3D: Multicolor Model - ComfyUI Built-in Node Documentation

Copy pageCopy page

Reduce a textured model to a few flat colours for multi-material 3D printing with Hi3D.

Copy pageCopy page

Reduce a textured model to a few flat colours for multi-material 3D printing with Hi3D. Each colour region comes back as its own mesh, so a slicer can assign a filament to it.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| A textured GLB model.| FILE3D| Yes| GLB  
`colors`| Number of flat colours to keep, 0 uses as many colours as the model needs (default: 4).| INT| Yes| 0 to 8  
`format`| Output file format. 3MF opens in slicers; it has no preview (default: `"GLB"`).| COMBO| Yes| `"GLB"`  
`"3MF"`  
`seed`| Seed that controls whether the node re-runs; results are non-deterministic regardless of the seed (default: 42).| INT| Yes| 0 to 2147483647  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`model_3d`| The recoloured model in the selected format.| FILE3D  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DMulticolorModelNode/en.md)

* * *

**Source fingerprint (SHA-256):** `6726661a97b5b66d0c8323c0977fb8ca69fc1493e6ea0cfd6405f5c673099988`

Last modified on December 21, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Hi3DMulticolorModelNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Hi3DMulticolorModelNode)

[Hi3D: Multi-View to Model](https://docs.comfy.org/built-in-nodes/Hi3DMultiViewToModelNode)[Hi3D: Split Model](https://docs.comfy.org/built-in-nodes/Hi3DSplitModelNode)
