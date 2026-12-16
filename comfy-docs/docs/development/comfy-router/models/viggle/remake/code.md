---
url: https://docs.comfy.org/development/comfy-router/models/viggle/remake/code/
title: Use Remake with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T02:52:06.836010+00:00
---

# Use Remake with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/viggle/remake/code/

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



Viggle

# Use Remake with Comfy Router

Copy pageCopy page

Call viggle/remake through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `viggle/remake`, served by Comfy Router from Viggle. **Input:** Image, Video, Text · **Output:** Video

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/viggle/remake/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/viggle/remake`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `viggle/remake` **Endpoint:** `POST https://api.comfy.org/v2/models/viggle/remake/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "viggle/remake",
                {
                    "character_image_urls": ["https://example.invalid/viggle/character.png"],
                    "driving_video_url": "https://example.invalid/viggle/dance.mp4",
                    "enhance_mode": "planner",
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
    const handle = await comfy.models.submit("viggle/remake", {
      character_image_urls: ["https://example.invalid/viggle/character.png"],
      driving_video_url: "https://example.invalid/viggle/dance.mp4",
      enhance_mode: "planner",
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
    curl https://api.comfy.org/v2/models/viggle/remake/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"character_image_urls\": [\"https://example.invalid/viggle/character.png\"], \"driving_video_url\": \"https://example.invalid/viggle/dance.mp4\", \"enhance_mode\": \"planner\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/viggle/remake/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

character_image_url

string

Public https URL of one character image. Send this or `character_image_urls`, not both.

character_image_urls

string[]

Public https URLs of up to 10 character images, in order (Character1, Character2 and so on). Send this or `character_image_url`, not both.

driving_video_url

string

required

Public https URL of the driving video, up to 100 MiB: 5 to 16 seconds for `normal` and `planner`, 5 to 60 seconds for `agent`.

enhance_mode

string

default:"\"planner\""

Preparation level. It sets the price per started second of the driving video: `normal` 1 Viggle credit, `planner` 5, `agent` 10.Possible values: `normal`, `planner`, `agent`

prompt

string

Ordered `<Character1>`, `<Character2>` target tags for `normal` and `planner`, or a free-form editing instruction for `agent`.

watermark

boolean

Burns in a Viggle watermark. It does not change the price.

Generated from the schema Router serves at `GET /v2/models/viggle/remake/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

alpha_url

string

The alpha matte video of a transparent render, once ready.

completed_at

string

created_at

string

credits_used

number

Viggle credits the job is charged, set once it is ready.Format: `double`

duration_seconds

number

Length in seconds the charge is based on, set once the job is ready.Format: `double`

error

object

Viggle’s error object, set when the job failed.

error.code

string

error.message

string

error.request_id

string

error.retryable

boolean

estimated_wait_seconds

integer

Approximate seconds left on a queued or running Remake. Null once it ends.

id

string

Render id (`render_` prefix) or Remake id (`anim_` prefix). Poll it on the videos route.

progress

integer

Progress from 0 to 100, when known.

queue_position

integer

Number of jobs ahead of a queued Remake. Null once it runs.

stage

string

Coarse progress stage while the render runs.

status

string

Status: queued, processing, ready, failed or cancelled.

video_url

string

The finished video, once ready. The URL lasts one hour.

## Examples

### Input
    
    
    {
      "character_image_urls": [
        "https://example.invalid/viggle/character.png"
      ],
      "driving_video_url": "https://example.invalid/viggle/dance.mp4",
      "enhance_mode": "planner"
    }
    

### Output
    
    
    {
      "alpha_url": null,
      "credits_used": 5.04,
      "duration_seconds": 5.04,
      "error": null,
      "id": "render_job_38d67fcfb717e8d4",
      "progress": 100,
      "status": "ready",
      "video_url": "https://example.invalid/viggle/output.mp4"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/viggle/remake/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/viggle/remake/code)

[Motion Capture](https://docs.comfy.org/development/comfy-router/models/viggle/motion-capture/code)[Text To Motion](https://docs.comfy.org/development/comfy-router/models/viggle/text-to-motion/code)
