---
url: https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/
title: P-Image-Ideogram (Pruna AI) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-30T09:06:22.331086+00:00
---

# P-Image-Ideogram (Pruna AI) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg)

# P-Image-Ideogram

Text-to-Image • Pruna AI

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`pruna/p-image-ideogram`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

  * Third-party



P-Image-Ideogram is a text-to-image model from Pruna with strong typography and prompt understanding, well suited to posters, logos and layouts with rendered text. A thinking level trades speed for quality, at 1K or 2K resolution.

Model Info|   
---|---  
More information| [link ↗](https://docs.api.pruna.ai/guides/models/p-image-ideogram)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg)[Pruna AI ↗](https://www.pruna.ai/)| `pruna`| 

  * Per provider unit: $0.0005

  
  
## Usage
    
    
    const response = await env.AI.run(
      'pruna/p-image-ideogram',
      {
        prompt:
          'A bold modern conference poster in a clean Swiss layout. Headline "BUILD AT THE EDGE", subheading "Developer Week · March 12–14", footer "Register at example.com". Orange and black geometric shapes on an off-white background.',
        image_size: '2K',
        aspect_ratio: '3:4',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "pruna/p-image-ideogram",
      "input": {
        "prompt": "A bold modern conference poster in a clean Swiss layout. Headline \"BUILD AT THE EDGE\", subheading \"Developer Week · March 12–14\", footer \"Register at example.com\". Orange and black geometric shapes on an off-white background.",
        "image_size": "2K",
        "aspect_ratio": "3:4"
      }
    }'

![Event Poster with Exact Text](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/event-poster-with-exact-text.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/event-poster-with-exact-text.jpg"
      }
    }

## Examples

**Logo with Tagline** — Brand mark and tagline at a custom 16:9 size, medium thinking.
    
    
    const response = await env.AI.run(
      'pruna/p-image-ideogram',
      {
        prompt:
          'A minimalist logo for a coffee roaster called "Northbound Coffee" with a compass-needle mark and the tagline "Roasted in small batches", flat vector style, dark green on a cream background',
        thinking: 'medium',
        aspect_ratio: 'custom',
        width: 1600,
        height: 900,
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "pruna/p-image-ideogram",
      "input": {
        "prompt": "A minimalist logo for a coffee roaster called \"Northbound Coffee\" with a compass-needle mark and the tagline \"Roasted in small batches\", flat vector style, dark green on a cream background",
        "thinking": "medium",
        "aspect_ratio": "custom",
        "width": 1600,
        "height": 900
      }
    }'

![Logo with Tagline](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/logo-with-tagline.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/logo-with-tagline.jpg"
      }
    }

**Fast Draft** — The fastest, cheapest thinking level for quick drafts.
    
    
    const response = await env.AI.run(
      'pruna/p-image-ideogram',
      {
        prompt:
          'A yellow sticky note on a laptop lid that says "Ship it Friday" in handwritten black marker',
        thinking: 'very low',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "pruna/p-image-ideogram",
      "input": {
        "prompt": "A yellow sticky note on a laptop lid that says \"Ship it Friday\" in handwritten black marker",
        "thinking": "very low"
      }
    }'

![Fast Draft](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/fast-draft.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/fast-draft.jpg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1Short text prompt describing the image to generate.

thinking

`string`enum: very low, low, medium, high, very highReasoning effort: higher levels are slower and cost more. Defaults to "high".

image_size

`string`enum: 1K, 2KOutput resolution budget. Defaults to "1K". Ignored for custom dimensions.

aspect_ratio

`string`enum: 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, customAspect ratio of the image. Use "custom" with width and height. Defaults to "1:1".

width

`integer`minimum: 256maximum: 2560Width in pixels for aspect_ratio "custom" (up to 2560).

height

`integer`minimum: 256maximum: 2560Height in pixels for aspect_ratio "custom" (up to 2560).

prompt_upsampling

`boolean`Enhance the prompt before generation. Defaults to true.

seed

`integer`minimum: -9007199254740991maximum: 9007199254740991Random seed for reproducible generation.

output_format

`string`enum: jpg, png, webpOutput format. Defaults to jpg.

output_quality

`integer`minimum: 0maximum: 100Output quality from 0 to 100; ignored for png. Defaults to 80.

enable_safety_filter

`boolean`Also block hate, harassment, threats, illicit content and graphic violence. Defaults to false.

enable_copyright_filter

`boolean`Reject prompts that ask for a copyrighted character, a trademark or logo, or a real person's likeness. Defaults to false.

image

`string`format: uriPresigned URL for the generated image.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
