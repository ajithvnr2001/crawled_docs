---
url: https://docs.comfy.org/built-in-nodes/Rodin3D_PolyGen/
title: Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.033400+00:00
---

# Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Rodin3D_PolyGen/

Rodin

# Rodin 3D Smart Low-Poly - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Rodin 3D Smart Low-Poly node creates a clean low-poly model from images, a text prompt, a Rodin task or an existing 3D model, using the Rodin API.

Copy pageCopy page

The Rodin 3D Smart Low-Poly node creates a clean low-poly model from images, a text prompt, a Rodin task or an existing 3D model, using the Rodin API. You choose the number of faces and the mesh mode, and the result can be textured in the same call.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`source`| What to build the low-poly model from.| DYNAMIC_COMBO| Yes| `"images"`  
`"text"`  
`"Rodin task"`  
`"3D model"`  
`seed`| Not sent to Rodin. Change it to run again with the same inputs (default: 42).| INT| Yes| 0 to 2147483647  
  
Each source option shows its own source inputs plus the low-poly settings for that source, listed below.

### images Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`images`| 1-5 views of the same object. Growable slot: connect images to `image_1` through `image_5`.| AUTOGROW| Yes| 1 to 5 images  
`face_count`| Approximate number of triangles; a quad counts as two. NGon usually returns fewer (default: 4000).| INT| Yes| 200 to 10000  
`mesh_mode`| glb and stl files always store triangles; use fbx or obj to keep quads and n-gons (default: `"Quad"`).| COMBO| Yes| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj and stl come without textures (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None returns the geometry only and ignores the texture settings (default: `"PBR"`).| COMBO| Yes| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Texture detail level (default: `"medium"`).| COMBO| Yes| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texture size: 2K for Basic and 4K for High, or 6K and 12K with texture_mode extreme-high (default: `"Basic"`).| COMBO| Yes| `"Basic"`  
`"High"`  
`uhd_texture`| Sharpen fine texture detail and double the size of the base color texture, except with texture_mode extreme-high. Leave it off if the result shows artifacts (default: False).| BOOLEAN| Yes| False  
True  
  
### text Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`prompt`| Text description of the model (default: empty).| STRING| Yes| 1 to 1024 characters  
`face_count`| Approximate number of triangles; a quad counts as two. NGon usually returns fewer (default: 4000).| INT| Yes| 200 to 10000  
`mesh_mode`| glb and stl files always store triangles; use fbx or obj to keep quads and n-gons (default: `"Quad"`).| COMBO| Yes| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj and stl come without textures (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None returns the geometry only and ignores the texture settings (default: `"PBR"`).| COMBO| Yes| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Texture detail level (default: `"medium"`).| COMBO| Yes| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texture size: 2K for Basic and 4K for High, or 6K and 12K with texture_mode extreme-high (default: `"Basic"`).| COMBO| Yes| `"Basic"`  
`"High"`  
`uhd_texture`| Sharpen fine texture detail and double the size of the base color texture, except with texture_mode extreme-high. Leave it off if the result shows artifacts (default: False).| BOOLEAN| Yes| False  
True  
  
### Rodin task Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`rodin_task_id`| Task id from a Rodin Gen-2.5 node. Textures are made again from that task’s images or prompt.| RODIN_TASK_ID, STRING| Yes| N/A  
`face_count`| Approximate number of triangles; a quad counts as two. NGon usually returns fewer (default: 4000).| INT| Yes| 200 to 10000  
`mesh_mode`| glb and stl files always store triangles; use fbx or obj to keep quads and n-gons (default: `"Quad"`).| COMBO| Yes| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj and stl come without textures (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`material`| None returns the geometry only and ignores the texture settings (default: `"PBR"`).| COMBO| Yes| `"PBR"`  
`"Shaded"`  
`"None"`  
`texture_mode`| Texture detail level (default: `"medium"`).| COMBO| Yes| `"extreme-low"`  
`"low"`  
`"medium"`  
`"high"`  
`"extreme-high"`  
`resolution`| Texture size: 2K for Basic and 4K for High, or 6K and 12K with texture_mode extreme-high (default: `"Basic"`).| COMBO| Yes| `"Basic"`  
`"High"`  
`uhd_texture`| Sharpen fine texture detail and double the size of the base color texture, except with texture_mode extreme-high. Leave it off if the result shows artifacts (default: False).| BOOLEAN| Yes| False  
True  
  
### 3D model Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`model_3d`| A GLB, FBX, OBJ, STL or USDZ file, +Y up, or +Z up for STL.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| Yes| N/A  
`face_count`| Approximate number of triangles; a quad counts as two. NGon usually returns fewer (default: 4000).| INT| Yes| 200 to 10000  
`mesh_mode`| glb and stl files always store triangles; use fbx or obj to keep quads and n-gons (default: `"Quad"`).| COMBO| Yes| `"Quad"`  
`"Triangle"`  
`"NGon"`  
`geometry_file_format`| obj and stl come without textures (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
`"obj"`  
`"stl"`  
`transfer_texture`| Carry the model’s own textures over to the low-poly mesh. A model made with material Shaded comes out black; use source Rodin task for it (default: True).| BOOLEAN| Yes| False  
True  
`resolution`| Texture size: 2K for Basic, 4K for High (default: `"Basic"`).| COMBO| Yes| `"Basic"`  
`"High"`  
  
**Note:** The images option accepts at most 5 images; a batched image counts once per frame. The text prompt must be 1 to 1024 characters. `uhd_texture` is an advanced input.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`model_file`| The generated low-poly 3D model in the selected file format.| FILE3DANY  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_PolyGen/en.md)

* * *

**Source fingerprint (SHA-256):** `0b1e11a35fc2ba7cb390d9280c362ad54b2761ae4e51cab782544e76a7c1e9f0`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Rodin3D_PolyGen.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Rodin3D_PolyGen)

[Rodin 3D Gen-2.5 - Text to 3D](https://docs.comfy.org/built-in-nodes/Rodin3D_Gen25_Text)[Rodin 3D Generate - Regular Generate](https://docs.comfy.org/built-in-nodes/Rodin3D_Regular)
