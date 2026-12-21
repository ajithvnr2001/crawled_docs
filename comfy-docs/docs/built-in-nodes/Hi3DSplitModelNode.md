---
url: https://docs.comfy.org/built-in-nodes/Hi3DSplitModelNode/
title: Hi3D: Split Model - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:25.012986+00:00
---

# Hi3D: Split Model - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Hi3DSplitModelNode/

3d

# Hi3D: Split Model - ComfyUI Built-in Node Documentation

Copy pageCopy page

Cut a model into printable parts with Hi3D.

Copy pageCopy page

Cut a model into printable parts with Hi3D. Each part comes back as a separate mesh in one GLB file, so it opens as a kit in a 3D viewer or slicer.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| Model to split. GLB, STL or OBJ, up to 200 MB.| FILE3D| Yes| GLB  
STL  
OBJ  
`mode`| `"character"` splits a figure along a part layout, `"general"` splits any model into parts by shape. Selecting a mode reveals its own inputs.| DYNAMIC_COMBO| Yes| `"character"`  
`"general"`  
`seed`| Seed that controls whether the node re-runs; results are non-deterministic regardless of the seed (default: 42).| INT| Yes| 0 to 2147483647  
  
### Character Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`template`| Part layout to cut the figure along (default: `"6 parts: head, torso, 2 arms, 2 legs"`).| COMBO| Yes| `"2 parts: head, body"`  
`"3 parts: head, torso with arms, legs"`  
`"4 parts: head, torso with arms, 2 legs"`  
`"4 parts: head with torso, 2 arms, legs"`  
`"5 parts: head with torso, 2 arms, 2 legs"`  
`"6 parts: head, torso, 2 arms, 2 legs"`  
`joint`| Connection style between the parts (default: `"ball"`).| COMBO| Yes| `"none"`  
`"ball"`  
`"dovetail"`  
`"pin"`  
`merge_joints`| Attach the joints to the parts instead of making them separate pieces (default: True). Ignored when `joint` is `"none"`.| BOOLEAN| Yes| True / False  
  
### General Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`detail`| How finely the model is split (default: `"medium"`).| COMBO| Yes| `"low"`  
`"medium"`  
`"high"`  
  
**Note:** The input must be GLB, STL or OBJ. The node checks the format before upload and rejects other formats.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`GLB`| One GLB file with each part as a separate mesh.| FILE3DGLB  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Hi3DSplitModelNode/en.md)

* * *

**Source fingerprint (SHA-256):** `d1f50abfffe008c836d4d58146494d8cdd42ba89c130f51b62305032b6851e20`

Last modified on December 21, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Hi3DSplitModelNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Hi3DSplitModelNode)

[Hi3D: Multicolor Model](https://docs.comfy.org/built-in-nodes/Hi3DMulticolorModelNode)[Hi3D: Texture Model (Multi-View)](https://docs.comfy.org/built-in-nodes/Hi3DTextureModelMultiViewNode)
