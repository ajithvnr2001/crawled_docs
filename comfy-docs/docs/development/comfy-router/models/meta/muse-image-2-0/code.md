---
url: https://docs.comfy.org/development/comfy-router/models/meta/muse-image-2-0/code/
title: Use Muse Image 2.0 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:49.301162+00:00
---

# Use Muse Image 2.0 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meta/muse-image-2-0/code/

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



Meta

# Use Muse Image 2.0 with Comfy Router

Copy pageCopy page

Call meta/muse-image-2.0 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meta/muse-image-2.0`, served by Comfy Router from Meta. **Input:** Text, Image · **Output:** Image

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meta/muse-image-2.0` **Endpoint:** `POST https://api.comfy.org/v2/models/meta/muse-image-2.0`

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
            "meta/muse-image-2.0",
            {
                "n": 1,
                "prompt": "A red fox sitting in fresh snow, soft morning light",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/meta/muse-image-2.0/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "meta/muse-image-2.0",
                {
                    "n": 1,
                    "prompt": "A red fox sitting in fresh snow, soft morning light",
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
    const handle = await comfy.models.submit("meta/muse-image-2.0", {
      n: 1,
      prompt: "A red fox sitting in fresh snow, soft morning light",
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
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"n\": 1, \"prompt\": \"A red fox sitting in fresh snow, soft morning light\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meta/muse-image-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

model

string

Model ID, muse-image-1.0 or muse-image-2.0. On the Comfy Router route it is supplied from the path and may be omitted; Comfy Router serves muse-image-2.0 only

moderation

string

Moderation level for the safety pipeline, auto, low or none. none requires per-application access

n

integer

default:"1"

Number of images to generate. Range 1-10, default is 1Range: `1` to `10`

output_format

string

Requested file type for the generated images, png, jpeg or webp. Default is webp

prompt

string

required

Text description of the images to generate

reasoning_strength

string

How much reasoning the image generator applies before producing the image, low or high. Default is high

response_format

string

Format for returned images, url or b64_json. Default is b64_json. muse-image-2.0 accepts b64_json only

size

string

Requested image shape as width x height (e.g. 1024x1024). The value sets the aspect ratio only; the image is produced at the generator’s own fixed output resolution

tool_enablement

object

Per-tool controls for the image generator’s planner. Omit to keep the default (all tools available)

tool_enablement.enable_image_search

boolean

Whether the image generator may search the web for visual references. false disables it

tool_enablement.enable_shell

boolean

Whether the image generator may run code to build layouts and charts. false disables it

tool_enablement.enable_web_search

boolean

Whether the image generator may search the web for facts. false disables it

user

string

A stable end-user identifier that helps detect and mitigate abuse

images

object[]

Images to edit. Each item has image_url, the URL or base64 data URL of an input image. Omit to generate

images[].image_url

string

The URL or base64 data URL of an input image

Generated from the schema Router serves at `GET /v2/models/meta/muse-image-2.0/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

background

string

Background setting for the generated images. Always opaque

created

integer

required

Unix timestamp (seconds) for when the images were created

data

object[]

required

Array of generated images, one entry per image

data[].b64_json

string

Base64-encoded image data. Returned when response_format is b64_json

data[].revised_prompt

string

Revised prompt used for the image

data[].url

string

Temporary signed URL of the generated image. Returned when response_format is url

output_format

string

File type of the generated images

usage

object

Token usage for the request, reported for reference only

usage.input_tokens

integer

Number of input tokens

usage.input_tokens_details

object

Breakdown of input tokens by modality

usage.input_tokens_details.image_tokens

integer

Number of image tokens in the input

usage.input_tokens_details.text_tokens

integer

Number of text tokens in the input

usage.output_tokens

integer

Number of output tokens

usage.total_tokens

integer

Total number of tokens

## Examples

### Input
    
    
    {
      "n": 1,
      "prompt": "A red fox sitting in fresh snow, soft morning light"
    }
    

### Output
    
    
    {
      "created": 1797465600,
      "data": [
        {
          "b64_json": "UklGRiQAAABXRUJQVlA4IBgAAAAwAQCdASoBAAEAAwA0JaQAA3AA/vuUAAA="
        }
      ],
      "output_format": "webp"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meta/muse-image-2-0/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meta/muse-image-2-0/code)

[Video To Motion](https://docs.comfy.org/development/comfy-router/models/meshy/video-to-motion/code)[Muse Video 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code)
