---
url: https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-reference-to-video/code/
title: Use Magi 2 Reference To Video with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-11-28T16:01:09.608001+00:00
---

# Use Magi 2 Reference To Video with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-reference-to-video/code/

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



Sandbase

# Use Magi 2 Reference To Video with Comfy Router

Copy pageCopy page

Call sandbase/magi-2-reference-to-video through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `sandbase/magi-2-reference-to-video`, served by Comfy Router from Sandbase. **Input:** Image, Video, Audio, Text · **Output:** Video + Audio

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `sandbase/magi-2-reference-to-video` **Endpoint:** `POST https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video`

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
            "sandbase/magi-2-reference-to-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "generate_audio": True,
                "images": ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
                "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
                "resolution": "1080p",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("sandbase/magi-2-reference-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      images: ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
      prompt: "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      resolution: "1080p",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"images\": [\"https://cdn.example.com/jazz-bar.jpg\",\"https://cdn.example.com/player.webp\"], \"prompt\": \"The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.\", \"resolution\": \"1080p\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "sandbase/magi-2-reference-to-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "generate_audio": True,
                    "images": ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
                    "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
                    "resolution": "1080p",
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
    const handle = await comfy.models.submit("sandbase/magi-2-reference-to-video", {
      aspect_ratio: "16:9",
      duration: 5,
      generate_audio: true,
      images: ["https://cdn.example.com/jazz-bar.jpg", "https://cdn.example.com/player.webp"],
      prompt: "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      resolution: "1080p",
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
    curl https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"generate_audio\": true, \"images\": [\"https://cdn.example.com/jazz-bar.jpg\",\"https://cdn.example.com/player.webp\"], \"prompt\": \"The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.\", \"resolution\": \"1080p\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/sandbase/magi-2-reference-to-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

aspect_ratio

string

default:"\"16:9\""

Output aspect ratio.Possible values: `16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`

audios

string[]

Up to 5 public HTTPS URLs of WAV or MP3 reference audio clips, 2 to 30 seconds each and 30 seconds in total.

duration

integer

default:"5"

Video length in seconds, from 4 to 30. The charge is per second.Range: `4` to `30`

generate_audio

boolean

default:"true"

Generate audio with the video. The price is the same with or without audio.

images

string[]

Up to 10 public HTTPS URLs of reference images, each under 30 MB.

prompt

string

required

Describe how to use the references, the scene, the motion and the sound.

resolution

string

default:"\"1080p\""

Output resolution. Only 1080p is offered.Possible values: `1080p`

seed

integer

Optional seed for reproducibility. Omit it for a random seed.Range: `0` to `4294967295`Format: `int64`

videos

string[]

Up to 5 public HTTPS URLs of MP4 or MOV reference videos, 2 to 30 seconds each and 30 seconds in total.

Generated from the schema Router serves at `GET /v2/models/sandbase/magi-2-reference-to-video/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

error

object

Set on a failed or timed-out run.

error.message

string

error.type

string

id

string

required

Opaque run id. Use it exactly as returned.

model

string

The Sandbase model id, for example `sandai/magi-2/text-to-video`.

outputs

object[]

The generated outputs. Omitted while the run is not terminal, and also from a completed run whose output Sandbase has not yet transferred.

outputs[].content_type

string

The MIME type of the output.

outputs[].url

string

The output URL.

status

string

required

Status: pending, running, completed, failed or timeout.

usage

object

Model-specific usage details, when Sandbase reports them.

## Examples

### Input
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "generate_audio": true,
      "images": [
        "https://cdn.example.com/jazz-bar.jpg",
        "https://cdn.example.com/player.webp"
      ],
      "prompt": "The basketball player from image 2 walks into the jazz bar from image 1 and dances in front of the band.",
      "resolution": "1080p"
    }
    

### Output
    
    
    {
      "id": "7b14644a-2110-4c80-951a-b216233e04fb",
      "model": "sandai/magi-2/text-to-video",
      "outputs": [
        {
          "content_type": "video/mp4",
          "url": "https://example.invalid/sandbase/magi-2/output.mp4"
        }
      ],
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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/sandbase/magi-2-reference-to-video/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/sandbase/magi-2-reference-to-video/code)

[Magi 2 Image To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-image-to-video/code)[Magi 2 Text To Video](https://docs.comfy.org/development/comfy-router/models/sandbase/magi-2-text-to-video/code)
