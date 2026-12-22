---
url: https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/
title: Use Comfy Tatami Text To Material with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-22T14:51:54.186354+00:00
---

# Use Comfy Tatami Text To Material with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code/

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



Comfy Cloud

# Use Comfy Tatami Text To Material with Comfy Router

Copy pageCopy page

Call comfy-cloud/comfy-tatami-text-to-material through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `comfy-cloud/comfy-tatami-text-to-material`, served by Comfy Router from Comfy Cloud. **Input:** Text · **Output:** Image

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `comfy-cloud/comfy-tatami-text-to-material` **Endpoint:** `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material`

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
            "comfy-cloud/comfy-tatami-text-to-material",
            {
                "prompt": "Weathered red brick with pale mortar",
                "seed": 42,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "comfy-cloud/comfy-tatami-text-to-material",
                {
                    "prompt": "Weathered red brick with pale mortar",
                    "seed": 42,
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
    const handle = await comfy.models.submit("comfy-cloud/comfy-tatami-text-to-material", {
      prompt: "Weathered red brick with pale mortar",
      seed: 42,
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
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Weathered red brick with pale mortar\", \"seed\": 42}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/comfy-cloud/comfy-tatami-text-to-material/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

prompt

string

required

Describe the material and its surface detail. Include at least one non-space character.

seed

integer

default:"42"

Unsigned 64-bit seed for generating the source texture. For queued requests, use 0 through 9007199254740991 to preserve the exact seed.Range: `0` to `…`

Generated from the schema Router serves at `GET /v2/models/comfy-cloud/comfy-tatami-text-to-material/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

output_urls

object

required

output_urls.ao

string (uri)

required

Ambient occlusion.Format: `uri`

output_urls.basecolor

string (uri)

required

Base color without lighting.Format: `uri`

output_urls.height

string (uri)

required

Surface height as a 16-bit PNG.Format: `uri`

output_urls.normal

string (uri)

required

Surface normals.Format: `uri`

output_urls.roughness

string (uri)

required

Surface roughness.Format: `uri`

output_urls.texture

string (uri)

required

Source texture generated from the prompt.Format: `uri`

progress

number

Progress reported by the workflow, when available.

status

string

required

Possible values: `completed`

task_id

string

required

Identifier of the completed task.

## Examples

### Input
    
    
    {
      "prompt": "Weathered red brick with pale mortar",
      "seed": 42
    }
    

### Output
    
    
    {
      "output_urls": {
        "ao": "https://example.invalid/material/ao.png",
        "basecolor": "https://example.invalid/material/basecolor.png",
        "height": "https://example.invalid/material/height.png",
        "normal": "https://example.invalid/material/normal.png",
        "roughness": "https://example.invalid/material/roughness.png",
        "texture": "https://example.invalid/material/texture.png"
      },
      "progress": 100,
      "status": "completed",
      "task_id": "tok_synthetic_1"
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks). For this model’s price and how it compares with other models, see [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Last modified on December 22, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/comfy-cloud/comfy-tatami-text-to-material/code)

[Comfy Tatami Image To Material](https://docs.comfy.org/development/comfy-router/models/comfy-cloud/comfy-tatami-image-to-material/code)[Eleven Multilingual V2](https://docs.comfy.org/development/comfy-router/models/elevenlabs/eleven-multilingual-v2/code)
