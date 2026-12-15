---
url: https://docs.comfy.org/built-in-nodes/EmptyAceMusicFlashLatentAudio/
title: EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:19:49.085751+00:00
---

# EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/EmptyAceMusicFlashLatentAudio/

Latent

# EmptyAceMusicFlashLatentAudio - ComfyUI Built-in Node Documentation

Copy pageCopy page

Creates an empty audio latent for the ACE Music v1 Flash model, sized to the requested number of seconds.

Copy pageCopy page

Creates an empty audio latent for the ACE Music v1 Flash model, sized to the requested number of seconds. Connect the latent where a latent is expected, and connect the `seconds` output of ACE Music Flash Generate Music to this node’s `seconds` input so the latent still matches the song when it ends before the maximum duration.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`seconds`| Length of the audio latent in seconds (default: 30).| FLOAT| Yes| 0.04 to 600 (step 0.04)  
`batch_size`| Number of latent samples in the batch (default: 1).| INT| Yes| 1 to 4096  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`LATENT`| The empty audio latent, with 128 channels and one frame per 1/25 second of audio.| LATENT  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/EmptyAceMusicFlashLatentAudio/en.md)

* * *

**Source fingerprint (SHA-256):** `4a22e55b49ddae5fd02170fb7a32fa9affa95b0a47f1dbe6a99b38bdd71bbb8d`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/EmptyAceMusicFlashLatentAudio.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/EmptyAceMusicFlashLatentAudio)

[MiniMax H3 Latent Upscale With Model](https://docs.comfy.org/built-in-nodes/MiniMaxH3LatentUpscaleWithModel)[Load Audio Encoder](https://docs.comfy.org/built-in-nodes/AudioEncoderLoader)
