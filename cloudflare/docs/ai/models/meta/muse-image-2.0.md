---
url: https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/
title: Muse Image 2 (Meta) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.063485+00:00
---

# Muse Image 2 (Meta) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)

# Muse Image 2

Text-to-Image • Meta

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`meta/muse-image-2.0`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party
  * Zero data retention



Muse Image 2 is Meta's most capable image model. It generates and edits images from text and up to 10 input images, with clean lettering and people and products that stay recognizable from one image to the next.

Model Info|   
---|---  
More information| [link ↗](https://dev.meta.ai/docs/muse-image)  
Zero data retention| Yes  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)[Meta ↗](https://ai.meta.com/)| `meta`| 

  * Per image: $0.01

  
  
## Usage
    
    
    const response = await env.AI.run(
      'meta/muse-image-2.0',
      {
        prompt: 'A retro travel poster of Lisbon at dusk, with the words "Lisboa" in bold serif type.',
        size: '1024x1536',
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-image-2.0",
      "input": {
        "prompt": "A retro travel poster of Lisbon at dusk, with the words \"Lisboa\" in bold serif type.",
        "size": "1024x1536",
        "safety_identifier": "user-1234"
      }
    }'

![Travel Poster](https://examples.aig.cloudflare.com/meta/muse-image-2.0/travel-poster.webp)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/meta/muse-image-2.0/travel-poster.webp",
        "images": [
          "https://examples.aig.cloudflare.com/meta/muse-image-2.0/travel-poster.webp"
        ]
      }
    }

## Examples

**Watercolor Edit** — Edit an input image while keeping the rest of it as it was.
    
    
    const response = await env.AI.run(
      'meta/muse-image-2.0',
      {
        images: ['https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg'],
        prompt: 'Turn @Image1 into a loose watercolor painting. Keep the composition unchanged.',
        safety_identifier: 'user-1234',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "meta/muse-image-2.0",
      "input": {
        "images": [
          "https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg"
        ],
        "prompt": "Turn @Image1 into a loose watercolor painting. Keep the composition unchanged.",
        "safety_identifier": "user-1234"
      }
    }'

![Watercolor Edit](https://examples.aig.cloudflare.com/meta/muse-image-2.0/watercolor-edit.webp)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/meta/muse-image-2.0/watercolor-edit.webp",
        "images": [
          "https://examples.aig.cloudflare.com/meta/muse-image-2.0/watercolor-edit.webp"
        ]
      }
    }

## Parameters

prompt

`string`requiredminLength: 1What to make or change. Name input images as @Image1, @Image2 and so on, in the order of `images`. Put any words that should appear in the image in quotes.

▶images[]

`array`minItems: 1maxItems: 10Up to 10 input images to edit or combine. Without them, the model generates.

▶size

`one of`

n

`integer`requireddefault: 1minimum: 1maximum: 10Number of images, 1 to 10.

output_format

`string`enum: webp, png, jpegDefaults to webp.

safety_identifier

`string`maxLength: 64A stable ID for the end user behind the request, such as a hashed user ID.

image

`string`The first generated image.

▶images[]

`array`minItems: 1Every generated image in provider order; the first is `image`.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/meta/muse-image-2.0/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
