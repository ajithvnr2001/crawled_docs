---
url: https://docs.comfy.org/tutorials/partner-nodes/topaz/hyperion-3/
title: Topaz Hyperion 3: SDR to HDR and 8-bit to 10-bit video conversion - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.888365+00:00
---

# Topaz Hyperion 3: SDR to HDR and 8-bit to 10-bit video conversion - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/topaz/hyperion-3/

## On this page

Back to top

  * What Topaz Hyperion 3 is good at
  * Topaz Hyperion 3
    * Hyperion 3 HDR: SDR to HDR
    * Hyperion 3 Bit-Depth: 8-bit to 10-bit SDR
    * Controls
    * Steps to run
  * Get started



Topaz

# Topaz Hyperion 3: SDR to HDR and 8-bit to 10-bit video conversion

Copy pageCopy page

Convert SDR video to 10-bit HDR or 8-bit SDR to 10-bit SDR with Topaz Hyperion 3 in ComfyUI, keeping the source resolution and frame rate.

Copy pageCopy page

Topaz Hyperion 3 is a video conversion model available in ComfyUI through the Topaz partner nodes. It changes the color and bit depth of a clip without touching its resolution or frame rate. One mode turns SDR footage into 10-bit HDR, the other raises 8-bit SDR to 10-bit SDR. Both modes run on the **Topaz Hyperion Video HDR & Bit Depth** node.

## What Topaz Hyperion 3 is good at

  * **HDR from SDR** : Converts SDR video to 10-bit HDR using PQ and BT.2020 primaries
  * **10-bit without HDR** : Raises 8-bit video to 10-bit and keeps it SDR, ready for color grading
  * **Banding cleanup** : Banding reduction smooths skies and gradients that show visible steps
  * **Separate artifact controls** : Noise and compression reduction each have their own slider
  * **Same size, same speed** : The output keeps the source resolution and frame rate
  * **Long clips** : Accepts up to 9000 input frames



To use the Partner Nodes, you need to ensure that you are logged in properly and using a permitted network environment. Please refer to the [Partner Nodes Overview](https://docs.comfy.org/tutorials/partner-nodes/overview) section of the documentation to understand the specific requirements for using the Partner Nodes.

  * Local users

  * Cloud users




Make sure your ComfyUI is updated.

  * [Download ComfyUI](https://www.comfy.org/download)
  * [Update Guide](https://docs.comfy.org/installation/update_comfyui)

Workflows in this guide can be found in the [Workflow Templates](https://docs.comfy.org/interface/features/template). If you can’t find them in the template, your ComfyUI may be outdated.If nodes are missing when loading a workflow, possible reasons:

  1. You are not using the latest ComfyUI version (Nightly version)
  2. Some nodes failed to import at startup



  * [Cloud](https://cloud.comfy.org) will update after ComfyUI stable release.

So, if you find any core node missing in this document, it might be because the new core nodes have not yet been released in the latest stable version. Please wait for the next stable release.

## Topaz Hyperion 3

Both templates run the same node and differ only by the `model` value, so pick the mode in the dropdown. `Hyperion 3 HDR` has no extra settings; `Hyperion 3 Bit-Depth` adds three sliders.

### Hyperion 3 HDR: SDR to HDR

Convert an SDR clip to 10-bit HDR at its original resolution and frame rate.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “SDR → HDR: Topaz Hyperion 3” in Template Library

Set `model` to `Hyperion 3 HDR` and send an SDR clip. A video that is already HDR is rejected, with a hint to use the Bit-Depth mode instead. Check the saved file on an HDR display, since a standard display shows it flat.

### Hyperion 3 Bit-Depth: 8-bit to 10-bit SDR

Raise an 8-bit SDR clip to 10-bit SDR and smooth the bands that show in gradients.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “8-bit → 10-bit SDR: Topaz Hyperion 3” in Template Library

The output stays SDR, so it plays anywhere the source played. Use a 10-bit player to judge whether the gradients came out smooth. Banding removal is the slider to move first; noise and compression removal clean up separate artifacts in a grainy or heavily compressed source.

### Controls

Control| What it does  
---|---  
`model`| `Hyperion 3 HDR` for SDR to HDR, `Hyperion 3 Bit-Depth` for 8-bit to 10-bit SDR  
`banding_removal`| Bit-Depth mode. 0 to 1, default 0.5. Smooths steps in skies and gradients  
`noise_removal`| Bit-Depth mode. 0 to 1, default 0. Noise reduction strength  
`compression_removal`| Bit-Depth mode. 0 to 1, default 0.5. Reduces block artifacts from a compressed source  
  
Resolution and frame rate are copied from the input, so nothing is upscaled here. `Hyperion 3 HDR` needs at least 10 frames, and both modes accept up to 9000 input frames. The saved file is an MP4 encoded as H265 Main10 with the audio track carried over.

### Steps to run

  1. **Load a video** : upload or select your clip in **LoadVideo**
  2. **Pick the mode** : set `model` on **Topaz Hyperion Video HDR & Bit Depth** to `Hyperion 3 HDR` or `Hyperion 3 Bit-Depth`
  3. **Tune artifacts** (Bit-Depth mode): adjust `banding_removal`, `noise_removal` and `compression_removal`
  4. **Click Queue** : press `Ctrl+Enter` to run



## Get started

  1. Update ComfyUI to 0.50.0 or newer
  2. Go to Template Library, search for `SDR → HDR: Topaz Hyperion 3` or `8-bit → 10-bit SDR: Topaz Hyperion 3`



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/topaz/hyperion-3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/topaz/hyperion-3)

[Topaz Labs](https://docs.comfy.org/tutorials/partner-nodes/topaz/overview)[Starlight Fast 3](https://docs.comfy.org/tutorials/partner-nodes/topaz/video-enhance-starlight-fast-3)
