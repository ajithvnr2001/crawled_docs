---
url: https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/
title: Seedance 2.6 (ByteDance) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:46.946440+00:00
---

# Seedance 2.6 (ByteDance) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![ByteDance logo](https://examples.aig.cloudflare.com/provider-icons/bytedance/brand-cd92743fe8fc5e29.svg)![ByteDance logo](https://examples.aig.cloudflare.com/provider-icons/bytedance/brand-dark-71d96657839e4823.svg)

# Seedance 2.6

Text-to-Video • ByteDance

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`bytedance/seedance-2.6`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



ByteDance's newest flagship video model with synchronized native audio, 30-second clips, steadier motion consistency, and 10-bit H.265 output at 1080p and 4K. Supports text-to-video, first/last-frame image-to-video, and multimodal reference-to-video, editing, and extension with up to 30 reference images, 10 reference videos, and 10 reference audio clips.

Model Info|   
---|---  
More information| [link ↗](https://docs.byteplus.com/en/docs/modelark/seedance-2-6)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/bytedance/brand-cd92743fe8fc5e29.svg)![](https://examples.aig.cloudflare.com/provider-icons/bytedance/brand-dark-71d96657839e4823.svg)[ByteDance ↗](https://seed.bytedance.com/)| `bytedance`| 

  * Default (per second): $0.2528
  * @1080p non-video input (per second): $0.622
  * @1080p video input (per second): $2.6196
  * @4k non-video input (per second): $1.0108
  * @4k video input (per second): $4.3546
  * @720p non-video input (per second): $0.2528
  * @720p video input (per second): $1.0584

  
  
## Usage
    
    
    const response = await env.AI.run(
      'bytedance/seedance-2.6',
      {
        prompt: 'A golden retriever running through a field of sunflowers on a sunny day',
        duration: 5,
        resolution: '720p',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "bytedance/seedance-2.6",
      "input": {
        "prompt": "A golden retriever running through a field of sunflowers on a sunny day",
        "duration": 5,
        "resolution": "720p"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/bytedance/seedance-2.6/simple-video.mp4"
      }
    }

## Examples

**Cinematic Wide Shot** — Longer cinematic video with an explicit 16:9 aspect ratio
    
    
    const response = await env.AI.run(
      'bytedance/seedance-2.6',
      {
        prompt:
          'A dramatic drone shot flying through misty mountain peaks at sunrise, cinematic lighting with volumetric fog',
        aspect_ratio: '16:9',
        duration: 12,
        resolution: '720p',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "bytedance/seedance-2.6",
      "input": {
        "prompt": "A dramatic drone shot flying through misty mountain peaks at sunrise, cinematic lighting with volumetric fog",
        "aspect_ratio": "16:9",
        "duration": 12,
        "resolution": "720p"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/bytedance/seedance-2.6/cinematic-wide-shot.mp4"
      }
    }

**Portrait Video with MOV Output** — Vertical video for social media, encoded as mov for higher color fidelity
    
    
    const response = await env.AI.run(
      'bytedance/seedance-2.6',
      {
        prompt: 'Abstract ink drops spreading through water, vivid colors mixing in slow motion',
        aspect_ratio: '9:16',
        duration: 5,
        resolution: '720p',
        output_format: 'mov',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "bytedance/seedance-2.6",
      "input": {
        "prompt": "Abstract ink drops spreading through water, vivid colors mixing in slow motion",
        "aspect_ratio": "9:16",
        "duration": 5,
        "resolution": "720p",
        "output_format": "mov"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/bytedance/seedance-2.6/portrait-video-with-mov-output.mov"
      }
    }

## Parameters

prompt

`string`maxLength: 25000Text prompt describing the video to generate. Optional when at least one reference image, video, or audio clip is provided.

image

`string`First-frame reference image (HTTP(S) URL or base64 data URI) for image-to-video

last_frame_image

`string`Last-frame reference image (HTTP(S) URL or base64 data URI). Requires a first-frame image to also be given.

▶reference_images[]

`array`maxItems: 30Reference images (0-30, HTTP(S) URLs or base64 data URIs) to guide multimodal video generation, editing, or extension.

▶reference_videos[]

`array`maxItems: 10Reference videos (0-10, HTTP(S) URLs or base64 data URIs) for style/motion guidance, video editing, or video extension. Total duration of all reference videos must not exceed 30 seconds.

▶reference_audios[]

`array`maxItems: 10Reference audio clips (0-10, HTTP(S) URLs or base64 data:audio/... URIs). Total duration of all audio clips must not exceed 30 seconds.

▶duration

`one of`required

resolution

`string`requireddefault: 720penum: 720p, 1080p, 4kVideo resolution. 1080p and 4k output use 10-bit color depth with H.265 encoding.

aspect_ratio

`string`requireddefault: adaptiveenum: 16:9, 4:3, 1:1, 3:4, 9:16, 21:9, adaptiveVideo aspect ratio. "adaptive" automatically matches the aspect ratio of the provided reference image or video when applicable. First/last-frame generation always uses "adaptive"; any supplied value is overridden.

fps

`number`requireddefault: 24const: 24Frame rate (frames per second)

camera_fixed

`boolean`requireddefault: falseWhether to fix camera position. Not currently supported by the provider; has no effect.

generate_audio

`boolean`Whether to generate audio with the video

watermark

`boolean`requireddefault: falseWhether to add a watermark to the output video

seed

`integer`minimum: -9007199254740991maximum: 9007199254740991Random seed. Passing this does not error, but reproducibility is not guaranteed and is not documented by the provider.

output_format

`string`requireddefault: mp4enum: mp4, movOutput video container format. "mp4" offers the best compatibility and smaller file size; "mov" preserves higher color fidelity for professional post-production workflows at the cost of a larger file.

use_virtual_avatar

`boolean`requireddefault: falseRoute image reference inputs (image, reference_images, last_frame_image) through ByteDance's trusted virtual avatar asset library before generation. Intended for AI-generated/virtual character avatars that would otherwise be blocked by face or deepfake detection

video

`string`format: uriURL to the generated video

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/bytedance/seedance-2.6/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
