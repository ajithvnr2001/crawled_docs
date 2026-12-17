---
url: https://developers.cloudflare.com/ai/models/quiverai/arrow-2/
title: Arrow 2 (quiverai) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.961048+00:00
---

# Arrow 2 (quiverai) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/quiverai/arrow-2/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



q

# Arrow 2

Text-to-Image • quiverai

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`quiverai/arrow-2`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Arrow 2 is QuiverAI's vector model. It writes clean, editable SVG code from a text prompt, optionally guided by up to 14 reference images, for icons, logos and illustrations.

Model Info|   
---|---  
More information| [link ↗](https://docs.quiver.ai/models)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Input| Cached input| Cache write| Output  
---|---|---|---|---|---  
quiverai| `quiverai`| $4.00| $0.40| $5.00| $20.00  
  
Token prices are in USD per 1M tokens.

## Usage
    
    
    const response = await env.AI.run(
      'quiverai/arrow-2',
      { prompt: 'a minimalist fox head app icon, orange and white' },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "quiverai/arrow-2",
      "input": {
        "prompt": "a minimalist fox head app icon, orange and white"
      }
    }'

![App Icon](https://examples.aig.cloudflare.com/quiverai/arrow-2/app-icon.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/quiverai/arrow-2/app-icon.svg"
      }
    }

## Examples

**Logo with Instructions** — Keep the subject and the style apart with `instructions`.
    
    
    const response = await env.AI.run(
      'quiverai/arrow-2',
      {
        prompt: 'a coffee shop logo with a steaming cup',
        instructions: 'two colors only, thick strokes, no gradients',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "quiverai/arrow-2",
      "input": {
        "prompt": "a coffee shop logo with a steaming cup",
        "instructions": "two colors only, thick strokes, no gradients"
      }
    }'

![Logo with Instructions](https://examples.aig.cloudflare.com/quiverai/arrow-2/logo-with-instructions.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/quiverai/arrow-2/logo-with-instructions.svg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1What the SVG should show.

instructions

`string`Style guidance, kept separate from the subject in `prompt`.

▶references[]

`array`maxItems: 14Up to 14 reference images, as public http(s) URLs or base64 data URIs.

reasoning_effort

`string`enum: low, medium, high, xhighHow much the model reasons before drawing.

max_output_tokens

`integer`minimum: 1maximum: 65536Upper bound on output tokens, including reasoning.

temperature

`number`minimum: 0maximum: 2Sampling temperature.

top_p

`number`exclusiveMinimum: 0maximum: 1Nucleus sampling probability mass.

presence_penalty

`number`minimum: -2maximum: 2Penalizes tokens that have already appeared.

image

`string`URL of the generated SVG.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
