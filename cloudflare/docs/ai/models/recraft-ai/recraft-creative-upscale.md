---
url: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/
title: Recraft Creative Upscale (Recraft) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.648576+00:00
---

# Recraft Creative Upscale (Recraft) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)

# Recraft Creative Upscale

Image-to-Image • Recraft

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`recraft-ai/recraft-creative-upscale`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Recraft Creative Upscale increases the resolution of an image and regenerates fine detail, textures and faces, so low-resolution or soft images come back crisp and detailed.

Model Info|   
---|---  
More information| [link ↗](https://www.recraft.ai/docs/api-reference/tools/upscale)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)[Recraft ↗](https://www.recraft.ai/)| `recraft`| 

  * Per image: $0.25

  
  
## Usage
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-creative-upscale',
      {
        image:
          'https://mintcdn.com/recraft/oXUn6pSamjjesh6p/images/photorealism-exp1-1-1.png?fit=max&auto=format&n=oXUn6pSamjjesh6p&q=85&s=8ccc2857cfb0195dfe4f56817659c202',
        image_format: 'png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-creative-upscale",
      "input": {
        "image": "https://mintcdn.com/recraft/oXUn6pSamjjesh6p/images/photorealism-exp1-1-1.png?fit=max&auto=format&n=oXUn6pSamjjesh6p&q=85&s=8ccc2857cfb0195dfe4f56817659c202",
        "image_format": "png"
      }
    }'

![Restore Fine Detail in a Photo](https://examples.aig.cloudflare.com/recraft-ai/recraft-creative-upscale/restore-fine-detail-in-a-photo.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-creative-upscale/restore-fine-detail-in-a-photo.png"
      }
    }

## Examples

**Add Fine Detail to an Illustration** — Rebuilds textures and edges as it upscales a digital illustration.
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-creative-upscale',
      {
        image:
          'https://cdn.prod.website-files.com/655727fe69827d9a402de12c/679b82f54ef9617939df9d8e_motorcycle--going-fast.png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-creative-upscale",
      "input": {
        "image": "https://cdn.prod.website-files.com/655727fe69827d9a402de12c/679b82f54ef9617939df9d8e_motorcycle--going-fast.png"
      }
    }'

![Add Fine Detail to an Illustration](https://examples.aig.cloudflare.com/recraft-ai/recraft-creative-upscale/add-fine-detail-to-an-illustration.webp)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-creative-upscale/add-fine-detail-to-an-illustration.webp"
      }
    }

## Parameters

image

`string`requiredminLength: 1URL or data URL of the input image: PNG, JPG or WEBP, under 20 MB, up to 16 MP, sides 256 to 4096 px.

image_format

`string`enum: webp, pngOutput format: "webp" (lossless, the default) or "png".

image

`string`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-creative-upscale/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
