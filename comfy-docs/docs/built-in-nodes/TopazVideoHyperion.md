---
url: https://docs.comfy.org/built-in-nodes/TopazVideoHyperion/
title: TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:16.721935+00:00
---

# TopazVideoHyperion - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/TopazVideoHyperion/

Topaz

# TopazVideoHyperion - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Topaz Hyperion Video HDR & Bit Depth node converts an SDR video to 10-bit HDR, or an 8-bit video to 10-bit, with Topaz Hyperion.

Copy pageCopy page

The Topaz Hyperion Video HDR & Bit Depth node converts an SDR video to 10-bit HDR, or an 8-bit video to 10-bit, with Topaz Hyperion. Resolution and frame rate stay the same.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`video`| The input video to convert. Up to 9000 frames.| VIDEO| Yes| -  
`model`| The Hyperion conversion mode. `"Hyperion 3 HDR"` converts SDR video to 10-bit HDR (PQ, BT.2020); `"Hyperion 3 Bit-Depth"` converts 8-bit video to 10-bit and keeps it SDR.| DYNAMIC_COMBO| Yes| `"Hyperion 3 HDR"`  
`"Hyperion 3 Bit-Depth"`  
  
### Hyperion 3 Bit-Depth Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`banding_removal`| Strength of banding removal (default: 0.5).| FLOAT| Yes| 0.0 to 1.0 (step 0.01)  
`noise_removal`| Strength of noise removal (default: 0.0).| FLOAT| Yes| 0.0 to 1.0 (step 0.01)  
`compression_removal`| Strength of compression artifact removal (default: 0.5).| FLOAT| Yes| 0.0 to 1.0 (step 0.01)  
  
**Important Constraints:**

  * `"Hyperion 3 HDR"` needs an SDR input: an HDR or HDR PQ video raises an error. It also requires at least 10 frames.
  * The input video can have at most 9000 frames.



## Outputs

Output Name| Description| Data Type  
---|---|---  
`video`| The converted video.| VIDEO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TopazVideoHyperion/en.md)

* * *

**Source fingerprint (SHA-256):** `463929747a4821c1f120181949abba798d03c9fdffeb2c3b5b310f9831a7dd29`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/TopazVideoHyperion.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/TopazVideoHyperion)

[TopazVideoEnhanceV3](https://docs.comfy.org/built-in-nodes/TopazVideoEnhanceV3)[Google Veo 3 First-Last-Frame to Video](https://docs.comfy.org/built-in-nodes/Veo3FirstLastFrameNode)
