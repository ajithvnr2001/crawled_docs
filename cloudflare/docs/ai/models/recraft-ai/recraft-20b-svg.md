---
url: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/
title: Recraft 20B SVG (Recraft) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.514011+00:00
---

# Recraft 20B SVG (Recraft) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)

# Recraft 20B SVG

Text-to-Image • Recraft

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`recraft-ai/recraft-20b-svg`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Recraft 20B SVG (Recraft V2) is Recraft's lowest-cost text-to-vector model. It generates SVG icons, pictograms and minimal flat illustrations in 21 curated vector and icon styles. It does not render text reliably; use Recraft V3 SVG for images with words.

Model Info|   
---|---  
More information| [link ↗](https://www.recraft.ai/docs/api-reference/models/recraft-v2)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)[Recraft ↗](https://www.recraft.ai/)| `recraft`| 

  * Per image: $0.044

  
  
## Usage
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-20b-svg',
      { prompt: 'settings gear icon', style: 'Icon' },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-20b-svg",
      "input": {
        "prompt": "settings gear icon",
        "style": "Icon"
      }
    }'

![App Icon](https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/app-icon.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/app-icon.svg"
      }
    }

## Examples

**Icon Set in Brand Colors** — Generate matching icons for a set by keeping the style and color fixed.
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-20b-svg',
      {
        prompt: 'shopping cart icon',
        style: 'Colored outline',
        controls: { colors: [{ rgb: [255, 102, 0] }] },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-20b-svg",
      "input": {
        "prompt": "shopping cart icon",
        "style": "Colored outline",
        "controls": {
          "colors": [
            {
              "rgb": [
                255,
                102,
                0
              ]
            }
          ]
        }
      }
    }'

![Icon Set in Brand Colors](https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/icon-set-in-brand-colors.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/icon-set-in-brand-colors.svg"
      }
    }

**Flat Spot Illustration** — A minimal flat illustration for an empty state or landing page.
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-20b-svg',
      { prompt: 'a person watering plants on a small city balcony', style: 'Flat 2.0', size: '4:3' },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-20b-svg",
      "input": {
        "prompt": "a person watering plants on a small city balcony",
        "style": "Flat 2.0",
        "size": "4:3"
      }
    }'

![Flat Spot Illustration](https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/flat-spot-illustration.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-20b-svg/flat-spot-illustration.svg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1maxLength: 1000What to generate. Up to 1,000 characters.

negative_prompt

`string`maxLength: 1000What the image must not contain.

style

`string`enum: Vector art, Line art, Linocut, Cartoon, Flat 2.0, Color blobs, Vector Kawaii, Doodle Line art, Seamless Vector, Engraving, Icon, Outline, Pictogram, Colored outline, Doodle, Colored shape, Gradient outline, Offset doodle, Gradient shape, Broken line, Offset fillA Recraft V2 Vector curated style. Defaults to "Vector art".

size

`string`pattern: ^(\d+:\d+|\d+x\d+)$Aspect ratio (e.g. "1:1", "16:9") or exact size (e.g. "1024x1024"). Picked from the prompt when omitted.

random_seed

`integer`minimum: 0maximum: 9007199254740991Seed for reproducible results.

▶controls{}

`object`

image

`string`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-20b-svg/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
