---
url: https://docs.comfy.org/built-in-nodes/ImageScaleToMaxDimension/
title: Scale Image to Max Dimension - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:31.952598+00:00
---

# Scale Image to Max Dimension - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ImageScaleToMaxDimension/

Upscaling

# Scale Image to Max Dimension - ComfyUI Built-in Node Documentation

Copy pageCopy page

The ImageScaleToMaxDimension node resizes images to fit within a specified maximum dimension while maintaining the original aspect ratio.

Copy pageCopy page

The ImageScaleToMaxDimension node resizes images to fit within a specified maximum dimension while maintaining the original aspect ratio. It calculates whether the image is portrait or landscape oriented, then scales the larger dimension to match the target size while proportionally adjusting the smaller dimension. The node supports multiple upscaling methods for different quality and performance requirements.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`image`| The input image to be scaled| IMAGE| Yes| -  
`upscale_method`| The interpolation method used for scaling the image (default: “area”)| STRING| Yes| ”area"  
"lanczos"  
"bilinear"  
"nearest-exact"  
"bilinear"  
"bicubic"  
"ravu”  
`largest_size`| The maximum dimension for the scaled image (default: 512)| INT| Yes| 0 to 16384  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`image`| The scaled image with the largest dimension matching the specified size| IMAGE  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ImageScaleToMaxDimension/en.md)

* * *

**Source fingerprint (SHA-256):** `ce90c5107466927cb0e17c16e37e47ef939273253497acd4a23c4a73608e4f22`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ImageScaleToMaxDimension.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ImageScaleToMaxDimension)

[Upscale Image By](https://docs.comfy.org/built-in-nodes/ImageScaleBy)[Scale Image to Total Pixels](https://docs.comfy.org/built-in-nodes/ImageScaleToTotalPixels)
