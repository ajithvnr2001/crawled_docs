---
url: https://docs.comfy.org/built-in-nodes/ImageBlur/
title: Blur Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:10.576636+00:00
---

# Blur Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ImageBlur/

Filters

# Blur Image - ComfyUI Built-in Node Documentation

Copy pageCopy page

The ImageBlur node applies a Gaussian blur to an image or a mask, allowing for the softening of edges and reduction of detail and noise.

Copy pageCopy page

The `ImageBlur` node applies a Gaussian blur to an image or a mask, allowing for the softening of edges and reduction of detail and noise. It provides control over the intensity and spread of the blur through parameters.

## Inputs

Field| Description| Data Type  
---|---|---  
`image`| The input image or mask to be blurred. This is the primary target for the blur effect.| IMAGE or MASK  
`blur_radius`| Determines the radius of the blur effect. A larger radius results in a more pronounced blur.| `INT`  
`sigma`| Controls the spread of the blur. A higher sigma value means the blur will affect a wider area around each pixel.| `FLOAT`  
  
## Outputs

Field| Description| Data Type  
---|---|---  
`image`| The output is the blurred version of the input image or mask, with the degree of blur determined by the input parameters.| IMAGE or MASK  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageBlur/en.md)

* * *

**Source fingerprint (SHA-256):** `10415f25386ded63e5e2afb24c36ee4960e305ab450c8bba1b7af040ed7736cd`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ImageBlur.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ImageBlur)

[Blend Images](https://docs.comfy.org/built-in-nodes/ImageBlend)[Quantize Image](https://docs.comfy.org/built-in-nodes/ImageQuantize)
