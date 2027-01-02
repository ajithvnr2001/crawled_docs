---
url: https://docs.comfy.org/built-in-nodes/PrunaLipsyncNode/
title: PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:16.649243+00:00
---

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/PrunaLipsyncNode/

Pruna

# PrunaLipsyncNode - ComfyUI Built-in Node Documentation

Copy pageCopy page

Sync the lips of a person in a video to new speech using Pruna P-Video-2 Pro Lipsync.

Copy pageCopy page

Sync the lips of a person in a video to new speech using Pruna P-Video-2 Pro Lipsync. The speech becomes the soundtrack, and the output is rendered at 24 fps.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`video`| Video with a visible face, at least 1 second long and up to 200 MB as H.264 MP4. With several faces only one is synced. The output is at most 1080p.| VIDEO| Yes| At least 1 second; up to 200 MB as H.264 MP4  
`audio`| New speech, at least 1 second long. The output is as long as the shorter of the video and the audio; at least one of them must be 60 seconds or shorter.| AUDIO| Yes| At least 1 second  
`seed`| Seed for the generation (default: 42). The same seed repeats the result.| INT| Yes| 0 to 2147483647  
Step: 1  
  
**Notes:**

  * The video needs a visible face and must be at least 1 second long; the audio must be at least 1 second long.
  * The output is as long as the shorter of the video and the audio, so at least one of them must be 60 seconds or shorter or the node raises an error.
  * The video can be at most 200 MB as H.264 MP4, and the output is at most 1080p.



## Outputs

Output Name| Description| Data Type  
---|---|---  
`video`| The video with the new speech lip-synced.| VIDEO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/PrunaLipsyncNode/en.md)

* * *

**Source fingerprint (SHA-256):** `1869a471b1e7bff76e47850f73831b6e14c1f08c4ddcac5665d834d381040734`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/PrunaLipsyncNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/PrunaLipsyncNode)

[Pruna P-Video-2 Image to Video](https://docs.comfy.org/built-in-nodes/PrunaImageToVideoNode)[PrunaReplaceNode](https://docs.comfy.org/built-in-nodes/PrunaReplaceNode)
