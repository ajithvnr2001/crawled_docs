---
url: https://docs.comfy.org/built-in-nodes/ResizeAndPadImage/
title: Resize And Pad Image - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:31.807260+00:00
---

# Resize And Pad Image - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/ResizeAndPadImage/

Transform

# Resize And Pad Image - ComfyUI Built-in Node Documentation

Copy pageCopy page

The ResizeAndPadImage node resizes an image to fit within specified dimensions while maintaining its original aspect ratio.

Copy pageCopy page

The ResizeAndPadImage node resizes an image to fit within specified dimensions while maintaining its original aspect ratio. It scales the image down proportionally to fit within the target width and height, then adds padding around the edges to fill any remaining space. The padding color and interpolation method can be customized to control the appearance of the padded areas and the quality of the resizing.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`image`| The input image to be resized and padded| IMAGE| Yes| -  
`target_width`| The desired width of the output image (default: 512)| INT| Yes| 1 to MAX_RESOLUTION  
`target_height`| The desired height of the output image (default: 512)| INT| Yes| 1 to MAX_RESOLUTION  
`padding_color`| The color to use for padding areas around the resized image (default: “white”)| COMBO| Yes| ”white"  
"black”  
`interpolation`| The interpolation method used for resizing the image (default: “area”)| COMBO| Yes| ”area"  
"bicubic"  
"nearest-exact"  
"bilinear"  
"lanczos"  
"ravu”  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`image`| The resized and padded output image| IMAGE  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/ResizeAndPadImage/en.md)

* * *

**Source fingerprint (SHA-256):** `527a7260282f5233478e00fb33812c5a179d46f69db5e3c8546b8c2551dac176`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/ResizeAndPadImage.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/ResizeAndPadImage)

[Crop Image (Random)](https://docs.comfy.org/built-in-nodes/RandomCropImages)[Resize Images by Longer Edge (DEPRECATED)](https://docs.comfy.org/built-in-nodes/ResizeImagesByLongerEdge)
