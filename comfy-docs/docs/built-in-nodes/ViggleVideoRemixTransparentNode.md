---
url: https://docs.comfy.org/built-in-nodes/ViggleVideoRemixTransparentNode/
title: Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.353759+00:00
---

# Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ViggleVideoRemixTransparentNode/

Viggle

# Viggle Video Remix (Transparent) - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Viggle Video Remix (Transparent) node replaces the main person in a video with a character from an image using Viggle

Copy pageCopy page

The Viggle Video Remix (Transparent) node replaces the main person in a video with a character from an image using Viggle, and returns the frames plus a mask of the character. Use Join Image with Alpha and Save WEBM to write a transparent video: pick the vp9 codec (av1 drops the alpha channel) and set fps to 25 (the default is 24). Cost scales with output duration.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`image`| The character that replaces the main person in the video. One image.| IMAGE| Yes| N/A  
`video`| The motion source. Only the main (front, center) person is replaced; others stay. 0.5-60 s, up to 100 MB.| VIDEO| Yes| 0.5 to 60 seconds  
`model`| V4 keeps the character’s proportions and details; V3 slims the character toward human proportions (default: `"V4"`).| COMBO| Yes| `"V3"`  
`"V4"`  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed (default: 42).| INT| Yes| 0 to 2147483647  
  
**Note:** The image input must hold exactly one image; a batch is refused. The video is converted to MP4 (H.264) before upload, odd dimensions are cropped to even, and a video over 100 MB is refused.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`images`| Frames at 25 fps. Set the Save WEBM fps to 25; it defaults to 24.| IMAGE  
`mask`| 1 where the background is. Use Join Image with Alpha and Save WEBM (vp9 codec only) for a transparent video; add Invert Mask before Image Composite Masked.| MASK  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixTransparentNode/en.md)

* * *

**Source fingerprint (SHA-256):** `cb2985704f258f2f755abc152d230da166720a155ea2d8e85704b5da55190b05`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ViggleVideoRemixTransparentNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ViggleVideoRemixTransparentNode)

[Viggle Video Remix](https://docs.comfy.org/built-in-nodes/ViggleVideoRemixNode)[SamplerDpmpp2mSde](https://docs.comfy.org/built-in-nodes/SamplerDpmpp2mSde)
