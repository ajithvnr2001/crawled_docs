---
url: https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/
title: FLUX1.1 [pro] (Black Forest Labs) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:41.284136+00:00
---

# FLUX1.1 [pro] (Black Forest Labs) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Black Forest Labs logo](https://examples.aig.cloudflare.com/provider-icons/black-forest-labs/brand-cab96c2ab01e195d.svg)![Black Forest Labs logo](https://examples.aig.cloudflare.com/provider-icons/black-forest-labs/brand-dark-7edcf11d64fc5132.svg)

# FLUX1.1 [pro]

Text-to-Image • Black Forest Labs

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`black-forest-labs/flux-1.1-pro`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party
  * Zero data retention



FLUX1.1 [pro] is Black Forest Labs' fast, reliable text-to-image model. It follows long, detailed prompts closely, renders legible text, and generates custom sizes up to 1440×1440.

Model Info|   
---|---  
Terms and License| [link ↗](https://blackforestlabs.ai/terms-of-service/)  
More information| [link ↗](https://docs.bfl.ml/api-reference/models/generate-an-image-with-flux11-\[pro\])  
Zero data retention| Yes  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/black-forest-labs/brand-cab96c2ab01e195d.svg)![](https://examples.aig.cloudflare.com/provider-icons/black-forest-labs/brand-dark-7edcf11d64fc5132.svg)[Black Forest Labs ↗](https://blackforestlabs.ai/)| `black-forest-labs`| 

  * Per image: $0.04

  
  
## Usage
    
    
    const response = await env.AI.run(
      'black-forest-labs/flux-1.1-pro',
      {
        prompt:
          'A cozy bookshop window at dusk. On the left, a stack of three cobalt-blue books; in the center, an orange tabby cat asleep on a red velvet cushion; on the right, a brass telescope on a wooden stand. A chalkboard sign in the window reads "OPEN UNTIL 9". Warm lamplight inside, rain streaks on the glass, photorealistic.',
        width: 1440,
        height: 960,
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "black-forest-labs/flux-1.1-pro",
      "input": {
        "prompt": "A cozy bookshop window at dusk. On the left, a stack of three cobalt-blue books; in the center, an orange tabby cat asleep on a red velvet cushion; on the right, a brass telescope on a wooden stand. A chalkboard sign in the window reads \"OPEN UNTIL 9\". Warm lamplight inside, rain streaks on the glass, photorealistic.",
        "width": 1440,
        "height": 960
      }
    }'

![Detailed Scene, Exact Layout](https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/detailed-scene-exact-layout.jpeg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/detailed-scene-exact-layout.jpeg"
      }
    }

## Examples

**Poster with Typography** — Portrait poster with a large title and a small caption rendered as written, saved as PNG.
    
    
    const response = await env.AI.run(
      'black-forest-labs/flux-1.1-pro',
      {
        prompt:
          'Minimalist travel poster for Kyoto: a vermilion torii gate at sunrise over still water, flat geometric shapes, a palette of cream, vermilion and indigo. A large serif title at the top reads "KYOTO" and a small caption at the bottom reads "Autumn 2026".',
        width: 832,
        height: 1440,
        output_format: 'png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "black-forest-labs/flux-1.1-pro",
      "input": {
        "prompt": "Minimalist travel poster for Kyoto: a vermilion torii gate at sunrise over still water, flat geometric shapes, a palette of cream, vermilion and indigo. A large serif title at the top reads \"KYOTO\" and a small caption at the bottom reads \"Autumn 2026\".",
        "width": 832,
        "height": 1440,
        "output_format": "png"
      }
    }'

![Poster with Typography](https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/poster-with-typography.png)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/poster-with-typography.png"
      }
    }

**Prompt Upsampling** — Turns a four-word prompt into a rich scene with prompt_upsampling; the seed makes it repeatable.
    
    
    const response = await env.AI.run(
      'black-forest-labs/flux-1.1-pro',
      { prompt: 'a lighthouse in a storm', prompt_upsampling: true, seed: 42 },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "black-forest-labs/flux-1.1-pro",
      "input": {
        "prompt": "a lighthouse in a storm",
        "prompt_upsampling": true,
        "seed": 42
      }
    }'

![Prompt Upsampling](https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/prompt-upsampling.jpeg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/black-forest-labs/flux-1.1-pro/prompt-upsampling.jpeg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1Text description of the image to generate.

image_prompt

`string`Optional reference image (Flux Redux) as an HTTPS URL, data URI or base64.

width

`integer`minimum: 256maximum: 1440multipleOf: 32Image width in pixels, 256-1440, a multiple of 32. Defaults to 1024.

height

`integer`minimum: 256maximum: 1440multipleOf: 32Image height in pixels, 256-1440, a multiple of 32. Defaults to 768.

prompt_upsampling

`boolean`Let the model rewrite the prompt for a more creative result. Defaults to false.

seed

`integer`minimum: -9007199254740991maximum: 9007199254740991Seed for reproducible results.

safety_tolerance

`integer`minimum: 0maximum: 6Moderation level, from 0 (strictest) to 6 (most permissive). Defaults to 2.

output_format

`string`enum: jpeg, png, webpOutput image format. Defaults to jpeg.

image

`string`format: uriURL of the generated image.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-1.1-pro/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
