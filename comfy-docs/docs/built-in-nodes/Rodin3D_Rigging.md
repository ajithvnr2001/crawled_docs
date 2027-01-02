---
url: https://docs.comfy.org/built-in-nodes/Rodin3D_Rigging/
title: Rodin 3D Rigging - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.185706+00:00
---

# Rodin 3D Rigging - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Rodin3D_Rigging/

Rodin

# Rodin 3D Rigging - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Rodin 3D Rigging node adds a skeleton and skin weights to a 3D character or creature, with an optional stock animation, using the Rodin API.

Copy pageCopy page

The Rodin 3D Rigging node adds a skeleton and skin weights to a 3D character or creature, with an optional stock animation, using the Rodin API. It takes a Rodin task id or a 3D model file and returns the rigged model.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`rodin_task_id`| Task id from a Rodin Gen-2.5 node. Link either this or `model_3d`.| RODIN_TASK_ID, STRING| No| N/A  
`model_3d`| A GLB, FBX, OBJ, STL or USDZ file of one character, standing upright and facing forward: +Y up and +Z forward, or +Z up and -Y forward for STL. Link either this or `rodin_task_id`.| FILE3DGLB, FILE3DFBX, FILE3DOBJ, FILE3DSTL, FILE3DUSDZ, FILE3DANY| No| N/A  
`skeleton`| auto picks the closest skeleton. Choose one yourself to add an animation.| DYNAMIC_COMBO| Yes| `"auto"`  
`"human"`  
`"quadruped"`  
`"bird"`  
`"dragon"`  
`"kaiju"`  
`skinning_method`| How the surface follows the bones. Try the other one if parts stretch or tear. Advanced input (default: `"core"`).| COMBO| Yes| `"shell"`  
`"core"`  
`seed`| Not sent to Rodin. Change it to run again with the same inputs (default: 42).| INT| Yes| 0 to 2147483647  
  
### auto Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
  
### human Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`animation`| Stock animation clip to play on the rig. `none` adds no animation (default: `"none"`).| COMBO| Yes| `"none"`  
Multiple options available (220 human animations)  
`in_place`| Keep a looping animation such as a walk on the spot instead of moving forward (default: False).| BOOLEAN| Yes| False  
True  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d. The Unreal Engine 5, Unity and ActorCore skeletons need rodin_task_id from a Gen-2.5 model; models made in Fast mode or with polygon_count 2K-Triangle or 20K-Triangle are not supported (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
`"fbx (Unreal Engine 5)"`  
`"fbx (Unity)"`  
`"fbx (ActorCore)"`  
  
### quadruped Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`animation`| Stock animation clip to play on the rig. `none` adds no animation (default: `"none"`).| COMBO| Yes| `"none"`  
Multiple options available (187 quadruped animations)  
`in_place`| Keep a looping animation such as a walk on the spot instead of moving forward (default: False).| BOOLEAN| Yes| False  
True  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
  
### bird Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`animation`| Stock animation clip to play on the rig. `none` adds no animation (default: `"none"`).| COMBO| Yes| `"none"`  
`"fly (bird_000001)"`  
`"fly start (bird_000000)"`  
`"glide (bird_000002)"`  
`"hovering (bird_000003)"`  
`"idle standing (bird_000004)"`  
`"run (bird_000005)"`  
`"walk (bird_000006)"`  
`in_place`| Keep a looping animation such as a walk on the spot instead of moving forward (default: False).| BOOLEAN| Yes| False  
True  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
  
### dragon Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`animation`| Stock animation clip to play on the rig. `none` adds no animation (default: `"none"`).| COMBO| Yes| `"none"`  
Multiple options available (187 quadruped animations)  
`in_place`| Keep a looping animation such as a walk on the spot instead of moving forward (default: False).| BOOLEAN| Yes| False  
True  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
  
### kaiju Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`animation`| Stock animation clip to play on the rig. `none` adds no animation (default: `"none"`).| COMBO| Yes| `"none"`  
Multiple options available (220 human animations)  
`in_place`| Keep a looping animation such as a walk on the spot instead of moving forward (default: False).| BOOLEAN| Yes| False  
True  
`export_format`| With model_3d, fbx breaks the textures of models that have normal, metallic or roughness maps; use glb, or rodin_task_id instead of model_3d (default: `"glb"`).| COMBO| Yes| `"glb"`  
`"fbx"`  
  
**Note:** Link exactly one of `rodin_task_id` and `model_3d`; a loader with no file counts as empty. The Unreal Engine 5, Unity and ActorCore export formats need `rodin_task_id` from a Rodin Gen-2.5 node instead of `model_3d`.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`model_file`| The rigged 3D model in the selected export format, with the chosen animation when one is set.| FILE3DANY  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Rodin3D_Rigging/en.md)

* * *

**Source fingerprint (SHA-256):** `374ba1bce958123db385fa85848efe709eed674314b7d458a20415bbc8c5fe14`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Rodin3D_Rigging.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Rodin3D_Rigging)

[Rodin 3D Generate - Regular Generate](https://docs.comfy.org/built-in-nodes/Rodin3D_Regular)[Rodin 3D Generate - Sketch Generate](https://docs.comfy.org/built-in-nodes/Rodin3D_Sketch)
