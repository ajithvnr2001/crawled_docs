---
url: https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/
title: Use Arrow 2.5 Telos Icon Set with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:04.920446+00:00
---

# Use Arrow 2.5 Telos Icon Set with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code/

## On this page

Back to top

  * Quick start
  * Schema
    * Input
    * Output
  * Examples
    * Input
    * Output
  * Before you ship



Quiver

# Use Arrow 2.5 Telos Icon Set with Comfy Router

Copy pageCopy page

Call quiver/arrow-2.5-telos-icon-set through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `quiver/arrow-2.5-telos-icon-set`, served by Comfy Router from Quiver. **Input:** Text, Image · **Output:** Image

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `quiver/arrow-2.5-telos-icon-set` **Endpoint:** `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set`

  * Wait for the result

  * Queue and collect later




Python

TypeScript

cURL
    
    
    from comfy_sdk import Comfy
    
    # Reads COMFY_API_KEY from the environment.
    # The SDK automatically creates an idempotency key and reuses it for automatic retries.
    with Comfy() as client:
        result = client.models.run(
            "quiver/arrow-2.5-telos-icon-set",
            {
                "style": {
                    "prompt": "Rounded line icons with a 2 px stroke.",
                },
                "subjects": [
                    {
                        "text": "charging station",
                    },
                    {
                        "text": "solar panel",
                    },
                ],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
        },
      ],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

Python

TypeScript

cURL
    
    
    import asyncio
    from comfy_sdk import AsyncComfy
    
    # Reads COMFY_API_KEY from the environment.
    # Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    async def main():
        async with AsyncComfy() as client:
            handle = await client.models.submit(
                "quiver/arrow-2.5-telos-icon-set",
                {
                    "style": {
                        "prompt": "Rounded line icons with a 2 px stroke.",
                    },
                    "subjects": [
                        {
                            "text": "charging station",
                        },
                        {
                            "text": "solar panel",
                        },
                    ],
                },
            )
            print("request_id:", handle.request_id)  # with the model ID, all another process needs
    
            # Poll until the request completes, waiting the Retry-After the server names.
            async for update in handle.iter_events():
                print(update.status, update.queue_position)
    
            # The provider's own payload, the same value models.run() returns.
            # A request that failed or was cancelled raises the typed Router error here.
            result = await handle.get()
    
        print(result)
    
    asyncio.run(main())
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // Each submit() call mints its own Idempotency-Key and reuses it for automatic retries.
    const handle = await comfy.models.submit("quiver/arrow-2.5-telos-icon-set", {
      style: {
        prompt: "Rounded line icons with a 2 px stroke.",
      },
      subjects: [
        {
          text: "charging station",
        },
        {
          text: "solar panel",
        },
      ],
    });
    console.log("requestId:", handle.requestId); // with the model ID, all another process needs
    
    // Poll until the request completes, waiting the Retry-After the server names.
    for await (const update of handle.events()) {
      console.log(update.status, update.queuePosition);
    }
    
    // The same result models.run() returns. A request that failed or was cancelled rejects here.
    const result = await handle.get();
    
    console.log(result.data);
    
    
    
    # 1. Submit. Router answers 201 with request_id, status_url, response_url and cancel_url.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"style\": {\"prompt\":\"Rounded line icons with a 2 px stroke.\"}, \"subjects\": [{\"text\":\"charging station\"},{\"text\":\"solar panel\"}]}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/quiver/arrow-2.5-telos-icon-set/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

allow_styles

boolean

Set to true to let this request save a new reusable style. The response then returns its sRef.

attributes

object

Optional SVG root attributes for the result.

attributes.viewBox

object

The viewBox of the result SVG root.

attributes.viewBox.height

number

Height of the viewBox.

attributes.viewBox.minX

number

Minimum x coordinate of the viewBox.

attributes.viewBox.minY

number

Minimum y coordinate of the viewBox.

attributes.viewBox.width

number

Width of the viewBox.

auto_crop

boolean

Crop each icon to its subject

model

string

Model identifier for icon generation

reasoning_effort

string

Reasoning effort for the generation (low, medium, high or xhigh). When omitted, Quiver uses its default.

sRef

string

A saved style reference from an earlier icon response. Send this or style.

settings

object

Optional generation settings. Do not send temperature, top_p or presence_penalty with `arrow-2.5-telos`, which does not accept sampling parameters.

settings.aspect_ratio

string

Aspect ratio of the icons

settings.instructions

string

Additional guidance for the icons

settings.max_output_tokens

integer

Maximum number of output tokens

settings.presence_penalty

number

Penalty for tokens already present in prior output

settings.seed

integer

Random seed

settings.temperature

number

Sampling temperature

settings.top_p

number

Nucleus sampling probability

style

object

The style of the icon set. Send this or sRef.

style.attributes

object

Optional exact style values

style.attributes.colors

string[]

Colors the icons use

style.attributes.line_cap

string

Stroke line cap (butt, round or square)

style.attributes.outline_solid

string

Outline or solid icons (outline or solid)

style.attributes.stroke_width

number

Stroke width

style.attributes.viewbox_size

integer

Size of the square icon viewBox

style.prompt

string

Text description of the icon style

style.references

object[]

Optional reference images for the style

style.references[].base64

string

Base64-encoded image payload

style.references[].url

string (uri)

Network image URL. Only http/https URLs allowed.Format: `uri`

subjects

object[]

required

The icons to generate, one SVG for each subject

subjects[].image

object

Image input for Quiver AI (URL or base64)

subjects[].image.base64

string

Base64-encoded image payload

subjects[].image.url

string (uri)

Network image URL. Only http/https URLs allowed.Format: `uri`

subjects[].text

string

required

The subject of the icon. Each subject in a set must have unique text.

Generated from the schema Router serves at `GET /v2/models/quiver/arrow-2.5-telos-icon-set/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

created

integer

required

Unix timestamp of creation

credits

integer

Credit cost for fixed-credit models. Omitted for token-priced models, which report token totals in usage.Range: `0` to `…`

data

object[]

required

One document for each subject. A subject that failed has status failed.

data[].artwork_id

string

Identifier of the generated icon

data[].mime_type

string

MIME type of the output

data[].status

string

completed or failed

data[].subject

string

required

The subject text of the icon

data[].svg

string

required

Raw SVG markup

id

string

required

Unique identifier for the generation

reasoning_effort

string

Reasoning effort Quiver applied

sRef

string

The style reference of the set. Send it in a later request to reuse the style.

service_tier

string

Service tier Quiver applied

style_created

boolean

True when this request saved a new style

usage

object

Token totals for the request. `input_tokens_details` gives the cached input and cache-write tokens, which have their own rates.

usage.input_tokens

integer

Input token countRange: `0` to `…`

usage.input_tokens_details

object

usage.input_tokens_details.cache_write_tokens

integer

Input tokens written to the cacheRange: `0` to `…`

usage.input_tokens_details.cached_tokens

integer

Input tokens read from the cacheRange: `0` to `…`

usage.output_tokens

integer

Output token count, reasoning tokens includedRange: `0` to `…`

usage.output_tokens_details

object

usage.output_tokens_details.reasoning_tokens

integer

Reasoning tokens, already counted in output_tokensRange: `0` to `…`

usage.total_tokens

integer

Total token countRange: `0` to `…`

## Examples

### Input
    
    
    {
      "style": {
        "prompt": "Rounded line icons with a 2 px stroke."
      },
      "subjects": [
        {
          "text": "charging station"
        },
        {
          "text": "solar panel"
        }
      ]
    }
    

### Output
    
    
    {
      "created": 1767225600,
      "data": [
        {
          "artwork_id": "art_01",
          "mime_type": "image/svg+xml",
          "status": "completed",
          "subject": "charging station",
          "svg": "<svg xmlns=\"http://www.w3.org/2000/svg\" viewBox=\"0 0 24 24\"><path d=\"M7 2h10v20H7z\"/></svg>"
        }
      ],
      "id": "icon_018f2c7a4b1e7c3d9a056e2f8b41d0c9",
      "sRef": null,
      "style_created": false,
      "usage": {
        "input_tokens": 1200,
        "input_tokens_details": {
          "cache_write_tokens": 0,
          "cached_tokens": 0
        },
        "output_tokens": 2000,
        "total_tokens": 3200
      }
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks). For this model’s price and how it compares with other models, see [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/quiver/arrow-2-5-telos-icon-set/code)

[Arrow 2.5 Telos Icon Edit](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-icon-edit/code)[Arrow 2.5 Telos Image To SVG](https://docs.comfy.org/development/comfy-router/models/quiver/arrow-2-5-telos-image-to-svg/code)
