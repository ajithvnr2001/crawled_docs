---
url: https://docs.comfy.org/tutorials/video/pan2/fastpan2/
title: FastPAN2 in ComfyUI: world model video generation from a scene and an action - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:12:00.261923+00:00
---

# FastPAN2 in ComfyUI: world model video generation from a scene and an action - ComfyUI

> Source: https://docs.comfy.org/tutorials/video/pan2/fastpan2/

## On this page

Back to top

  * Model highlights
  * FastPAN2 world model workflow
  * FastPAN2 model downloads
  * Get started



PAN2

# FastPAN2 in ComfyUI: world model video generation from a scene and an action

Copy pageCopy page

Run PAN 2, the world model from IFM at MBZUAI, in ComfyUI. Give it a starting frame and a description of the action, and it renders how the scene plays out as video.

Copy pageCopy page

PAN 2 is a world model, not only a video generator: it simulates how a scene changes in response to an action. Give it a starting frame and describe what happens next, and it plays the scene forward as video. It comes from the Institute of Foundation Models at MBZUAI.

## Model highlights

  * **Action, not style** : the prompt describes what happens over time (what moves, where the camera travels, what comes into view), and the model renders the outcome
  * **Long single simulations** : up to 20 seconds per run, at 24 frames per second
  * **A caption writer does the reasoning** : a large language model first writes the next world state as a timed description with events, actions bound to actors and camera motion. The video model then renders the detail that description leaves open
  * **Start from an image or from text** : run it from a frame, or bypass the image and go text only
  * **Useful beyond video** : the same loop lets an agent imagine the outcome of a plan before acting on it
  * **Runs locally** : the caption writer can run on your own GPU, or be swapped for a partner LLM node

**Licence** : Apache 2.0, so commercial use is allowed. **Where the weights come from** : [IFM/PAN2](https://huggingface.co/IFM/PAN2) is the official repository. ComfyUI loads the repackaged files from [Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2). The method behind it is described in [arXiv 2611.38268](https://arxiv.org/abs/2611.38268). The template runs `fastpan2_int8_convrot.safetensors` and does the caption rewriting locally with Qwen3.8-27B. Its latent is 1248x800, so the template renders landscape at 24 frames per second while the upstream reference output is portrait.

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

## FastPAN2 world model workflow

Give it a starting frame and describe the action, and it renders how the scene continues. Bypass the `Load Image` node with `Ctrl+B` and the same template turns into text to video.

## Download Workflow

Download JSON or search “FastPAN2: World Model” in Template Library

## Input image: architectural_rendering_modern.png

The starting frame, or use your own. Opening the template from Template Library loads it for you; if you import the downloaded JSON, download the file and select it in the Load Image node.

**Length** : one duration value sets the clip length, 5 seconds by default. The frame count is computed from it as `4 * ceil(seconds * 24 / 4) + 1` at 24 fps, so changing that single number is all it takes to go longer or shorter. Upstream PAN 2 supports up to 20 seconds. **Describe an action, not a picture.** The rewriter wants a scene that can be followed through time: what moves, which way the camera travels, what comes into view, and what has to stay put. One subject and two or three actions read better than a crowded request. **Sampling** : 8 steps at CFG 1 with `euler` and `simple`. Sparse attention is on, keeping 10 percent of tokens with `vsa`, which is what makes a run at this resolution fit in memory. **If the generated caption comes back empty** , the video renders as noise. Try another seed first, then raise the rewriter’s `max_length` from 8192 to 12288, then shorten the request to one subject, a couple of actions and 10 seconds or less. The local Qwen3.8-27B is the weak link here: a partner LLM node (ChatGPT, Claude, Gemini or OpenRouter) can replace it, with the same request and policy.

## FastPAN2 model downloads

## Diffusion: fastpan2_int8_convrot.safetensors

Int8 diffusion backbone. Place in `ComfyUI/models/diffusion_models/`

## Text encoder: qwen3.5_9b_int8_convrot.safetensors

Frozen Qwen3.5-9B text encoder, 9.1 GB. Place in `ComfyUI/models/text_encoders/`

## Caption LLM: qwen3.8_27b_w4a8.safetensors

Runs the prompt rewriter locally, 16.1 GB. Place in `ComfyUI/models/text_encoders/`

## VAE: wan2.2_vae.safetensors

Wan 2.2 VAE, 1.3 GB. Place in `ComfyUI/models/vae/`

The [Comfy-Org/PAN2](https://huggingface.co/Comfy-Org/PAN2) repository also ships the standard bf16 and int8 backbones, `pan2_bf16.safetensors` and `pan2_int8_convrot.safetensors`. The sampler settings above are tuned for the fast checkpoint; expect to raise the step count when you load a standard one.

## Get started

  1. Update ComfyUI to version 0.48.0 or newer, or use the latest [Comfy Desktop](https://www.comfy.org/download)
  2. In Template Library, search for `FastPAN2`
  3. Load the workflow and download the four model files plus the sample image
  4. Describe the action in the multiline text node, then run
  5. For text to video, select `Load Image` and press `Ctrl+B` to bypass it



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/video/pan2/fastpan2.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/video/pan2/fastpan2)

[Cosmos-Predict2](https://docs.comfy.org/tutorials/video/cosmos/cosmos-predict2-video2world)[Kandinsky 5.0](https://docs.comfy.org/tutorials/video/kandinsky/kandinsky-5)
