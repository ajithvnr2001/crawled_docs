---
url: https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/
title: Use Bach 1.0 Pro Film with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:35:51.051335+00:00
---

# Use Bach 1.0 Pro Film with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code/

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



Videorebirth

# Use Bach 1.0 Pro Film with Comfy Router

Copy pageCopy page

Call videorebirth/bach-1.0-pro-film through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `videorebirth/bach-1.0-pro-film`, served by Comfy Router from Videorebirth. **Input:** Text, Image, Video, Audio · **Output:** Video + Audio

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/videorebirth/bach-1.0-pro-film`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `videorebirth/bach-1.0-pro-film` **Endpoint:** `POST https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "videorebirth/bach-1.0-pro-film",
                {
                    "input": {
                        "aspect_ratio": "16:9",
                        "duration": 5,
                        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
                        "resolution": "1080p",
                        "task": "t2v",
                    },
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
    const handle = await comfy.models.submit("videorebirth/bach-1.0-pro-film", {
      input: {
        aspect_ratio: "16:9",
        duration: 5,
        prompt: "A cinematic daytime street scene, slow dolly forward, light rain",
        resolution: "1080p",
        task: "t2v",
      },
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
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"input\": {\"aspect_ratio\":\"16:9\",\"duration\":5,\"prompt\":\"A cinematic daytime street scene, slow dolly forward, light rain\",\"resolution\":\"1080p\",\"task\":\"t2v\"}}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/videorebirth/bach-1.0-pro-film/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

input

object

required

The video to generate

input.aspect_ratio

string

Aspect ratio, 4:3, 3:4, 16:9, 9:16, 21:9, 1:1 or auto. Default is 16:9. i2v always uses auto

input.duration

number

Output length in seconds, 5 to 16 for t2v and i2v, 4 to 30 for r2v. Default is 5. Billed seconds round up to the next whole second. Not used in edit modeFormat: `double`

input.end_image_url

string

Last-frame image URL for i2v

input.generate_audio

boolean

Whether the video has an audio track. Default is true

input.image_url

string

First-frame image URL for i2v. Send it, end_image_url or both

input.prompt

string

required

Text description of the video, up to 6,500 characters. Name references as @Image1, @Video1 and @Audio1

input.reference_inputs

object[]

Reference media for r2v. At least one image or video. Up to 3 videos and 3 audio clips

input.reference_inputs[].start_time

number

Start offset in this asset, in secondsFormat: `double`

input.reference_inputs[].type

string

required

Media type, image, video or audio. Each second of a reference video is billed. Images and audio are free

input.reference_inputs[].url

string

required

Public HTTP or HTTPS URL of the asset

input.resolution

string

Output resolution, 480p, 1080p or 4k. Default is 1080p. It sets the price per second

input.seed

integer

Random seed, 1 to 100000

input.task

string

Generation mode, t2v, i2v or r2v. Default is t2v. t2v ignores image_url, end_image_url and reference_inputs

input.task_mode

string

Reference sub-mode, auto or edit. Default is auto. edit needs task r2v and exactly one video in reference_inputs, and its output length follows that video

model_name

string

Model name, Bach-1.0-Pro, Bach-1.0-Pro-Ads or Bach-1.0-Pro-Film. Case-insensitive. On the Comfy Router route it is supplied from the path and may be omitted

Generated from the schema Router serves at `GET /v2/models/videorebirth/bach-1.0-pro-film/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

code

integer

Result code, 200 on success

data

object

The task

data.completed_at

number

Completion time, Unix timestamp in seconds, present on a finished taskFormat: `double`

data.created_at

number

Creation time, Unix timestamp in secondsFormat: `double`

data.estimated_seconds

number

Estimated generation time in seconds, present while the task is processingFormat: `double`

data.message

string

Failure reason, present when status is TASK_FAILED

data.started_at

number

Start time, Unix timestamp in secondsFormat: `double`

data.status

string

TASK_PENDING, TASK_PROCESSING, TASK_SUCCEEDED or TASK_FAILED

data.task_id

string

The task id

data.usage

object

Usage of a finished task

data.usage.video_output

number

Billed output seconds, rounded up. In edit mode it is the length of the reference video. 0 on a failed taskFormat: `double`

data.video_url

string

URL of the finished video, present when status is TASK_SUCCEEDED

message

string

Result description

timestamp

number

Response time, Unix timestamp in secondsFormat: `double`

## Examples

### Input
    
    
    {
      "input": {
        "aspect_ratio": "16:9",
        "duration": 5,
        "prompt": "A cinematic daytime street scene, slow dolly forward, light rain",
        "resolution": "1080p",
        "task": "t2v"
      }
    }
    

### Output
    
    
    {
      "code": 200,
      "data": {
        "completed_at": 1778313700,
        "created_at": 1778313600,
        "started_at": 1778313610,
        "status": "TASK_SUCCEEDED",
        "task_id": "550e8400-e29b-41d4-a716-446655440000",
        "usage": {
          "video_output": 5
        },
        "video_url": "https://example.com/result.mp4"
      },
      "message": "Success",
      "timestamp": 1778313700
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/videorebirth/bach-1-0-pro-film/code)

[Bach 1.0 Pro Ads](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro-ads/code)[Bach 1.0 Pro](https://docs.comfy.org/development/comfy-router/models/videorebirth/bach-1-0-pro/code)
