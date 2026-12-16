---
url: https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/
title: Kling 4.5 Preview (Kling) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:19.088098+00:00
---

# Kling 4.5 Preview (Kling) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Kling logo](https://examples.aig.cloudflare.com/provider-icons/kling/brand-06da8bf1b29bd7cf.svg)![Kling logo](https://examples.aig.cloudflare.com/provider-icons/kling/brand-dark-431151f95a678afc.svg)

# Kling 4.5 Preview

Text-to-Video • Kling

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`klingai/kling-v4-5-preview`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Kling 4.5 Preview is Kling AI's next-generation video model, generating 3 to 45 seconds of 480p or 1080p video from text prompts up to 26,000 characters.

Model Info|   
---|---  
Terms and License| [link ↗](https://klingai.com/terms)  
More information| [link ↗](https://klingai.com/)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/kling/brand-06da8bf1b29bd7cf.svg)![](https://examples.aig.cloudflare.com/provider-icons/kling/brand-dark-431151f95a678afc.svg)[Kling ↗](https://klingai.com/)| `klingai`| 

  * Default (per second): $0.197
  * @1080p (per second): $0.197
  * @480p (per second): $0.049

  
  
## Usage
    
    
    const response = await env.AI.run(
      'klingai/kling-v4-5-preview',
      {
        aspect_ratio: '16:9',
        duration: 3,
        prompt:
          'A paper boat drifts down a narrow, rain-soaked Tokyo alley at night. Neon signs in pink and teal reflect in the puddles and ripple as raindrops fall. The camera tracks low alongside the boat, close to the water. Cinematic, photorealistic, shallow depth of field.',
        resolution: '480p',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "klingai/kling-v4-5-preview",
      "input": {
        "aspect_ratio": "16:9",
        "duration": 3,
        "prompt": "A paper boat drifts down a narrow, rain-soaked Tokyo alley at night. Neon signs in pink and teal reflect in the puddles and ripple as raindrops fall. The camera tracks low alongside the boat, close to the water. Cinematic, photorealistic, shallow depth of field.",
        "resolution": "480p"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/klingai/kling-v4-5-preview/rainy-neon-alley.mp4"
      }
    }

## Examples

**Vertical Draft at 480p** — Fast vertical 9:16 preview at 480p for rapid iteration.
    
    
    const response = await env.AI.run(
      'klingai/kling-v4-5-preview',
      {
        aspect_ratio: '9:16',
        duration: 5,
        prompt:
          'A barista pours steamed milk into a latte in slow motion, forming a heart. Warm morning light streams through a cafe window behind her. The camera starts on the cup and slowly tilts up to her smile. Cozy, realistic, soft focus background.',
        resolution: '480p',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "klingai/kling-v4-5-preview",
      "input": {
        "aspect_ratio": "9:16",
        "duration": 5,
        "prompt": "A barista pours steamed milk into a latte in slow motion, forming a heart. Warm morning light streams through a cafe window behind her. The camera starts on the cup and slowly tilts up to her smile. Cozy, realistic, soft focus background.",
        "resolution": "480p"
      }
    }'
    
    
    {
      "state": "Completed",
      "result": {
        "video": "https://examples.aig.cloudflare.com/klingai/kling-v4-5-preview/vertical-draft-at-480p.mp4"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1maxLength: 26000Text prompt describing the video: scene, actions, camera movement, and style. Up to 26,000 characters.

duration

`integer`requireddefault: 5minimum: 3maximum: 45Video duration in seconds

aspect_ratio

`string`requireddefault: 16:9enum: 21:9, 16:9, 9:16, 1:1Video aspect ratio

resolution

`string`requireddefault: 1080penum: 480p, 1080pOutput resolution

video

`string`URL to the generated video

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/klingai/kling-v4-5-preview/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
