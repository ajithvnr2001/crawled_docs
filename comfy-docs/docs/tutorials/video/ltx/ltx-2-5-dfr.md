---
url: https://docs.comfy.org/tutorials/video/ltx/ltx-2-5-dfr/
title: LTX-2.5 DFR in ComfyUI: Image to Video with Audio - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:06:53.541034+00:00
---

# LTX-2.5 DFR in ComfyUI: Image to Video with Audio - ComfyUI

> Source: https://docs.comfy.org/tutorials/video/ltx/ltx-2-5-dfr/

## On this page

Back to top

  * The three stages
    * Refine pass noise
    * Dark or low-contrast clips
  * Model downloads
  * Model storage
  * Workflow controls
  * Prompting tips



LTX

# LTX-2.5 DFR in ComfyUI: Image to Video with Audio

Copy pageCopy page

Run the LTX-2.5 DFR workflow in ComfyUI: a three-stage Diffusion Fidelity Rendering pipeline that generates video with synchronized audio from one image.

Copy pageCopy page

Generate a video with synchronized audio from a single image through LTX-2.5’s Diffusion Fidelity Rendering path. DFR is the production-quality recipe: a distilled transformer paired with a detailing IC-LoRA, with keyframes generated inside the clip and reused as guides by the later passes. Turn on `Switch to T2V` to run the same pipeline from text alone. For the other LTX-2.5 workflows, see the [LTX-2.5 overview](https://docs.comfy.org/tutorials/video/ltx/ltx-2-5).

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “LTX-2.5 DFR” in Template Library

## Input Image: office_garden_169_outpaint.png

Download the default input image, or use your own image.

## The three stages

Stage| Runs at| Steps| What it does  
---|---|---|---  
1\. Generate| Half the output size| 8| Denoises the video, one detailing keyframe per second, and the audio together in one pass  
2\. Spatial x2| The output size| 3| Upsamples the stage-1 latent and re-samples it with the pixel-spatial detailing IC-LoRA, using the half-resolution latent as reference  
3\. Temporal x2| 241 frames at 48 fps| 4| Doubles the frame rate over the same duration, with the stage-2 keyframes pinned as guides  
  
Every stage samples with the `euler` sampler, `cfg` 1.0, and a fixed `ManualSigmas` schedule. The checkpoint is distilled, so the step counts and the schedules are part of the recipe: changing them changes the look of the result. The third stage is optional and the slowest of the three: it samples 241 frames over 4 steps, against 121 frames over 3 steps in stage 2. Keep `Run 3rd stage - Temporal Upscale` off while you iterate on the prompt and the seed, then turn it on for the final render; skipping it gives a clip at the stage-2 frame rate. Audio is carried from stage 1 through the whole pipeline, so the sound does not change when the temporal pass runs.

### Refine pass noise

Stages 2 and 3 re-sample a latent that already holds the shot, so they need little extra noise. Raising the first value in a pass’s `ManualSigmas` list pushes more noise back into the latent, and that noise surfaces as ghosting and duplicated objects instead of detail. Lowering it keeps more of the stage-1 motion.

### Dark or low-contrast clips

Stage 3 stutters and ghosts on dark, low-contrast footage. The pass is conditioned at twice the clip’s frame rate so its doubled frames still cover the clip’s real duration, and lowering that rate to stop the stutter pulls the video timing away from the audio. Skip the pass on those clips instead.

## Model downloads

The DFR workflow loads the full-precision text encoder and adds the detailing IC-LoRA plus the temporal upscaler, so its model set differs from the other LTX-2.5 workflows.

## Diffusion Model: ltx-2.5-22b-distilled-transformer-comfy-int8-convrot

Place in `ComfyUI/models/diffusion_models/`

## Text Encoder: gemma4-12b-with-proj-ltx-2.5-bf16

Place in `ComfyUI/models/text_encoders/`

## Text Encoder: gemma4_e2b_it_bf16

Optional: only needed when the prompt enhancer is enabled. Place in `ComfyUI/models/text_encoders/`

## LoRA: ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0

Place in `ComfyUI/models/loras/`

## Upscaler: ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0

Place in `ComfyUI/models/latent_upscale_models/`

## Upscaler: ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0

Place in `ComfyUI/models/latent_upscale_models/`

## VAE: ltx-2.5-video-vae-bf16

Place in `ComfyUI/models/vae/`

## VAE: ltx-2.5-audio-vae-bf16

Place in `ComfyUI/models/vae/`

## Model storage
    
    
    ComfyUI/
    ├── 📂 models/
    │   ├── 📂 diffusion_models/
    │   │   └── ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors
    │   ├── 📂 text_encoders/
    │   │   ├── gemma4-12b-with-proj-ltx-2.5-bf16.safetensors
    │   │   └── gemma4_e2b_it_bf16.safetensors (optional)
    │   ├── 📂 loras/
    │   │   └── ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors
    │   ├── 📂 vae/
    │   │   ├── ltx-2.5-video-vae-bf16.safetensors
    │   │   └── ltx-2.5-audio-vae-bf16.safetensors
    │   └── 📂 latent_upscale_models/
    │       ├── ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors
    │       └── ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors
    

## Workflow controls

  * `Start image (I2V)`: the first frame. It is ignored while `Switch to T2V` is on
  * `Output size (aspect / megapixels)`: the target aspect ratio and pixel budget, rounded to multiples of 32. Stage 1 runs at half of this size
  * `Switch to T2V`: run the pipeline from text only, without a start image
  * `Float (fps)` and `Float (Duration)`: 24 fps for 5 seconds by default, which is 121 frames
  * `noise_seed`: the sampler seed. Change it to get a different take from the same prompt
  * `Enable Prompt Enhancer`: rewrite and extend the prompt with the small Gemma 4 encoder before sampling
  * `Enable Tiled Decode`: decode the VAE in tiles to lower VRAM use, at a small cost in fine detail



## Prompting tips

  1. **Write for one continuous shot** : DFR builds the clip around generated keyframes, so describe a scene that unfolds in a single take rather than a sequence of cuts
  2. **Audio in the same pass** : put spoken lines in quotes and describe ambience and effects; the model generates the audio together with the video
  3. **Keep camera moves gentle** : fast moves across noisy textures and smooth gradients are where the pipeline is most likely to show boiling or banding



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/video/ltx/ltx-2-5-dfr.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/video/ltx/ltx-2-5-dfr)

[Pika H3 Flex](https://docs.comfy.org/tutorials/video/pika/pika-h3-flex)[LTX-2.5](https://docs.comfy.org/tutorials/video/ltx/ltx-2-5)
