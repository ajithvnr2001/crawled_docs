---
url: https://docs.comfy.org/development/comfy-router/models/byteplus/waffle-cone-3d/code/
title: Use Waffle Cone 3D with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T17:51:31.682874+00:00
---

# Use Waffle Cone 3D with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/byteplus/waffle-cone-3d/code/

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



BytePlus

# Use Waffle Cone 3D with Comfy Router

Copy pageCopy page

Call byteplus/waffle-cone-3d through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `byteplus/waffle-cone-3d`, served by Comfy Router from BytePlus. **Input:** Image · **Output:** 3D

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/byteplus/waffle-cone-3d`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `byteplus/waffle-cone-3d` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "byteplus/waffle-cone-3d",
                {
                    "content": [
                        {
                            "image_url": {
                                "url": "https://example.invalid/seed3d-3.0/front.png",
                            },
                            "role": "front_view",
                            "type": "image_url",
                        },
                    ],
                    "file_format": "glb",
                    "geometry_quality": "high",
                    "texture": True,
                    "texture_resolution": "4k",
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
    const handle = await comfy.models.submit("byteplus/waffle-cone-3d", {
      content: [
        {
          image_url: {
            url: "https://example.invalid/seed3d-3.0/front.png",
          },
          role: "front_view",
          type: "image_url",
        },
      ],
      file_format: "glb",
      geometry_quality: "high",
      texture: true,
      texture_resolution: "4k",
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
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"content\": [{\"image_url\":{\"url\":\"https://example.invalid/seed3d-3.0/front.png\"},\"role\":\"front_view\",\"type\":\"image_url\"}], \"file_format\": \"glb\", \"geometry_quality\": \"high\", \"texture\": true, \"texture_resolution\": \"4k\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/byteplus/waffle-cone-3d/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

content

object[]

required

Reference images of one object. Put the front view first; add back and side views to improve the parts the front view cannot show.

content[].image_url

object

content[].image_url.url

string

required

An http(s) URL or a base64 data URL of the image.

content[].role

string

The view the image shows - front_view, back_view, left_view, right_view, top_view or bottom_view.

content[].type

string

required

Content type. Use image_url.

file_format

string

Output format, one of glb, obj, fbx, usd, usdz, 3mf or stl. stl is for untextured models only.

geometry_detail

string

At high, xhigh and ultra, whether to favour smoother surfaces or fine surface detail.

geometry_quality

string

Geometry detail level: low, medium, high, xhigh or ultra. Each level uses a fixed number of tokens.

model

string

Model ID. Router fills it from the path.

preserve_uv

boolean

Whether to keep the existing UV layout.

texture

boolean

Whether to generate PBR textures. Set false for an untextured mesh.

texture_resolution

string

Texture resolution, 4k (default) or 8k.

Generated from the schema Router serves at `GET /v2/models/byteplus/waffle-cone-3d/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

content

object

content.file_url

string

URL of the zip archive that holds the model file and its texture maps.

created_at

integer

id

string

Task ID.

model

string

Model ID.

status

string

Task status. A finished task reads succeeded.

updated_at

integer

usage

object

usage.completion_tokens

integer

usage.total_tokens

integer

## Examples

### Input
    
    
    {
      "content": [
        {
          "image_url": {
            "url": "https://example.invalid/seed3d-3.0/front.png"
          },
          "role": "front_view",
          "type": "image_url"
        }
      ],
      "file_format": "glb",
      "geometry_quality": "high",
      "texture": true,
      "texture_resolution": "4k"
    }
    

### Output
    
    
    {
      "content": {
        "file_url": "https://example.invalid/seed3d-3.0/result.zip"
      },
      "created_at": 1796745600,
      "id": "cgt-20261208000000-abcde",
      "model": "waffle-cone-3d",
      "status": "succeeded",
      "updated_at": 1796746000,
      "usage": {
        "completion_tokens": 58000,
        "total_tokens": 58000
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/byteplus/waffle-cone-3d/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/byteplus/waffle-cone-3d/code)

[Seedream 5.5 261028](https://docs.comfy.org/development/comfy-router/models/byteplus/seedream-5-5-261028/code)[Omnihuman 2.0](https://docs.comfy.org/development/comfy-router/models/byteplusomnihuman/omnihuman-2-0/code)
