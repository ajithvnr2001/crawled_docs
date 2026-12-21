---
url: https://docs.comfy.org/built-in-nodes/SeamlessTilingVAE/
title: Seamless Tiling (VAE) - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-21T16:43:26.184486+00:00
---

# Seamless Tiling (VAE) - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/SeamlessTilingVAE/

Patch

# Seamless Tiling (VAE) - ComfyUI Built-in Node Documentation

Copy pageCopy page

Makes the VAE encode and decode with the image edges wrapped around, so tiling images have no seam.

Copy pageCopy page

Makes the VAE encode and decode with the image edges wrapped around, so tiling images have no seam. Use it together with Seamless Tiling, which patches the model the same way.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`vae`| VAE to patch.| VAE| Yes| -  
`tile_x`| Wrap the left and right edges (default: True).| BOOLEAN| Yes| True / False  
`tile_y`| Wrap the top and bottom edges (default: True).| BOOLEAN| Yes| True / False  
  
**Note:** Set both options to false when the image should not tile, so its opposite edges do not blend into each other.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`vae`| The patched VAE with edge wrapping enabled.| VAE  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/SeamlessTilingVAE/en.md)

* * *

**Source fingerprint (SHA-256):** `bfbdf592d3f211b00dbbbef603765e74b158d8a6d4ddfea2137aeb86747fdf8c`

Last modified on December 21, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/SeamlessTilingVAE.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/SeamlessTilingVAE)

[Seamless Tiling](https://docs.comfy.org/built-in-nodes/SeamlessTiling)[Adaptive Projected Guidance](https://docs.comfy.org/built-in-nodes/APG)
