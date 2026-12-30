---
url: https://developers.cloudflare.com/ai/models/minimax/hailuo-02/
title: MiniMax Hailuo 02 (MiniMax) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-30T09:06:22.192436+00:00
---

# MiniMax Hailuo 02 (MiniMax) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/minimax/hailuo-02/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![MiniMax logo](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-93fa673a0daeb78f.svg)![MiniMax logo](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-dark-7dcda19bc9b6dae8.svg)

# MiniMax Hailuo 02

Text-to-Video • MiniMax

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`minimax/hailuo-02`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

  * Third-party



MiniMax Hailuo 02 generates native 1080P video with realistic physics and precise instruction following. It supports text-to-video, image-to-video, and first-and-last-frame video, plus in-prompt camera commands such as [Pan left] or [Push in].

Model Info|   
---|---  
Terms and License| [link ↗](https://hailuoai.com/terms)  
More information| [link ↗](https://platform.minimax.io/docs/api-reference/video-generation-i2v)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-93fa673a0daeb78f.svg)![](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-dark-7dcda19bc9b6dae8.svg)[MiniMax ↗](https://www.minimaxi.com/)| `minimax`| 

  * Default (per second): $0.047
  * 6s @1080p: $0.49
  * 10s @512p: $0.15
  * 6s @512p: $0.10
  * 10s @768p: $0.56
  * 6s @768p: $0.28

  
  
## Usage
    
    
    const response = await env.AI.run(
      'minimax/hailuo-02',
      {
        prompt:
          'An Olympic gymnast performs a full twisting backflip on a balance beam in a sunlit arena, chalk dust bursting from her hands as she sticks the landing, the beam flexing under her weight [Tracking shot]',
        duration: 6,
        resolution: '768P',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "minimax/hailuo-02",
      "input": {
        "prompt": "An Olympic gymnast performs a full twisting backflip on a balance beam in a sunlit arena, chalk dust bursting from her hands as she sticks the landing, the beam flexing under her weight [Tracking shot]",
        "duration": 6,
        "resolution": "768P"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/extreme-physics.mp4",
        "task_id": "464387783565642",
        "status": "Success"
      }
    }

## Examples

**Native 1080P** — Native 1080P text-to-video with fluid dynamics and a slow camera push.
    
    
    const response = await env.AI.run(
      'minimax/hailuo-02',
      {
        prompt:
          'Macro shot of a crystal glass tipping over on a dark walnut table, red wine splashing out in slow motion, droplets catching the warm candlelight as the liquid spreads across the wood [Push in]',
        duration: 6,
        resolution: '1080P',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "minimax/hailuo-02",
      "input": {
        "prompt": "Macro shot of a crystal glass tipping over on a dark walnut table, red wine splashing out in slow motion, droplets catching the warm candlelight as the liquid spreads across the wood [Push in]",
        "duration": 6,
        "resolution": "1080P"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/native-1080p.mp4",
        "task_id": "464388429955266",
        "status": "Success"
      }
    }

**First and Last Frame** — Give the first and the last frame, and Hailuo 02 animates the journey between them. Unique to Hailuo 02.
    
    
    const response = await env.AI.run(
      'minimax/hailuo-02',
      {
        prompt: 'A little girl grows up into a young woman, in one continuous shot',
        first_frame_image:
          'https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg',
        last_frame_image: 'https://filecdn.minimax.chat/public/97b7cd08-764e-4b8b-a7bf-87a0bd898575.jpeg',
        duration: 6,
        resolution: '768P',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "minimax/hailuo-02",
      "input": {
        "prompt": "A little girl grows up into a young woman, in one continuous shot",
        "first_frame_image": "https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg",
        "last_frame_image": "https://filecdn.minimax.chat/public/97b7cd08-764e-4b8b-a7bf-87a0bd898575.jpeg",
        "duration": 6,
        "resolution": "768P"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/first-and-last-frame.mp4",
        "task_id": "464386183463227",
        "status": "Success"
      }
    }

**Budget Image-to-Video** — Image-to-video at 512P, Hailuo 02's lowest-cost tier, with a full 10 seconds of motion.
    
    
    const response = await env.AI.run(
      'minimax/hailuo-02',
      {
        prompt:
          'The mouse scurries toward the camera, whiskers twitching, then stops, blinks and smiles [Push in]',
        first_frame_image:
          'https://cdn.hailuoai.com/prod/2024-09-18-16/user/multi_chat_file/9c0b5c14-ee88-4a5b-b503-4f626f018639.jpeg',
        duration: 10,
        resolution: '512P',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "minimax/hailuo-02",
      "input": {
        "prompt": "The mouse scurries toward the camera, whiskers twitching, then stops, blinks and smiles [Push in]",
        "first_frame_image": "https://cdn.hailuoai.com/prod/2024-09-18-16/user/multi_chat_file/9c0b5c14-ee88-4a5b-b503-4f626f018639.jpeg",
        "duration": 10,
        "resolution": "512P"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/budget-image-to-video.mp4",
        "task_id": "464388636573919",
        "status": "Success"
      }
    }

## Parameters

prompt

`string`maxLength: 2000

first_frame_image

`string`

last_frame_image

`string`

prompt_optimizer

`boolean`requireddefault: true

fast_pretreatment

`boolean`

▶duration

`one of`required

resolution

`string`requireddefault: 768Penum: 512P, 768P, 1080P

video

`string`format: uri

task_id

`string`

status

`string`enum: Preparing, Queueing, Processing, Success, Fail

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
