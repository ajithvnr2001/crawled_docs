---
url: https://docs.comfy.org/development/comfy-router/models/stability/stable-point-aware-3d/code/
title: Use Stable Point Aware 3D with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:55.567797+00:00
---

# Use Stable Point Aware 3D with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/stability/stable-point-aware-3d/code/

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



Stability

# Use Stable Point Aware 3D with Comfy Router

Copy pageCopy page

Call stability/stable-point-aware-3d through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `stability/stable-point-aware-3d`, served by Comfy Router from Stability. **Input:** Image · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `stability/stable-point-aware-3d` **Endpoint:** `POST https://api.comfy.org/v2/models/stability/stable-point-aware-3d`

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
            "stability/stable-point-aware-3d",
            {
                "foreground_ratio": 1.3,
                "image": "https://storage.googleapis.com/example-bucket/source.png",
                "seed": 12345,
                "texture_resolution": 1024,
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("stability/stable-point-aware-3d", {
      foreground_ratio: 1.3,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      seed: 12345,
      texture_resolution: 1024,
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/stability/stable-point-aware-3d \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 1.3, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"seed\": 12345, \"texture_resolution\": 1024}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/stability/stable-point-aware-3d/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "stability/stable-point-aware-3d",
                {
                    "foreground_ratio": 1.3,
                    "image": "https://storage.googleapis.com/example-bucket/source.png",
                    "seed": 12345,
                    "texture_resolution": 1024,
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
    const handle = await comfy.models.submit("stability/stable-point-aware-3d", {
      foreground_ratio: 1.3,
      image: "https://storage.googleapis.com/example-bucket/source.png",
      seed: 12345,
      texture_resolution: 1024,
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
    curl https://api.comfy.org/v2/models/stability/stable-point-aware-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"foreground_ratio\": 1.3, \"image\": \"https://storage.googleapis.com/example-bucket/source.png\", \"seed\": 12345, \"texture_resolution\": 1024}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/stability/stable-point-aware-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/stability/stable-point-aware-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

foreground_ratio

number

How much of the frame the subject fills. Default 1.3.Range: `1` to `2`

guidance_scale

number

How closely the result follows the source. Default 3.Range: `1` to `10`

image

string (uri)

required

A Comfy-signed asset URL of the source image.Format: `uri`

remesh

string

Remesh mode. Default `none`.Possible values: `none`, `triangle`, `quad`

seed

integer

0 or omitted picks a random seed.Range: `0` to `4294967294`

target_count

integer

Target vertex or face count. Default 1000.Range: `100` to `20000`

target_type

string

What `target_count` counts. Default `none`.Possible values: `none`, `vertex`, `face`

texture_resolution

integer

Texture size. Default 1024.Possible values: `512`, `1024`, `2048`

Generated from the schema Router serves at `GET /v2/models/stability/stable-point-aware-3d/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

finish_reason

string

required

Always SUCCESS on a 200.

model

string (uri)

required

Comfy-signed URL of the GLB, valid for up to 24 hours.Format: `uri`

seed

integer

required

The seed the model was generated with.

## Examples

### Input
    
    
    {
      "foreground_ratio": 1.3,
      "image": "https://storage.googleapis.com/example-bucket/source.png",
      "seed": 12345,
      "texture_resolution": 1024
    }
    

### Output
    
    
    {
      "finish_reason": "SUCCESS",
      "model": "https://example.invalid/stability/model.glb",
      "seed": 12345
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/stability/stable-point-aware-3d/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/stability/stable-point-aware-3d/code)

[Stable Fast 3D](https://docs.comfy.org/development/comfy-router/models/stability/stable-fast-3d/code)[Upscale Conservative](https://docs.comfy.org/development/comfy-router/models/stability/upscale-conservative/code)
