---
url: https://docs.comfy.org/built-in-nodes/MultiGPU_Options/
title: MultiGPU Options - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:10.055402+00:00
---

# MultiGPU Options - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/MultiGPU_Options/

Multigpu

# MultiGPU Options - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node allows you to specify the relative performance of each GPU when using multiple graphics cards with different speeds.

Copy pageCopy page

## Overview

This node allows you to specify the relative performance of each GPU when using multiple graphics cards with different speeds. It creates a group of GPU options that can be used to distribute work across devices, though the actual speed-based workload distribution is not yet implemented in the current version.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`device_index`| The index number of the GPU device to configure (default: 0)| INT| Yes| 0 to 64  
`relative_speed`| The relative speed of this GPU compared to others, used for workload distribution (default: 1.0, step: 0.01)| FLOAT| Yes| 0.0 to unlimited  
`gpu_options`| An existing GPU options group to add this device’s options to. If not provided, a new group is created| GPU_OPTIONS| No| -  
  
## Outputs

Output Name| Description| Data Type  
---|---|---  
`GPU_OPTIONS`| A group of GPU options containing the configured device settings, which can be passed to other nodes for multi-GPU operations| GPU_OPTIONS  
  
**Note:** The `relative_speed` parameter is defined but not yet used by the internal scheduler for distributing work across GPUs. In the current implementation, work is distributed evenly across all devices regardless of their relative speeds.

> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/MultiGPU_Options/en.md)

* * *

**Source fingerprint (SHA-256):** `8010460560a69c57d4ee0d8c3728a7a5d999e56ef5316b557fba0c660c9f38b0`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/MultiGPU_Options.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/MultiGPU_Options)

[SaveLoRANode](https://docs.comfy.org/built-in-nodes/SaveLoRANode)[MultiGPU CFG Split](https://docs.comfy.org/built-in-nodes/MultiGPU_WorkUnits)
