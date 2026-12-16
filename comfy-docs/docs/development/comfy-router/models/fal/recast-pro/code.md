---
url: https://docs.comfy.org/development/comfy-router/models/fal/recast-pro/code/
title: Use Recast Pro with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-16T02:51:59.914436+00:00
---

# Use Recast Pro with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/fal/recast-pro/code/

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



fal

# Use Recast Pro with Comfy Router

Copy pageCopy page

Call fal/recast-pro through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `fal/recast-pro`, served by Comfy Router from fal. **Input:** Video, Image, Text · **Output:** Video + Audio

This model is queued-only. Submit the request to `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` and poll for the result, as the snippets below do. The synchronous route (`POST /v2/models/fal/recast-pro`) answers `403` / `not_enabled`. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `fal/recast-pro` **Endpoint:** `POST https://api.comfy.org/v2/models/fal/recast-pro/requests` Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one.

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
                "fal/recast-pro",
                {
                    "prompt": "Replace the person with @Image1.",
                    "reference_image_urls": ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
                    "resolution": "480p",
                    "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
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
    const handle = await comfy.models.submit("fal/recast-pro", {
      prompt: "Replace the person with @Image1.",
      reference_image_urls: ["https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"],
      resolution: "480p",
      video_url: "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4",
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
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"prompt\": \"Replace the person with @Image1.\", \"reference_image_urls\": [\"https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg\"], \"resolution\": \"480p\", \"video_url\": \"https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/fal/recast-pro/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

enable_safety_checker

boolean

default:"true"

Turns fal’s safety checker on or off.

keep_original_outfit

boolean

default:"false"

On: the new people always wear the clothes of the people they replace, and only the face and hair come from the photos. Off: the prompt decides.

prompt

string

Optional. Who becomes whom, and what they wear, for example “Replace the dog with @Image1.” A prompt that names one photo must name them all. Without a prompt, every photo shows the same new person or animal, who replaces the main one in the video.

reference_image_urls

string[]

required

URLs of one to 10 photos of the new person or animal, or of the two new ones. The prompt names them @Image1, @Image2, and so on, in this order.

resolution

string

default:"\"720p\""

Output resolution: 480p, 720p or 1080p. The price per output second doubles at each step up.

video_url

string

required

URL of the source video (MP4, MOV, WebM, M4V or GIF). fal accepts a video 5 to 45 seconds long. The output is as long as the source, and fal bills per output second.

Generated from the schema Router serves at `GET /v2/models/fal/recast-pro/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

video

object

required

The recast video file, with the sound of the source video.

video.content_type

string

MIME type of the video file.

video.file_name

string

Name of the video file.

video.file_size

integer

Size of the video file in bytes.

video.url

string

required

URL of the recast video.

## Examples

### Input
    
    
    {
      "prompt": "Replace the person with @Image1.",
      "reference_image_urls": [
        "https://v3b.fal.media/files/b/0aac8d26/HVno2j68vj7tkAwGo3Qii_Nolan%203.jpg"
      ],
      "resolution": "480p",
      "video_url": "https://v3b.fal.media/files/b/0aac8cc6/lOHY4Mitfg5x1UDerR3RB_dw9Hs7ChHU-Fqwzz0W9cq_video.mp4"
    }
    

### Output
    
    
    {
      "video": {
        "content_type": "video/mp4",
        "file_name": "recast.mp4",
        "file_size": 2206219,
        "url": "https://example.invalid/fal/recast-pro/recast.mp4"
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/fal/recast-pro/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/fal/recast-pro/code)

[Patina](https://docs.comfy.org/development/comfy-router/models/fal/patina/code)[S2.1 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s2-1-pro/code)
