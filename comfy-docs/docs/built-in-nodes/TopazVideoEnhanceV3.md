---
url: https://docs.comfy.org/built-in-nodes/TopazVideoEnhanceV3/
title: TopazVideoEnhanceV3 - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:16.947685+00:00
---

# TopazVideoEnhanceV3 - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/TopazVideoEnhanceV3/

Topaz

# TopazVideoEnhanceV3 - ComfyUI Built-in Node Documentation

Copy pageCopy page

The Topaz Video Enhance node upscales a video to FullHD or 4K with a Topaz Starlight or Astra model and can smooth its motion with frame interpolation.

Copy pageCopy page

The Topaz Video Enhance node upscales a video to FullHD or 4K with a Topaz Starlight or Astra model and can smooth its motion with frame interpolation. Pick an `upscaler_model`, an `interpolation_model`, or both; the node sends the video to the Topaz API and returns the enhanced result.

## Inputs

### Common Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`video`| The input video to process.| VIDEO| Yes| -  
`upscaler_model`| The model used to upscale the video. Each option reveals its own sub-parameters below; selecting `"Disabled"` turns upscaling off and leaves only frame interpolation.| DYNAMIC_COMBO| Yes| `"Starlight 2.7"`  
`"Starlight Fast 3"`  
`"Astra 2"`  
`"Disabled"`  
`interpolation_model`| The model used to interpolate frames. Selecting `"Disabled"` turns interpolation off.| DYNAMIC_COMBO| Yes| `"Disabled"`  
`"apo-8"`  
  
The sections below list the sub-parameters shown for each non-disabled option.

### Starlight 2.7 Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`upscaler_resolution`| Target output resolution of the upscale. 4K is limited to 2000 input frames.| COMBO| Yes| `"FullHD (1080p)"`  
`"4K (2160p)"`  
`sharpness`| Sharpness of the upscale; lower values give a softer look (default: 5).| INT| Yes| 1 to 5  
  
### Starlight Fast 3 Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`upscaler_resolution`| Target output resolution of the upscale.| COMBO| Yes| `"FullHD (1080p)"`  
`"4K (2160p)"`  
  
### Astra 2 Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`upscaler_resolution`| Target output resolution of the upscale. Astra 2 is limited to 1500 input frames.| COMBO| Yes| `"FullHD (1080p)"`  
`"4K (2160p)"`  
`creativity`| 0 stays faithful to the source, 1 adds the most new detail (default: 0.5).| FLOAT| Yes| 0.0 to 1.0 (step 0.1)  
`prompt`| Describe what is in the video instead of giving instructions (default: empty).| STRING| Yes| Multiline text  
`sharp`| Sharpness of the source before upscaling: 0 blurs it, 0.5 leaves it unchanged, 1 sharpens it (default: 0.5). Advanced setting.| FLOAT| Yes| 0.0 to 1.0 (step 0.01)  
`realism`| Pulls the result toward photographic realism; 0 uses the model default (default: 0.0). Advanced setting.| FLOAT| Yes| 0.0 to 1.0 (step 0.01)  
  
### apo-8 Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`interpolation_frame_rate`| Output frame rate (default: 60).| INT| Yes| 15 to 240  
`interpolation_slowmo`| Slow-motion factor applied to the input video. For example, 2 makes the output twice as slow and doubles the duration (default: 1). Advanced setting.| INT| Yes| 1 to 16  
`interpolation_duplicate`| Analyze the input for duplicate frames and remove them (default: False). Advanced setting.| BOOLEAN| Yes| False  
True  
`interpolation_duplicate_threshold`| Detection sensitivity for duplicate frames (default: 0.01). Advanced setting.| FLOAT| Yes| 0.001 to 0.1 (step 0.001)  
  
**Important Constraints:**

  * At least one of `upscaler_model` or `interpolation_model` must be enabled; if both are `"Disabled"` the node raises an error.
  * `"Starlight Fast 3"` and `"Astra 2"` do not support HDR videos. Use `"Starlight 2.7"` or connect an SDR video.
  * `"Starlight 2.7"` at `"4K (2160p)"` is limited to 2000 input frames.
  * `"Astra 2"` is limited to 1500 input frames and its `prompt` accepts at most 2000 characters.
  * `"FullHD (1080p)"` limits the short side of the output to 1080 pixels and the long side to 1920 pixels, while `"4K (2160p)"` limits them to 2160 and 3840 pixels. The output keeps the input aspect ratio, is scaled to fit within those limits, and its width and height are rounded to even numbers.
  * Several parameters (`sharp`, `realism`, `interpolation_slowmo`, `interpolation_duplicate`, `interpolation_duplicate_threshold`) are marked as advanced in the UI and may be hidden by default.



## Outputs

Output Name| Description| Data Type  
---|---|---  
`video`| The enhanced video after the selected upscaling and interpolation filters are applied.| VIDEO  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/TopazVideoEnhanceV3/en.md)

* * *

**Source fingerprint (SHA-256):** `6b426bd071edcaeced19fe66cb78807f50fd8e50a2ad61a0a6239b052557b0f2`

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/TopazVideoEnhanceV3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/TopazVideoEnhanceV3)

[Topaz Video Enhance](https://docs.comfy.org/built-in-nodes/TopazVideoEnhanceV2)[TopazVideoHyperion](https://docs.comfy.org/built-in-nodes/TopazVideoHyperion)
