---
url: https://docs.comfy.org/built-in-nodes/MinimaxSubjectToVideoNode/
title: MiniMax Subject to Video - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:09.978744+00:00
---

# MiniMax Subject to Video - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/MinimaxSubjectToVideoNode/

Minimax

# MiniMax Subject to Video - ComfyUI Built-in Node Documentation

Copy pageCopy page

Generates a video synchronously based on a subject image and a text prompt using MiniMax’s API.

Copy pageCopy page

Generates a video synchronously based on a subject image and a text prompt using MiniMax’s API. This node takes an image of a subject and a description to create a video that animates or features that subject according to the prompt.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`subject`| Image of subject to reference for video generation| IMAGE| Yes| -  
`prompt_text`| Text prompt to guide the video generation (default: empty string)| STRING| Yes| -  
`model`| Model to use for video generation (default: “S2V-01”)| COMBO| No| `"S2V-01"`  
`seed`| The random seed used for creating the noise (default: 0)| INT| No| 0 to 18446744073709551615  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`output`| The generated video based on the input subject image and prompt| VIDEO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MinimaxSubjectToVideoNode/en.md)

* * *

**Source fingerprint (SHA-256):** `e7d496d8e24a776bbea4afe102858e7d31c4f2e273889703eb02cc61e8389055`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/MinimaxSubjectToVideoNode.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/MinimaxSubjectToVideoNode)

[MiniMax Image to Video](https://docs.comfy.org/built-in-nodes/MinimaxImageToVideoNode)[MiniMax Text to Video](https://docs.comfy.org/built-in-nodes/MinimaxTextToVideoNode)
