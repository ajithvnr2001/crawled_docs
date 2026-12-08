---
url: https://docs.comfy.org/built-in-nodes/ByteDanceSeedAudio15StemSeparation/
title: ByteDance Seed Audio 1.5 Stem Separation - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:11.473243+00:00
---

# ByteDance Seed Audio 1.5 Stem Separation - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ByteDanceSeedAudio15StemSeparation/

Audio

# ByteDance Seed Audio 1.5 Stem Separation - ComfyUI Built-in Node Documentation

Copy pageCopy page

Split audio into a vocals track, a sound effects track and a music track with ByteDance Seed Audio 1.5.

Copy pageCopy page

Split audio into a vocals track, a sound effects track and a music track with ByteDance Seed Audio 1.5. It works best on dialogue, films and videos; songs are often refused by ByteDance’s content filter.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`audio`| Audio to separate, 2 seconds to 6 minutes. Only the first channel of a multi-channel input is used.| AUDIO| Yes| 2 seconds to 6 minutes  
`seed`| Seed controls whether the node should re-run; results are non-deterministic regardless of seed. (default: 42)| INT| Yes| 0 to 2147483647  
  
**Constraints:**

  * The audio must be between 2 seconds and 6 minutes long.
  * Multi-channel audio is reduced to its first channel before upload; the other channels are ignored.
  * The node stops with an error when the service returns fewer than three tracks, which happens when the content filter refuses the input, for example on many songs.



## Outputs

Output Name| Description| Data Type  
---|---|---  
`vocals`| The isolated vocal (speech or singing) track.| AUDIO  
`effects`| The isolated sound effects track.| AUDIO  
`music`| The isolated background music track.| AUDIO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ByteDanceSeedAudio15StemSeparation/en.md)

* * *

**Source fingerprint (SHA-256):** `c07d4f3e6331bc6ae3ed6eaf1f34c9dba83031bda979ddf3b9f9cef40372fb26`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ByteDanceSeedAudio15StemSeparation.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ByteDanceSeedAudio15StemSeparation)

[ByteDance Seed Audio 1.5](https://docs.comfy.org/built-in-nodes/ByteDanceSeedAudio15)[ByteDance Seed Audio 1.5 Video to Audio](https://docs.comfy.org/built-in-nodes/ByteDanceSeedAudio15VideoToAudio)
