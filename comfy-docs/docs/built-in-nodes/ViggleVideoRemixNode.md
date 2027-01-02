---
url: https://docs.comfy.org/built-in-nodes/ViggleVideoRemixNode/
title: Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:17.276705+00:00
---

# Viggle Video Remix - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ViggleVideoRemixNode/

Viggle

# Viggle Video Remix - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Viggle Video Remix node replaces the main person in a video with a character from an image, keeping the video’s motion, using the Viggle API.

Copy pageCopy page

The Viggle Video Remix node replaces the main person in a video with a character from an image, keeping the video’s motion, using the Viggle API. Cost scales with output duration.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`image`| The character that replaces the main person in the video. One image.| IMAGE| Yes| N/A  
`video`| The motion source. Only the main (front, center) person is replaced; others stay. 0.5-90 s, up to 100 MB.| VIDEO| Yes| 0.5 to 90 seconds  
`model`| V4 keeps the character’s proportions and details; V3 slims the character toward human proportions (default: `"V4"`).| COMBO| Yes| `"V3"`  
`"V4"`  
`background`| original keeps the video’s scene; solid paints a flat color behind the character.| DYNAMIC_COMBO| Yes| `"original"`  
`"solid"`  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed (default: 42).| INT| Yes| 0 to 2147483647  
  
### Solid Inputs

Shown when `background` is set to `"solid"`.

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`color`| Flat background color painted behind the character (default: `"#00b140"`).| COLOR| Yes| N/A  
  
**Note:** The image input must hold exactly one image; a batch is refused. The video is converted to MP4 (H.264) before upload, odd dimensions are cropped to even, and a video over 100 MB is refused.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`VIDEO`| The remixed video.| VIDEO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ViggleVideoRemixNode/en.md)

* * *

**Source fingerprint (SHA-256):** `bf9b471baf486aca8ce5197470bd36af44eb0f8086b3ee98760fa99655d248b4`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ViggleVideoRemixNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ViggleVideoRemixNode)

[Meta Muse Video Extend](https://docs.comfy.org/built-in-nodes/MetaMuseVideoExtendApi)[Viggle Video Remix (Transparent)](https://docs.comfy.org/built-in-nodes/ViggleVideoRemixTransparentNode)
