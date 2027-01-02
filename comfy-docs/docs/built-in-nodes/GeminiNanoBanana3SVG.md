---
url: https://docs.comfy.org/built-in-nodes/GeminiNanoBanana3SVG/
title: Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:16.213523+00:00
---

# Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/GeminiNanoBanana3SVG/

Gemini

# Gemini Nano Banana 3 SVG - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Gemini Nano Banana 3 SVG node turns a design into an editable layered SVG, edits an existing SVG design, or creates a new one from a text prompt

Copy pageCopy page

The Gemini Nano Banana 3 SVG node turns a design into an editable layered SVG, edits an existing SVG design, or creates a new one from a text prompt, using Gemini Nano Banana 3’s SVG layering mode.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`images`| Optional designs to convert or reference images, up to 14. Growable slot: connect images to `image_1` through `image_14`.| AUTOGROW| Yes| Up to 14 images  
`prompt`| Describe the SVG to create, or the conversion and edits to apply to the input design (default: empty, at least 1 character).| STRING| Yes| Multiline text (at least 1 character)  
`resolution`| Sharpness of the photos embedded in the SVG when zoomed in or printed. Both look the same at normal size.| COMBO| Yes| `"1K"`  
`"2K"`  
`thinking_level`| Higher levels add more vector detail but take longer and cost more (default: `"MEDIUM"`).| COMBO| Yes| `"MINIMAL"`  
`"MEDIUM"`  
`"HIGH"`  
`seed`| The model ignores the seed. Change it to run the node again with the same inputs (default: 42).| INT| Yes| 0 to 18446744073709551615  
`system_prompt`| Foundational instructions that dictate an AI’s behavior (default: built-in Gemini image system prompt).| STRING| No| Multiline text  
  
**Note:** The prompt must contain at least one non-whitespace character. `system_prompt` is an advanced input; when left empty the node uses no system instruction beyond the model default.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`svg`| The generated layered SVG document.| SVG  
`image`| Google’s own render of the final design.| IMAGE  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/GeminiNanoBanana3SVG/en.md)

* * *

**Source fingerprint (SHA-256):** `7e245f690130f5086b7f407f774cb5e607c4e5081af0ffaa84cf0901178d4f07`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/GeminiNanoBanana3SVG.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/GeminiNanoBanana3SVG)

[Nano Banana 2.1](https://docs.comfy.org/built-in-nodes/GeminiNanoBanana2V2)[Grok Image Edit](https://docs.comfy.org/built-in-nodes/GrokImageEditNode)
