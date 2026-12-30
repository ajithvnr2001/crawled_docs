---
url: https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/
title: Muse Video 2 (Meta) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-30T09:06:22.407877+00:00
---

# Muse Video 2 (Meta) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)

# Muse Video 2

Text-to-Video • Meta

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`meta/muse-video-2.0`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

  * Third-party



Muse Video 2 is Meta's video model. It generates 4 to 30 second clips with synchronized dialogue and sound from a text prompt, reference images and voice or music clips, keeping characters consistent from one shot to the next.

Model Info|   
---|---  
More information| [link ↗](https://dev.meta.ai/docs/muse-video)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)[Meta ↗](https://ai.meta.com/)| `meta`| 

  * Default (per second): $0.08

  
  
## Usage
    
    
    const response = await env.AI.run(
      'meta/muse-video-2.0',
      {
        duration: 4,
        prompt: 'Night, a roadside diner. A trucker slams his plate down: "I said no onions."',
        ratio: '16:9',
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-video-2.0",
      "input": {
        "duration": 4,
        "prompt": "Night, a roadside diner. A trucker slams his plate down: \"I said no onions.\"",
        "ratio": "16:9",
        "safety_identifier": "user-1234"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/diner-dialogue.mp4"
      }
    }

## Examples

**Fern After Rain** — A vertical close-up with shallow depth of field and natural sound.
    
    
    const response = await env.AI.run(
      'meta/muse-video-2.0',
      {
        duration: 4,
        prompt:
          'Vertical macro shot of a raindrop rolling down a fern frond. The camera follows the droplet as it falls into a small puddle, sending ripples through the reflection. Quiet rainfall, no music.',
        ratio: '9:16',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-video-2.0",
      "input": {
        "duration": 4,
        "prompt": "Vertical macro shot of a raindrop rolling down a fern frond. The camera follows the droplet as it falls into a small puddle, sending ripples through the reflection. Quiet rainfall, no music.",
        "ratio": "9:16"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/fern-after-rain.mp4"
      }
    }

**Paper Garden** — A square stop-motion clip with synchronized paper sound effects.
    
    
    const response = await env.AI.run(
      'meta/muse-video-2.0',
      {
        duration: 4,
        prompt:
          'Overhead stop-motion shot on a pale blue tabletop. Bright paper petals slide into place around a yellow center, forming a flower. A tiny paper bee lands on the flower at the end. Soft paper rustles, no dialogue.',
        ratio: '1:1',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-video-2.0",
      "input": {
        "duration": 4,
        "prompt": "Overhead stop-motion shot on a pale blue tabletop. Bright paper petals slide into place around a yellow center, forming a flower. A tiny paper bee lands on the flower at the end. Soft paper rustles, no dialogue.",
        "ratio": "1:1"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/paper-garden.mp4"
      }
    }

**Lighthouse at Dawn** — A landscape shot that reveals depth through a slow camera move.
    
    
    const response = await env.AI.run(
      'meta/muse-video-2.0',
      {
        duration: 6,
        prompt:
          'The camera glides sideways past dark beach grass at dawn, revealing a lighthouse on a rocky headland. Mist drifts across the rocks as foam curls at their base. Distant waves and wind, no music or dialogue.',
        ratio: '16:9',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-video-2.0",
      "input": {
        "duration": 6,
        "prompt": "The camera glides sideways past dark beach grass at dawn, revealing a lighthouse on a rocky headland. Mist drifts across the rocks as foam curls at their base. Distant waves and wind, no music or dialogue.",
        "ratio": "16:9"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/lighthouse-at-dawn.mp4"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1maxLength: 32000What happens in the clip: who, where, what happens, and the camera. Put dialogue in quotes with the speaker. Name references as @Image1 and @Audio1, counting from 1 in the order of each list.

duration

`integer`requireddefault: 10minimum: 4maximum: 30Clip length in whole seconds, 4 to 30.

ratio

`string`requireddefault: 16:9enum: 16:9, 9:16, 4:3, 3:4, 1:1, 21:9Aspect ratio. At 720p, 16:9 is 1280x720 and 9:16 is 720x1280.

resolution

`string`enum: 720pOutput resolution. Only 720p.

▶reference_images[]

`array`maxItems: 20Up to 20 images for faces, products, places, a style or the first frame.

▶reference_audios[]

`array`maxItems: 5Up to 5 voice or music clips (MP3, WAV, OGG, FLAC or M4A).

safety_identifier

`string`maxLength: 64A stable ID for the end user behind the request, such as a hashed user ID.

video

`string`URL of the generated MP4 video, with its audio track.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
