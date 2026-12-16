---
url: https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code/
title: Use V3.1 20260211 Multiview To Model with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T02:52:08.901844+00:00
---

# Use V3.1 20260211 Multiview To Model with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code/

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



Tripo

# Use V3.1 20260211 Multiview To Model with Comfy Router

Copy pageCopy page

Call tripo/v3.1-20260211-multiview-to-model through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `tripo/v3.1-20260211-multiview-to-model`, served by Comfy Router from Tripo. **Input:** Image · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `tripo/v3.1-20260211-multiview-to-model` **Endpoint:** `POST https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model`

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
            "tripo/v3.1-20260211-multiview-to-model",
            {
                "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("tripo/v3.1-20260211-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "tripo/v3.1-20260211-multiview-to-model",
                {
                    "inputs": ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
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
    const handle = await comfy.models.submit("tripo/v3.1-20260211-multiview-to-model", {
      inputs: ["https://example.invalid/tripo/front.png", "", "https://example.invalid/tripo/back.png", ""],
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
    curl https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"inputs\": [\"https://example.invalid/tripo/front.png\",\"\",\"https://example.invalid/tripo/back.png\",\"\"]}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/tripo/v3.1-20260211-multiview-to-model/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

auto_size

boolean

default:"false"

compress

string

export_orientation

string

default:"\"+x\""

export_uv

boolean

default:"true"

face_limit

integer

generate_parts

boolean

default:"false"

geometry_quality

string

default:"\"standard\""

inputs

object[]

required

The view images, as view-keyed objects or as four positional entries in the order front, left, back, right.

model

string

Tripo model version. Omit it or send null when using Comfy Router; the version is selected by the model id (for example `v3.1-20260211` for `tripo/v3.1-20260211-multiview-to-model`). Omitting it is recommended. A supplied version must name the id’s version in Tripo’s own casing (for example `P2-20260801` for `tripo/p2-20260801-multiview-to-model`), not the lowercase spelling the id uses.

model_seed

integer

orientation

string

default:"\"default\""

pbr

boolean

default:"true"

quad

boolean

default:"false"

smart_low_poly

boolean

default:"false"

texture

boolean

default:"true"

texture_alignment

string

default:"\"original_image\""

texture_quality

string

default:"\"standard\""

texture_seed

integer

Generated from the schema Router serves at `GET /v2/models/tripo/v3.1-20260211-multiview-to-model/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

code

integer

required

Tripo’s envelope code; 0 on success.Possible values: `0`

data

object

required

data.completed_at

string

data.created_at

string

required

data.credits_consumed

number

Actual credits consumed by the task. Present once status is finalized; 0 for failed tasks.

data.error_code

integer

data.error_message

string

data.output

object

required

data.progress

integer

required

Range: `0` to `100`

data.status

string

required

Possible values: `success`

data.task_id

string

required

data.type

string

required

## Examples

### Input
    
    
    {
      "inputs": [
        "https://example.invalid/tripo/front.png",
        "",
        "https://example.invalid/tripo/back.png",
        ""
      ]
    }
    

### Output
    
    
    {
      "code": 0,
      "data": {
        "completed_at": "2026-01-01T00:01:00Z",
        "created_at": "2026-01-01T00:00:00Z",
        "credits_consumed": 30,
        "output": {
          "model_url": "https://example.invalid/tripo/out.glb",
          "rendered_image_url": "https://example.invalid/tripo/preview.webp"
        },
        "progress": 100,
        "status": "success",
        "task_id": "t-1",
        "type": "text_to_model"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/tripo/v3-1-20260211-multiview-to-model/code)

[V3.1 20260211 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-image-to-model/code)[V3.1 20260211 Text To Model](https://docs.comfy.org/development/comfy-router/models/tripo/v3-1-20260211-text-to-model/code)
