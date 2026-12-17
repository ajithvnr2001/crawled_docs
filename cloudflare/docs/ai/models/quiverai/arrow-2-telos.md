---
url: https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/
title: Arrow 2 Telos (quiverai) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.806448+00:00
---

# Arrow 2 Telos (quiverai) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



q

# Arrow 2 Telos

Text-to-Image • quiverai

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`quiverai/arrow-2-telos`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Arrow 2 Telos is QuiverAI's highest-quality vector model. It reasons longer to produce detailed, editable SVG from a text prompt and up to 14 reference images. It does not accept sampling controls.

Model Info|   
---|---  
More information| [link ↗](https://docs.quiver.ai/models)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Input| Cached input| Cache write| Output  
---|---|---|---|---|---  
quiverai| `quiverai`| $6.00| $0.60| $7.50| $30.00  
  
Token prices are in USD per 1M tokens.

## Usage
    
    
    const response = await env.AI.run(
      'quiverai/arrow-2-telos',
      {
        prompt: 'an isometric illustration of a tiny greenhouse full of plants',
        instructions: 'soft pastel palette, clean outlines, no text',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "quiverai/arrow-2-telos",
      "input": {
        "prompt": "an isometric illustration of a tiny greenhouse full of plants",
        "instructions": "soft pastel palette, clean outlines, no text"
      }
    }'

![Detailed Illustration](https://examples.aig.cloudflare.com/quiverai/arrow-2-telos/detailed-illustration.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/quiverai/arrow-2-telos/detailed-illustration.svg"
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

image

`string`URL of the generated SVG.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/quiverai/arrow-2-telos/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
