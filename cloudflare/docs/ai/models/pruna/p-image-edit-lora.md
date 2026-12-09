---
url: https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/
title: P-Image-Edit-LoRA (Pruna AI) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.314509+00:00
---

# P-Image-Edit-LoRA (Pruna AI) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg)

# P-Image-Edit-LoRA

Image-to-Image • Pruna AI

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`pruna/p-image-edit-lora`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Pruna's P-Image-Edit-LoRA runs P-Image-Edit with your own LoRA from Hugging Face, so a learned style or edit (anime, retouching, cinematic next shots) applies in one call. Edits 1-5 reference images at $0.01 per image.

Model Info|   
---|---  
More information| [link ↗](https://docs.api.pruna.ai/guides/models/p-image-edit-lora)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg)[Pruna AI ↗](https://www.pruna.ai/)| `pruna`| 

  * Per image: $0.01

  
  
## Usage
    
    
    const response = await env.AI.run(
      'pruna/p-image-edit-lora',
      {
        prompt: 'transform into anime',
        images: [
          'https://huggingface.co/PrunaAI/p-image-edit-photo-to-anime-lora/resolve/main/images/input_002.png',
        ],
        lora_weights: 'huggingface.co/PrunaAI/p-image-edit-photo-to-anime-lora/weights.safetensors',
        lora_scale: 1,
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "pruna/p-image-edit-lora",
      "input": {
        "prompt": "transform into anime",
        "images": [
          "https://huggingface.co/PrunaAI/p-image-edit-photo-to-anime-lora/resolve/main/images/input_002.png"
        ],
        "lora_weights": "huggingface.co/PrunaAI/p-image-edit-photo-to-anime-lora/weights.safetensors",
        "lora_scale": 1
      }
    }'

![Photo to Anime Style](https://examples.aig.cloudflare.com/pruna/p-image-edit-lora/photo-to-anime-style.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/pruna/p-image-edit-lora/photo-to-anime-style.jpg"
      }
    }

## Examples

**Cinematic Next Scene** — Pruna's next-scene LoRA writes the next shot of a story from one frame, keeping the subject and setting consistent.
    
    
    const response = await env.AI.run(
      'pruna/p-image-edit-lora',
      {
        prompt: 'Next Scene:  The cow is eating grass in the fields',
        images: [
          'https://huggingface.co/PrunaAI/p-image-edit-next-scene-lora/resolve/main/images/input_003.png',
        ],
        lora_weights: 'huggingface.co/PrunaAI/p-image-edit-next-scene-lora/weights.safetensors',
        lora_scale: 2,
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "pruna/p-image-edit-lora",
      "input": {
        "prompt": "Next Scene:  The cow is eating grass in the fields",
        "images": [
          "https://huggingface.co/PrunaAI/p-image-edit-next-scene-lora/resolve/main/images/input_003.png"
        ],
        "lora_weights": "huggingface.co/PrunaAI/p-image-edit-next-scene-lora/weights.safetensors",
        "lora_scale": 2
      }
    }'

![Cinematic Next Scene](https://examples.aig.cloudflare.com/pruna/p-image-edit-lora/cinematic-next-scene.jpg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/pruna/p-image-edit-lora/cinematic-next-scene.jpg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1Edit instruction, including the LoRA's trigger phrase. Refer to inputs as image 1, image 2, ...

▶images[]

`array`requiredminItems: 1maxItems: 5Array of 1-5 input images, main image first. Each entry is an HTTP(S) URL or a base64 data URI (data:image/...;base64,...).

lora_weights

`string`requiredpattern: ^(https:\/\/)?huggingface\\.co\/[^/\s]+\/[^/\s]+(\/resolve\/[^/\s]+)?\/\S+\\.safetensors$Hugging Face LoRA trained with p-image-edit-trainer, including the weights file: huggingface.co/<owner>/<model-name>/<file>.safetensors (or the full https://huggingface.co/.../resolve/main/<file>.safetensors link).

lora_scale

`number`requireddefault: 1minimum: -1maximum: 3Strength of the LoRA, from -1 to 3.

hf_api_token

`string`Hugging Face token for a private LoRA. Forwarded verbatim to Pruna, and logged only when payload logging is on.

turbo

`boolean`requireddefault: trueRun faster with additional optimizations. For complicated tasks, it is recommended to turn this off.

aspect_ratio

`string`requireddefault: match_input_imageenum: match_input_image, 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3Output aspect ratio.

seed

`integer`minimum: -9007199254740991maximum: 9007199254740991Random seed for reproducible generation.

disable_safety_checker

`boolean`requireddefault: falseDisable safety checker for generated images.

image

`string`format: uriPresigned URL for the edited image.

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/pruna/p-image-edit-lora/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
