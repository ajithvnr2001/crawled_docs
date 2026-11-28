---
url: https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-3-6/code/
title: Use Hy 3D 3.6 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-28T16:01:09.217953+00:00
---

# Use Hy 3D 3.6 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/tencent/hy-3d-3-6/code/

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

# Use Hy 3D 3.6 with Comfy Router

Copy pageCopy page

Call tencent/hy-3d-3.6 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `tencent/hy-3d-3.6`, served by Comfy Router from Tencent. **Input:** Text, Image · **Output:** 3D

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `tencent/hy-3d-3.6` **Endpoint:** `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6`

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
            "tencent/hy-3d-3.6",
            {
                "generate_type": "Geometry",
                "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "tencent/hy-3d-3.6",
                {
                    "generate_type": "Geometry",
                    "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png",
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
    const handle = await comfy.models.submit("tencent/hy-3d-3.6", {
      generate_type: "Geometry",
      image_url: "https://example.invalid/tencent/hy-3d-3.6/input.png",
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
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"generate_type\": \"Geometry\", \"image_url\": \"https://example.invalid/tencent/hy-3d-3.6/input.png\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/tencent/hy-3d-3.6/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

ao_strength

number

Ambient occlusion strength, 0 to 1. Multi-view input only. Default 0.Range: `0` to `1`

bake_lighting

boolean

True keeps the lighting and shadows of the image. False removes them. Normal only. Default false.

enable_pbr

boolean

Return PBR texture results. Normal only. Default false.

face_count

integer

Target face count. Default 2000000.Range: `1000` to `2000000`

face_strict_mode

boolean

True forces the exact target face count. Otherwise the count is adjusted by geometric error.

generate_type

string

Normal (textured model, default) or Geometry (geometry only). Case-sensitive.Possible values: `Normal`, `Geometry`

image_base64

string

Base64-encoded input image. Same formats and dimensions as image_url, up to 6 MB.

image_url

string

Input image URL. JPG, PNG, JPEG or WebP, 128 to 5000 px per side, under 10 MB. Required as the front view with multi_view_images.

model

string

The model to run. On the Comfy Router route this is supplied by the path (`/v2/models/tencent/{model}`) and may be omitted or sent as null; Router writes the path’s model here after validation.

multi_view_images

object[]

Extra views of the subject, one image per view. Needs the front view in image_url.

multi_view_images[].view_image_url

string

required

Image URL for this view. JPG or PNG

multi_view_images[].view_type

string

required

The view. One of back, left, right, top, bottom, left_front, right_front. Each view at most once

prompt

string

Text-to-3D prompt, up to 1024 UTF-8 characters. Do not send with an image.

seam_less

boolean

True gives fewer seams. False keeps more detail. Normal only. Default false.

style

string

Text input only. Default none.Possible values: `qinghuaci`, `china_style`, `sculpture`, `cartoon`, `cyberpunk`

tex_fmt

string

Texture format. Normal only. Default jpeg.Possible values: `png`, `jpeg`, `jpg`, `webp`

tex_res

string

Texture resolution. Normal only. Default 4k.Possible values: `2k`, `4k`, `8k`

Generated from the schema Router serves at `GET /v2/models/tencent/hy-3d-3.6/openapi.json`, the same document it validates a call against before the request reaches the provider.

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

data[].preview_image_url

string

Preview image URL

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
      "generate_type": "Geometry",
      "image_url": "https://example.invalid/tencent/hy-3d-3.6/input.png"
    }
    

### Output
    
    
    {
      "completed_at": 1784884900,
      "created_at": 1784884760,
      "data": [
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "obj",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.zip"
        },
        {
          "preview_image_url": "https://example.invalid/tencent/hy-3d-3.6/preview_0.png",
          "type": "glb",
          "url": "https://example.invalid/tencent/hy-3d-3.6/model_0.glb"
        }
      ],
      "id": "1472100320",
      "object": "3d_job",
      "request_id": "ab3beaeb-b4aa-4387-b5aa-e2ec1bba4ef0",
      "status": "completed"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/tencent/hy-3d-3-6/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/tencent/hy-3d-3-6/code)

[Hunyuan Image 3.5](https://docs.comfy.org/development/comfy-router/models/tencent/hunyuan-image-3-5/code)[P1 20260311 Image To Model](https://docs.comfy.org/development/comfy-router/models/tripo/p1-20260311-image-to-model/code)
