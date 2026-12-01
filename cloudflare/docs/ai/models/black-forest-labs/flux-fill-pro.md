---
url: https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/
title: FLUX.1 Fill [pro] (Black Forest Labs) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:36.445427+00:00
---

# FLUX.1 Fill [pro] (Black Forest Labs) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Black Forest Labs logo](https://developers.cloudflare.com/_astro/blackforestlabs.Ccs-Y4-D.svg)

# FLUX.1 Fill [pro]

Image-to-Image • Black Forest Labs

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`black-forest-labs/flux-fill-pro`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



FLUX.1 Fill [pro] is Black Forest Labs' professional inpainting and outpainting model. It repaints only the masked part of an image from a text prompt, blending seamlessly with the rest, and can also fill transparent areas or extend an image past its borders.

Model Info|   
---|---  
Terms and License| [link ↗](https://blackforestlabs.ai/terms-of-service/)  
More information| [link ↗](https://docs.bfl.ml/api-reference/models/inpaint-an-image-with-flux1-fill-\[pro\]-using-an-input-image-and-mask)  
Pricing| 

  * Per image$0.05

  
  
## Usage
    
    
    const response = await env.AI.run(
      'black-forest-labs/flux-fill-pro',
      {
        prompt: 'A movie poster with the title "FLUX PILL" in bold yellow letters',
        image:
          'https://replicate.delivery/pbxt/M0gpKVE9wmEtOQFNDOpwz1uGs0u6nK2NcE85IihwlN0ZEnMF/kill-bill-poster.jpg',
        mask: 'https://replicate.delivery/pbxt/M0gpLCYdCLbnhcz95Poy66q30XW9VSCN65DoDQ8IzdzlQonw/kill-bill-mask.png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "black-forest-labs/flux-fill-pro",
      "input": {
        "prompt": "A movie poster with the title \"FLUX PILL\" in bold yellow letters",
        "image": "https://replicate.delivery/pbxt/M0gpKVE9wmEtOQFNDOpwz1uGs0u6nK2NcE85IihwlN0ZEnMF/kill-bill-poster.jpg",
        "mask": "https://replicate.delivery/pbxt/M0gpLCYdCLbnhcz95Poy66q30XW9VSCN65DoDQ8IzdzlQonw/kill-bill-mask.png"
      }
    }'

![Replace Text on a Poster](https://examples.aig.cloudflare.com/black-forest-labs/flux-fill-pro/replace-text-on-a-poster.jpeg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/black-forest-labs/flux-fill-pro/replace-text-on-a-poster.jpeg"
      }
    }

## Examples

**Swap an Outfit** — Changes only the masked jacket; the face, pose and background stay the same. Image and mask from Black Forest Labs' official examples.
    
    
    const response = await env.AI.run(
      'black-forest-labs/flux-fill-pro',
      {
        prompt: 'a man in a tailored olive-green wool jacket',
        image:
          'https://replicate.delivery/pbxt/M2FNCc6Z6QPv8ERLIcPubmmxAFp9HnpsWi0CtK9o3ZDzchgb/Screenshot%202024-11-25%20at%201.10.30%E2%80%AFPM.png',
        mask: 'https://replicate.delivery/pbxt/M2FNClMAvaaRYCtWf3VP3Ikiv9U2jGemLQUiU8Hq3EHrk7Mn/denim-mask.png',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "black-forest-labs/flux-fill-pro",
      "input": {
        "prompt": "a man in a tailored olive-green wool jacket",
        "image": "https://replicate.delivery/pbxt/M2FNCc6Z6QPv8ERLIcPubmmxAFp9HnpsWi0CtK9o3ZDzchgb/Screenshot%202024-11-25%20at%201.10.30%E2%80%AFPM.png",
        "mask": "https://replicate.delivery/pbxt/M2FNClMAvaaRYCtWf3VP3Ikiv9U2jGemLQUiU8Hq3EHrk7Mn/denim-mask.png"
      }
    }'

![Swap an Outfit](https://examples.aig.cloudflare.com/black-forest-labs/flux-fill-pro/swap-an-outfit.jpeg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/black-forest-labs/flux-fill-pro/swap-an-outfit.jpeg"
      }
    }

## Parameters

image

`string`requiredminLength: 1Image to edit, as an HTTPS URL, data URI or base64. Transparent areas are filled when no mask is sent.

mask

`string`Black-and-white mask the same size as the image: white areas are repainted, black areas are kept.

prompt

`string`What to paint into the masked area.

steps

`integer`minimum: 15maximum: 50Number of generation steps, 15-50. Defaults to 50.

guidance

`number`minimum: 1.5maximum: 100How strongly to follow the prompt, 1.5-100. Defaults to 60.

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

Input[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-fill-pro/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
