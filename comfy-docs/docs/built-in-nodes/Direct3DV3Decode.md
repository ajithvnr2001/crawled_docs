---
url: https://docs.comfy.org/built-in-nodes/Direct3DV3Decode/
title: Direct3D-V3 Decode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:16.008057+00:00
---

# Direct3D-V3 Decode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/Direct3DV3Decode/

Direct3d V3

# Direct3D-V3 Decode - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Direct3D-V3 Decode node extracts the surface of the sampled SDF with Surface Nets, in the frame of the input mesh.

Copy pageCopy page

The Direct3D-V3 Decode node extracts the surface of the sampled SDF with Surface Nets, in the frame of the input mesh. It turns the latent produced by a Direct3D-V3 sampling step back into a mesh.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`samples`| Sampled SDF latent rows to decode. Each row is placed in the frame of the mesh it came from.| LATENT| Yes| N/A  
  
**Note:** When the batch holds one latent row, the output is a single mesh; several rows are packed into a variable mesh batch.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`mesh`| The extracted surface mesh.| MESH  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/Direct3DV3Decode/en.md)

* * *

**Source fingerprint (SHA-256):** `223113801987132073fcccecf5e5f90bd005c205508cd20283a253313c895c49`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/Direct3DV3Decode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/Direct3DV3Decode)

[Empty ACE Music Flash Latent Audio](https://docs.comfy.org/built-in-nodes/EmptyAceMusicFlashLatentAudio)[Load Audio Encoder](https://docs.comfy.org/built-in-nodes/AudioEncoderLoader)
