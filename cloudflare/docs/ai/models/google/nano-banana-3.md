---
url: https://developers.cloudflare.com/ai/models/google/nano-banana-3/
title: Nano Banana 3 (Google) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.109186+00:00
---

# Nano Banana 3 (Google) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/google/nano-banana-3/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg)

# Nano Banana 3

Text-to-Image • Google

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`google/nano-banana-3`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Google's Nano Banana 3 image generation and editing model, the successor to Nano Banana 2.1. Combine up to 14 reference images, edit with plain-language instructions, render legible text, ground images in live Google Search results, generate transparent PNGs, choose how much the model thinks, and output up to 8K.

Model Info|   
---|---  
Context Window[ ↗](https://developers.cloudflare.com/workers-ai/platform/glossary/)| 131,072 tokens  
Terms and License| [link ↗](https://ai.google.dev/gemini-api/terms)  
More information| [link ↗](https://ai.google.dev/gemini-api/docs/models/gemini-nano-banana-3)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg)[Google ↗](https://ai.google/)| `google-vertex-ai`| 

  * Input image: $1.50 per 1M tokens
  * Input text: $1.50 per 1M tokens
  * Output image: $30.00 per 1M tokens
  * Reasoning: $7.50 per 1M tokens
  * Output text: $7.50 per 1M tokens

  
  
## Usage
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          "A clean 4K infographic titled 'How a Request Flows Through AI Gateway' with five numbered steps in a left-to-right row: 1 Request, 2 Cache check, 3 Route to model, 4 Log and bill, 5 Response. Flat vector icons, white background, orange accents, every word spelled exactly as written",
        aspect_ratio: '16:9',
        resolution: '4K',
        output_format: 'png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "A clean 4K infographic titled '\''How a Request Flows Through AI Gateway'\'' with five numbered steps in a left-to-right row: 1 Request, 2 Cache check, 3 Route to model, 4 Log and bill, 5 Response. Flat vector icons, white background, orange accents, every word spelled exactly as written",
        "aspect_ratio": "16:9",
        "resolution": "4K",
        "output_format": "png"
      }
    }'

![Legible Infographic](https://examples.aig.cloudflare.com/google/nano-banana-3/legible-infographic.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/legible-infographic.png"
      }
    }

## Examples

**Targeted Edit** — Change one detail of a photo and leave the rest untouched
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          "Change only the tablecloth to a blue gingham pattern and add a small chalkboard sign that reads 'Fresh today'. Keep the scones, plate, lighting and framing exactly the same",
        image_input: ['https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg'],
        aspect_ratio: 'match_input_image',
        output_format: 'png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "Change only the tablecloth to a blue gingham pattern and add a small chalkboard sign that reads '\''Fresh today'\''. Keep the scones, plate, lighting and framing exactly the same",
        "image_input": [
          "https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg"
        ],
        "aspect_ratio": "match_input_image",
        "output_format": "png"
      }
    }'

![Targeted Edit](https://examples.aig.cloudflare.com/google/nano-banana-3/targeted-edit.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/targeted-edit.png"
      }
    }

**Multi-Image Composition** — Combine subjects from several reference images into one consistent scene
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          "Seat the cat from the second image at a cozy cafe table beside the plate of scones from the first image. Keep the cat's fur pattern and the scones exactly as shown, with warm morning window light",
        image_input: [
          'https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg',
          'https://storage.googleapis.com/cloud-samples-data/generative-ai/image/320px-Felis_catus-cat_on_snow.jpg',
        ],
        aspect_ratio: '4:3',
        output_format: 'jpg',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "Seat the cat from the second image at a cozy cafe table beside the plate of scones from the first image. Keep the cat'\''s fur pattern and the scones exactly as shown, with warm morning window light",
        "image_input": [
          "https://storage.googleapis.com/cloud-samples-data/generative-ai/image/scones.jpg",
          "https://storage.googleapis.com/cloud-samples-data/generative-ai/image/320px-Felis_catus-cat_on_snow.jpg"
        ],
        "aspect_ratio": "4:3",
        "output_format": "jpg"
      }
    }'

![Multi-Image Composition](https://examples.aig.cloudflare.com/google/nano-banana-3/multi-image-composition.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/multi-image-composition.jpg"
      }
    }

**Search-Grounded Forecast** — Ground an image in live Google Search results
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          "A mobile weather card showing this week's real forecast for Lisbon, with each day's name, high and low in Celsius, and a simple weather icon per day",
        aspect_ratio: '9:16',
        google_search: true,
        output_format: 'png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "A mobile weather card showing this week'\''s real forecast for Lisbon, with each day'\''s name, high and low in Celsius, and a simple weather icon per day",
        "aspect_ratio": "9:16",
        "google_search": true,
        "output_format": "png"
      }
    }'

![Search-Grounded Forecast](https://examples.aig.cloudflare.com/google/nano-banana-3/search-grounded-forecast.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/search-grounded-forecast.png"
      }
    }

**Wide Hero Banner** — Design a wide website banner with a crisp headline
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          "A website hero banner with the headline 'Ship AI apps faster' in bold sans-serif on the left and an abstract orange-to-purple network illustration on the right",
        aspect_ratio: '4:1',
        resolution: '2K',
        output_format: 'jpg',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "A website hero banner with the headline '\''Ship AI apps faster'\'' in bold sans-serif on the left and an abstract orange-to-purple network illustration on the right",
        "aspect_ratio": "4:1",
        "resolution": "2K",
        "output_format": "jpg"
      }
    }'

![Wide Hero Banner](https://examples.aig.cloudflare.com/google/nano-banana-3/wide-hero-banner.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/wide-hero-banner.jpg"
      }
    }

**Transparent Mascot** — Generate a ready-to-use asset on a transparent background
    
    
    const response = await env.AI.run(
      'google/nano-banana-3',
      {
        prompt:
          'A glossy 3D orange cloud mascot with a friendly smile, waving one hand, crisp silhouette edges, no outline, no glow and no drop shadow',
        aspect_ratio: '1:1',
        resolution: '2K',
        background: 'transparent',
        output_format: 'png',
        thinking_level: 'high',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "google/nano-banana-3",
      "input": {
        "prompt": "A glossy 3D orange cloud mascot with a friendly smile, waving one hand, crisp silhouette edges, no outline, no glow and no drop shadow",
        "aspect_ratio": "1:1",
        "resolution": "2K",
        "background": "transparent",
        "output_format": "png",
        "thinking_level": "high"
      }
    }'

![Transparent Mascot](https://examples.aig.cloudflare.com/google/nano-banana-3/transparent-mascot.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/google/nano-banana-3/transparent-mascot.png"
      }
    }

## Parameters

prompt

`string`required

▶image_input[]

`array`maxItems: 14

aspect_ratio

`string`enum: match_input_image, 1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:4, 1:8, 4:1, 8:1

output_format

`string`enum: jpg, png

resolution

`string`enum: 1K, 2K, 4K, 8K

google_search

`boolean`

image_search

`boolean`

background

`string`enum: auto, transparent, opaque

thinking_level

`string`enum: medium, high

image

`string`format: uri

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/google/nano-banana-3/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/google/nano-banana-3/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/google/nano-banana-3/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/google/nano-banana-3/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
