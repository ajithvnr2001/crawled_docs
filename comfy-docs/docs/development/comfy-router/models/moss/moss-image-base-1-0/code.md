---
url: https://docs.comfy.org/development/comfy-router/models/moss/moss-image-base-1-0/code/
title: Use Moss Image Base 1.0 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:00:20.138798+00:00
---

# Use Moss Image Base 1.0 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/moss/moss-image-base-1-0/code/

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



Moss

# Use Moss Image Base 1.0 with Comfy Router

Copy pageCopy page

Call moss/moss-image-base-1.0 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `moss/moss-image-base-1.0`, served by Comfy Router from Moss. **Input:** Text · **Output:** Image

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `moss/moss-image-base-1.0` **Endpoint:** `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0`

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
            "moss/moss-image-base-1.0",
            {
                "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                "size": "1024x1024",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "moss/moss-image-base-1.0",
                {
                    "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
                    "size": "1024x1024",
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
    const handle = await comfy.models.submit("moss/moss-image-base-1.0", {
      prompt: "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      size: "1024x1024",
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
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"An orange cat sitting by the window, a garden after the rain outside, soft natural light\", \"size\": \"1024x1024\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/moss/moss-image-base-1.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

guidance_scale

number

Guidance scale, from 0 to 10

model

string

Model ID, moss-image-base-1.0 or moss-image-sft-1.0, or a snapshot ID (moss-image-base-1.0-2026-10-09, moss-image-sft-1.0-2026-10-09). On the Comfy Router route it is supplied from the path and may be omitted; Comfy Router serves the two stable IDs only

n

integer

Number of images to generate. Only 1 is supported

negative_prompt

string

Content that should not appear in the image, at most 4,000 characters

num_inference_steps

integer

Number of inference steps, from 1 to 100

output_watermark

object

Visible watermark settings. The watermark is on when this is omitted

output_watermark.enabled

boolean

Set to false to turn off the visible watermark

prompt

string

required

Text description of the image, at most 4,000 characters. For layout-to-image, the layout JSON (summary, items with bbox, bbox_format yxyx and bbox_coord_space abs_centralized) serialized to a string

prompt_enhance

boolean

Enhance the prompt before generating the image. Default is false. When true, the request also bills the prompt-enhance price

response_format

string

Format of the returned image. Only url is supported

seed

integer

Random seed, from 0 to 2^53-1. Generated at random when omittedFormat: `int64`

size

string

Image size as widthxheight. Default is 1024x1024. Each side is 256-2048 and a multiple of 16, and the total pixel count is at most 2097152. An image of up to 1048576 pixels bills the 1K price; a larger image bills the 2K price

Generated from the schema Router serves at `GET /v2/models/moss/moss-image-base-1.0/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

created

integer

required

Unix timestamp (seconds) for when the image was created

data

object[]

required

Array of generated images, one entry per image

data[].url

string

Temporary URL of the generated image

usage

object

required

The image generation usage that sets the price

usage.generated_images

integer

required

Number of images generated

usage.output_height

integer

required

Image height in pixels

usage.output_width

integer

required

Image width in pixels

## Examples

### Input
    
    
    {
      "prompt": "An orange cat sitting by the window, a garden after the rain outside, soft natural light",
      "size": "1024x1024"
    }
    

### Output
    
    
    {
      "created": 1792380763,
      "data": [
        {
          "url": "https://example.com/generated-image.png"
        }
      ],
      "usage": {
        "generated_images": 1,
        "output_height": 1024,
        "output_width": 1024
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/moss/moss-image-base-1-0/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/moss/moss-image-base-1-0/code)

[MiniMax H3](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3/code)[Moss Image Sft 1.0](https://docs.comfy.org/development/comfy-router/models/moss/moss-image-sft-1-0/code)
