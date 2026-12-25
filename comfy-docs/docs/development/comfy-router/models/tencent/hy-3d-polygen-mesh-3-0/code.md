---
url: https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/
title: Use Hy 3D Polygen Mesh 3.0 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.560750+00:00
---

# Use Hy 3D Polygen Mesh 3.0 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code/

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



Tencent

# Use Hy 3D Polygen Mesh 3.0 with Comfy Router

Copy pageCopy page

Call tencent/hy-3d-polygen-mesh-3.0 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `tencent/hy-3d-polygen-mesh-3.0`, served by Comfy Router from Tencent. **Input:** 3D · **Output:** 3D

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/tencent/hy-3d-polygen-mesh-3.0`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `tencent/hy-3d-polygen-mesh-3.0` **Endpoint:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "tencent/hy-3d-polygen-mesh-3.0",
                {
                    "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
                    "num_of_faces": 20000,
                    "polygon_type": "triangle",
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
    const handle = await comfy.models.submit("tencent/hy-3d-polygen-mesh-3.0", {
      glb_url: "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      num_of_faces: 20000,
      polygon_type: "triangle",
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
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"glb_url\": \"https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb\", \"num_of_faces\": 20000, \"polygon_type\": \"triangle\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-polygen-mesh-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

ascii_fbx_url

string

URL of the input model in ASCII FBX format. Up to 150 MB and 2000000 faces.

disable_normalization

boolean

True turns off normalization of the output model. Default false.

fbx_url

string

URL of the input model in binary FBX format. Up to 150 MB and 2000000 faces.

glb_url

string

URL of the input model in GLB format. Up to 150 MB and 2000000 faces.

model

string

The model to run. On the Comfy Router route this is supplied by the path (`/v2/models/tencent/{model}`) and may be omitted or sent as null; Router writes the path’s model here after validation.

num_of_faces

integer

Target face count, 100 to 60000. Default 20000. 0 uses the default.Range: `0` to `60000`

obj_url

string

URL of the input model in OBJ format. Up to 150 MB and 2000000 faces.

polygon_type

string

Face type of the output model. Default triangle.Possible values: `triangle`, `quadrilateral`

Generated from the schema Router serves at `GET /v2/models/tencent/hy-3d-polygen-mesh-3.0/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

completed_at

integer

Unix timestamp in secondsFormat: `int64`

created_at

integer

Unix timestamp in secondsFormat: `int64`

data

object[]

Result files of a completed task

data[].fbx_url

string

hy-3d-polygen-mesh-3.0 only. FBX file URL, valid for 24 hours

data[].glb_url

string

hy-3d-polygen-mesh-3.0 only. GLB file URL, valid for 24 hours

data[].image_url

string

hy-3d-polygen-mesh-3.0 only. URL of a rendered image of the output model

data[].obj_url

string

hy-3d-polygen-mesh-3.0 only. OBJ file URL, valid for 24 hours

data[].preview_image_url

string

Preview image URL

data[].quads_info

string

hy-3d-polygen-mesh-3.0 only. Quadrilateral face data, for polygon_type quadrilateral

data[].type

string

File type, for example obj or glb

data[].url

string

File URL, valid for 24 hours

error

object

Error details. Present only on a failed request

error.code

string

Error code

error.message

string

Error message

error.request_id

string

Unique request identifier

error.type

string

Error type

id

string

Task ID

object

string

Object type. The value is 3d_job

request_id

string

Unique request identifier

status

string

Task status. One of queued, in_progress, completed, failed

## Examples

### Input
    
    
    {
      "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/input.glb",
      "num_of_faces": 20000,
      "polygon_type": "triangle"
    }
    

### Output
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "fbx_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.fbx",
          "glb_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.glb",
          "image_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/render.png",
          "obj_url": "https://example.invalid/tencent/hy-3d-polygen-mesh-3.0/model.obj"
        }
      ],
      "id": "1472100321",
      "object": "3d_job",
      "request_id": "0d5a2f0c-7b1e-4c0a-9a53-3f1c1f0a7d11",
      "status": "completed"
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks). For this model’s price and how it compares with other models, see [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/tencent/hy-3d-polygen-mesh-3-0/code)

[Hy 3D 3.6](https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-3-6/code)[P1 20260311 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
