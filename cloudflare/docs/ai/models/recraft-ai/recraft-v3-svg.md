---
url: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/
title: Recraft V3 SVG (Recraft) \u00b7 Cloudflare AI docs \u00b7 Cloudflare AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.706230+00:00
---

# Recraft V3 SVG (Recraft) · Cloudflare AI docs · Cloudflare AI docs

> Source: https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI](https://developers.cloudflare.com/ai/)
  3. /[Models](https://developers.cloudflare.com/ai/models/)
  4. /Models



![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![Recraft logo](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)

# Recraft V3 SVG

Text-to-Image • Recraft

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Model ID

`recraft-ai/recraft-v3-svg`Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-4.8` is `claude-opus-4-8`.

  * Third-party



Recraft V3 SVG generates scalable vector graphics (SVG) from text, with Recraft V3's accurate text rendering and the ability to place words at exact positions. Use it for logos, badges, icons and illustrations that stay sharp at any size.

Model Info|   
---|---  
More information| [link ↗](https://www.recraft.ai/docs/api-reference/models/recraft-v3)  
  
## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

Provider| ID| Pricing  
---|---|---  
![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-1b3d47c3b3ee6b3e.svg)![](https://examples.aig.cloudflare.com/provider-icons/recraft/brand-dark-2a4a6096466e4efb.svg)[Recraft ↗](https://www.recraft.ai/)| `recraft`| 

  * Per image: $0.08

  
  
## Usage
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-v3-svg',
      {
        prompt:
          'minimal logo for a coffee roastery: a single coffee bean inside a thin circle, flat colors',
        style: 'Vector art',
        text_layout: [
          {
            text: 'EMBER',
            bbox: [
              [0.25, 0.72],
              [0.75, 0.72],
              [0.75, 0.82],
              [0.25, 0.82],
            ],
          },
          {
            text: 'ROASTERS',
            bbox: [
              [0.3, 0.84],
              [0.7, 0.84],
              [0.7, 0.9],
              [0.3, 0.9],
            ],
          },
        ],
        controls: {
          colors: [{ rgb: [92, 51, 23] }, { rgb: [214, 124, 48] }],
          background_color: { rgb: [250, 245, 235] },
        },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-v3-svg",
      "input": {
        "prompt": "minimal logo for a coffee roastery: a single coffee bean inside a thin circle, flat colors",
        "style": "Vector art",
        "text_layout": [
          {
            "text": "EMBER",
            "bbox": [
              [
                0.25,
                0.72
              ],
              [
                0.75,
                0.72
              ],
              [
                0.75,
                0.82
              ],
              [
                0.25,
                0.82
              ]
            ]
          },
          {
            "text": "ROASTERS",
            "bbox": [
              [
                0.3,
                0.84
              ],
              [
                0.7,
                0.84
              ],
              [
                0.7,
                0.9
              ],
              [
                0.3,
                0.9
              ]
            ]
          }
        ],
        "controls": {
          "colors": [
            {
              "rgb": [
                92,
                51,
                23
              ]
            },
            {
              "rgb": [
                214,
                124,
                48
              ]
            }
          ],
          "background_color": {
            "rgb": [
              250,
              245,
              235
            ]
          }
        }
      }
    }'

![Logo with Exact Text Placement](https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/logo-with-exact-text-placement.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/logo-with-exact-text-placement.svg"
      }
    }

## Examples

**Badge in Brand Colors** — Lock the palette to your brand colors and keep text out with a negative prompt.
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-v3-svg',
      {
        prompt: 'mountain landscape badge with a winding river and pine trees',
        negative_prompt: 'text, letters',
        style: 'Vector art',
        controls: { colors: [{ rgb: [29, 53, 87] }, { rgb: [69, 123, 157] }, { rgb: [230, 57, 70] }] },
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-v3-svg",
      "input": {
        "prompt": "mountain landscape badge with a winding river and pine trees",
        "negative_prompt": "text, letters",
        "style": "Vector art",
        "controls": {
          "colors": [
            {
              "rgb": [
                29,
                53,
                87
              ]
            },
            {
              "rgb": [
                69,
                123,
                157
              ]
            },
            {
              "rgb": [
                230,
                57,
                70
              ]
            }
          ]
        }
      }
    }'

![Badge in Brand Colors](https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/badge-in-brand-colors.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/badge-in-brand-colors.svg"
      }
    }

**Line Art Illustration** — A curated vector style: clean single-weight line art, ready for print or the web.
    
    
    const response = await env.AI.run(
      'recraft-ai/recraft-v3-svg',
      {
        prompt: 'botanical illustration of a monstera leaf with a small hummingbird',
        style: 'Line art',
        size: '1:1',
      },
    )
    console.log(response)
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --data '{
      "model": "recraft-ai/recraft-v3-svg",
      "input": {
        "prompt": "botanical illustration of a monstera leaf with a small hummingbird",
        "style": "Line art",
        "size": "1:1"
      }
    }'

![Line Art Illustration](https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/line-art-illustration.svg)
    
    
    {
      "state": "Completed",
      "result": {
        "image": "https://examples.aig.cloudflare.com/recraft-ai/recraft-v3-svg/line-art-illustration.svg"
      }
    }

## Parameters

prompt

`string`requiredminLength: 1maxLength: 1000What to generate. Up to 1,000 characters.

negative_prompt

`string`maxLength: 1000What the image must not contain.

style

`string`enum: Vector art, Line art, Linocut, Color blobs, Engraving, Bold stroke, Chemistry, Colored stencil, Cosmics, Cutout, Depressive, Editorial, Emotional flat, Marker outline, Mosaic, Naivector, Roundish flat, Segmented Colors, Sharp contrast, Thin, Vector Photo, Vivid shapes, Seamless VectorA Recraft V3 Vector curated style. Defaults to "Vector art".

size

`string`pattern: ^(\d+:\d+|\d+x\d+)$Aspect ratio (e.g. "1:1", "16:9") or exact size (e.g. "1024x1024"). Picked from the prompt when omitted.

random_seed

`integer`minimum: 0maximum: 9007199254740991Seed for reproducible results.

▶text_layout[]

`array`maxItems: 10Words and where to place them: each bbox is four [x, y] points from (0, 0) top-left to (1, 1) bottom-right.

▶controls{}

`object`

image

`string`

## API Schemas (Raw)

Input[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/schema-input.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/schema-input.json "Download")

Output[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/schema-output.json "Open")[](https://developers.cloudflare.com/ai/models/recraft-ai/recraft-v3-svg/schema-output.json "Download")

Was this helpful?

YesNo

[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
