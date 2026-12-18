---
url: https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code/
title: Use Muse Video 2.0 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-18T13:42:49.407772+00:00
---

# Use Muse Video 2.0 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/meta/muse-video-2-0/code/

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



Meta

# Use Muse Video 2.0 with Comfy Router

Copy pageCopy page

Call meta/muse-video-2.0 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `meta/muse-video-2.0`, served by Comfy Router from Meta. **Input:** Text, Image, Video, Audio · **Output:** Video + Audio

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/meta/muse-video-2.0`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `meta/muse-video-2.0` **Endpoint:** `POST https://api.comfy.org/v2/models/meta/muse-video-2.0/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "meta/muse-video-2.0",
                {
                    "duration": 4,
                    "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light",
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
    const handle = await comfy.models.submit("meta/muse-video-2.0", {
      duration: 4,
      prompt: "A paper boat drifts down a rain-filled street, close-up, soft light",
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
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"duration\": 4, \"prompt\": \"A paper boat drifts down a rain-filled street, close-up, soft light\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/meta/muse-video-2.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

duration

integer

Output length in whole seconds, 4 to 30. Default is 10

model

string

Model ID, muse-video-2.0. On the Comfy Router route it is supplied from the path and may be omitted

previous_video

object

One input video. Set exactly one of video_url or video_id

previous_video.video_id

string

The id of an earlier video you created

previous_video.video_url

string

The URL of an MP4 or MOV input video

prompt

string

required

Text description of the video. Name references as @Image1, @Video1 and @Audio1

ratio

string

Aspect ratio, 16:9, 9:16, 4:3, 3:4, 1:1 or 21:9. Default is 16:9

reference_audios

object[]

Reference audio clips, up to 5. Each item has audio_url

reference_audios[].audio_url

string

The URL or base64 data URL of an input audio clip

reference_images

object[]

Reference images, up to 20. Each item has image_url

reference_images[].image_url

string

The URL or base64 data URL of an input image

reference_videos

object[]

Reference videos to edit or follow, up to 5. Each item has video_url, or video_id of an earlier video. Billed per second of input video

reference_videos[].video_id

string

The id of an earlier video you created

reference_videos[].video_url

string

The URL of an MP4 or MOV input video

resolution

string

Output resolution. Only 720p

safety_identifier

string

A stable end-user identifier that helps detect and mitigate abuse

Generated from the schema Router serves at `GET /v2/models/meta/muse-video-2.0/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

completed_at

integer

Unix timestamp (seconds) for when the job finished

created_at

integer

Unix timestamp (seconds) for when the job was created

error

object

Present when status is failed

error.code

string

Error code, for example content_policy_violation or service_overloaded

error.message

string

Error message

error.retryable

boolean

Whether sending the request again can succeed

id

string

The video id

model

string

The model that made the video

object

string

Always video

progress

integer

0 until the job finishes, then 100

prompt

string

The prompt used for the video

seconds

string

Output length in seconds

size

string

Output size as width x height

status

string

queued, in_progress, completed or failed

url

string

Signed URL of the finished MP4, added by Comfy when status is completed. It expires after 12 hours

usage

object

Billed quantities of a finished video

usage.input_images

integer

Number of input images

usage.input_video_seconds

number

Seconds of input video from reference_videos and previous_videoFormat: `double`

usage.output_video_seconds

number

Seconds of generated videoFormat: `double`

## Examples

### Input
    
    
    {
      "duration": 4,
      "prompt": "A paper boat drifts down a rain-filled street, close-up, soft light"
    }
    

### Output
    
    
    {
      "completed_at": 1797465655,
      "created_at": 1797465600,
      "id": "video_abc123",
      "model": "muse-video-2.0",
      "object": "video",
      "progress": 100,
      "seconds": "4",
      "size": "1280x720",
      "status": "completed",
      "url": "https://storage.googleapis.com/partner-nodes-assets/meta/user-video_abc123.mp4",
      "usage": {
        "input_images": 0,
        "input_video_seconds": 0,
        "output_video_seconds": 4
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/meta/muse-video-2-0/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/meta/muse-video-2-0/code)

[Muse Image 2.0](https://docs.comfy.org/development/comfy-router/models/meta/muse-image-2-0/code)[MiniMax H3 Image Highspeed](https://docs.comfy.org/development/comfy-router/models/minimax/minimax-h3-image-highspeed/code)
