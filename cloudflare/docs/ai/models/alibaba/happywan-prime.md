---
url: https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/
title: HappyWan Prime (Alibaba) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:11.976509+00:00
---

# HappyWan Prime (Alibaba) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Alibaba logo](https://examples.aig.cloudflare.com/provider-icons/alibaba/brand-51a7c683e16a7f0f.svg)![Alibaba logo](https://examples.aig.cloudflare.com/provider-icons/alibaba/brand-dark-394de5dee134b075.svg)

# HappyWan Prime

Text-to-Video • Alibaba

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`alibaba/happywan-prime`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Alibaba's HappyWan Prime text-to-video model, the higher-quality tier of HappyWan. Generates videos from text prompts of up to 25,000 characters, in an adaptive or a 21:9, 16:9, 9:16, 1:1, 4:3 or 3:4 aspect ratio, 480P, 720P or 1080P resolution, and 2 to 45 seconds of video.

Model Info|   
---|---  
Terms and License| [link ↗](https://www.alibabacloud.com/help/en/legal)  
More information| [link ↗](https://www.alibabacloud.com/help/en/model-studio/models)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/alibaba/brand-51a7c683e16a7f0f.svg)![](https://examples.aig.cloudflare.com/provider-icons/alibaba/brand-dark-394de5dee134b075.svg)[Alibaba ↗](https://www.alibabacloud.com/en/solutions/generative-ai)| `alibaba`| 

  * Default (per second): $0.28
  * @1080p (per second): $0.28
  * @480p (per second): $0.068
  * @720p (per second): $0.14

  
  
## Usage
    
    
    const response = await env.AI.run(
      'alibaba/happywan-prime',
      {
        prompt:
          'A kitten running across a rooftop under the moonlight, city neon lights flickering in the distance, cinematic quality, smooth camera movement.',
        resolution: '480P',
        ratio: '16:9',
        duration: 5,
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "alibaba/happywan-prime",
      "input": {
        "prompt": "A kitten running across a rooftop under the moonlight, city neon lights flickering in the distance, cinematic quality, smooth camera movement.",
        "resolution": "480P",
        "ratio": "16:9",
        "duration": 5
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/alibaba/happywan-prime/adaptive-480p-text-to-video.mp4"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1maxLength: 25000

resolution

`string`enum: 480P, 720P, 1080P

ratio

`string`enum: adaptive, 21:9, 16:9, 9:16, 1:1, 4:3, 3:4

duration

`integer`minimum: 2maximum: 45

video

`string`format: uri

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/alibaba/happywan-prime/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
