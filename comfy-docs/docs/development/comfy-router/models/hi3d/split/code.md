---
url: https://docs.comfy.org/development/comfy-router/models/hi3d/split/code/
title: Use Split with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-13T22:41:47.945276+00:00
---

# Use Split with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/hi3d/split/code/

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



Hi3d

# Use Split with Comfy Router

Copy pageCopy page

Call hi3d/split through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `hi3d/split`, served by Comfy Router from Hi3d. **Input:** 3D · **Output:** 3D

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/hi3d/split/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/hi3d/split`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `hi3d/split` **Endpoint:** `POST https://api.comfy.org/v2/models/hi3d/split/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "hi3d/split",
                {
                    "format": "2",
                    "mesh_url": "https://example.invalid/hi3d/figure.glb",
                    "model": "character",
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
    const handle = await comfy.models.submit("hi3d/split", {
      format: "2",
      mesh_url: "https://example.invalid/hi3d/figure.glb",
      model: "character",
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
    curl https://api.comfy.org/v2/models/hi3d/split/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"format\": \"2\", \"mesh_url\": \"https://example.invalid/hi3d/figure.glb\", \"model\": \"character\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/hi3d/split/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

format

string

Output format. 1 obj (default), 2 glb, 3 stl, 4 fbx, 5 usdz, 6 3mf.Possible values: `1`, `2`, `3`, `4`, `5`, `6`

joint

string

Joint type of a character split.

level

string

Split level of a general split.Possible values: `low`, `medium`, `high`

merge

string

yes merges the joints, no keeps them apart.Possible values: `yes`, `no`

mesh_url

string

required

Public http(s) URL of the model to split (GLB, STL or OBJ).

model

string

default:"\"character\""

Split model. Both bill the same. Defaults to character.Possible values: `character`, `general`

part

string

Part layout of a character split.

Generated from the schema Router serves at `GET /v2/models/hi3d/split/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

code

integer

Hi3D result code. 200 is success.

data

object

data.cover_url

string

Preview image URL. Valid for one hour.

data.credits_consumed

number

Hi3D credits the task used.Format: `double`

data.id

string

Result id.

data.state

string

created, queueing, processing, success or failed.

data.task_id

string

data.url

string

Result file URL. Valid for one hour.

msg

string

## Examples

### Input
    
    
    {
      "format": "2",
      "mesh_url": "https://example.invalid/hi3d/figure.glb",
      "model": "character"
    }
    

### Output
    
    
    {
      "code": 200,
      "data": {
        "cover_url": "https://example.invalid/hi3d/cover.png",
        "id": "1001",
        "state": "success",
        "task_id": "8f2c1d0e-4b6a-4c55-9a77-1f0e2d3c4b5a",
        "url": "https://example.invalid/hi3d/output.glb"
      },
      "msg": "success"
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/hi3d/split/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/hi3d/split/code)

[Relief](https://docs.comfy.org/development/comfy-router/models/hi3d/relief/code)[Higgsfield Genjutsu Motion Transfer V1.0](https://docs.comfy.org/development/comfy-router/models/higgsfield/higgsfield-genjutsu-motion-transfer-v1-0/code)
