---
url: https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/
title: Use FLUX 3.1 Video with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-29T15:41:03.502026+00:00
---

# Use FLUX 3.1 Video with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-video/code/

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



Black Forest Labs

# Use FLUX 3.1 Video with Comfy Router

Copy pageCopy page

Call bfl/flux-3.1-video through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `bfl/flux-3.1-video`, served by Comfy Router from Black Forest Labs. **Input:** Text, Image, Video, Audio · **Output:** Video + Audio

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `bfl/flux-3.1-video` **Endpoint:** `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video`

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
            "bfl/flux-3.1-video",
            {
                "aspect_ratio": "16:9",
                "duration": 5,
                "mode": "fast",
                "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                "resolution": "hd",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "bfl/flux-3.1-video",
                {
                    "aspect_ratio": "16:9",
                    "duration": 5,
                    "mode": "fast",
                    "prompt": "A slow dolly shot through a rain-soaked neon street at night",
                    "resolution": "hd",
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
    const handle = await comfy.models.submit("bfl/flux-3.1-video", {
      aspect_ratio: "16:9",
      duration: 5,
      mode: "fast",
      prompt: "A slow dolly shot through a rain-soaked neon street at night",
      resolution: "hd",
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
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"aspect_ratio\": \"16:9\", \"duration\": 5, \"mode\": \"fast\", \"prompt\": \"A slow dolly shot through a rain-soaked neon street at night\", \"resolution\": \"hd\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/bfl/flux-3.1-video/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

aspect_ratio

string

default:"\"auto\""

Output aspect ratio: auto, 21:9, 2:1, 16:9, 4:3, 1:1, 3:4, 9:16, or 9:21. auto lets BFL choose from the prompt and any inputs.

duration

integer

required

Video duration in whole seconds, 5 to 20. The price is per second of output. Required: auto and a missing duration are refused with a 400 for now, because BFL prices them at the 20-second rate when the task is submitted.Range: `5` to `20`

mode

string

default:"\"quality\""

quality gives the best result, especially with references; fast returns sooner and costs less per second. Both modes take the same fields.Possible values: `quality`, `fast`

prompt

string

required

Text description of the video. Refer to references by type and order: IMAGE_1, VIDEO_1, AUDIO_1.

references

object[]

One to eight reference inputs: images, videos or audio. A request with references is priced at the reference-to-video rate, which also covers video edits. Images and audio up to 20 MB, MP4 videos up to 50 MB. Audio can be at most 60 seconds long, and only the first 20 seconds of a video are used. Cannot be combined with start_frame.

references[].base64

string

The media as raw base64 or a data URI. Raw base64 audio is read as WAV; a data URI’s media type sets the audio format.

references[].type

string

required

The kind of media.Possible values: `image`, `video`, `audio`

references[].url

string

Public http(s) URL of the media.

resolution

string

default:"\"hd\""

Resolution class: hd, fhd, qhd (2K) or uhd (4K). The price per second follows the class. Exact dimensions are multiples of 32 and vary with the aspect ratio.Possible values: `hd`, `fhd`, `qhd`, `uhd`

safety_tolerance

integer

default:"2"

Tolerance level for input and output moderation, 0 being most strict. BFL documents a maximum of 4 unless it has approved a higher level for the organization.Range: `0` to `…`

start_frame

string

Image-to-video only. The opening frame of the video, a JPEG, PNG or WebP image as an http(s) URL or a base64 string, at most 20 MB. Cannot be combined with references.

user

string

Optional identifier of the end user, for a platform that serves its own users.

version

string

default:"\"latest\""

Endpoint version. latest serves the current release.

Generated from the schema Router serves at `GET /v2/models/bfl/flux-3.1-video/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

cost

number

Provider-reported cost in credits, populated once the task is Ready.Format: `float`

id

string

required

BFL task identifier.

progress

number

Optional generation progress reported by BFL.Range: `0` to `1`Format: `float`

result

object

required

The finished generation. Not nullable here: this component’s `required` entry is a promise that a `200` carries the result, and a nullable `result` would reduce it to a key-presence check.

result.cost

number

Provider-reported cost of the generation. This is BFL’s number, not the Comfy charge.Format: `double`

result.duration

number

Provider-reported generation duration in seconds.Format: `double`

result.end_time

number

Provider-reported completion time of the generation, in seconds since the Unix epoch. `double` for the same reason as `start_time`.Format: `double`

result.prompt

string

The prompt the generation actually ran, after any prompt upsampling.

result.sample

string (uri)

Signed URL for the generated asset. Router re-hosts the asset onto Comfy storage and rewrites this field, so it is normally a Comfy-hosted URL valid for up to 24 hours - signed for 24 hours when minted, and replayed from a 23-hour memo, so a later poll can hand back one with as little as an hour left; a leaf whose re-host could not be performed keeps BFL’s own short-lived delivery URL instead - roughly two hours for video, roughly ten minutes for images. Either way the link expires, so download the asset rather than storing the URL.Format: `uri`

result.seed

integer

The seed the generation used, whether supplied or chosen by the provider. Declared `int64` because BFL returns seeds above 2^31 (e.g. 2784347701), which an unformatted `integer` generates as a 32-bit field in many SDK generators.Format: `int64`

result.start_time

number

Provider-reported start time of the generation, in seconds since the Unix epoch. `double`, not `float`: float32 spacing near a present-day epoch value is ~128 seconds, which collapses a whole generation’s span to a single decoded value.Format: `double`

status

string

required

Task status: Pending, Reasoning, Generating, Ready, Request Moderated, Content Moderated, Error, or Task not found.

## Examples

### Input
    
    
    {
      "aspect_ratio": "16:9",
      "duration": 5,
      "mode": "fast",
      "prompt": "A slow dolly shot through a rain-soaked neon street at night",
      "resolution": "hd"
    }
    

### Output
    
    
    {
      "cost": null,
      "id": "b2e0c1a4-0f2f-4a55-9f2e-2f9a1c0d4e77",
      "progress": null,
      "result": {
        "cost": null,
        "duration": 3.4,
        "end_time": 1767225603.4,
        "prompt": "A watercolor painting of a lighthouse at dawn, soft light on the water",
        "sample": "https://example.invalid/bfl/flux-pro-1.1/sample.png",
        "seed": 2784347701,
        "start_time": 1767225600
      },
      "status": "Ready"
    }
    

## Before you ship

The SDKs create an `Idempotency-Key` and reuse it for automatic retries. For manual retries, reuse the original key. Router can hold the connection for up to 10 minutes. When a request fails, Router sends an `X-Comfy-Error-Type` response header explaining why. A `422` means Router rejected the input before calling the provider, and a `413` means the request body was larger than Router accepts. Download generated assets promptly because [result URLs can expire](https://docs.comfy.org/development/comfy-router/reference#result-assets). Any size limit named in a field description above is the provider’s own bound on that field, quoted from the provider’s specification. Router applies a separate cap to the whole request body, which base64-encoded media counts against: see [request body size](https://docs.comfy.org/development/comfy-router/limitations#request-bodies-are-capped). This page documents one partner model called through Comfy Router. The same `comfy-sdk` / `@comfyorg/sdk` package also ships a second client, for running a whole ComfyUI workflow graph on Comfy Cloud: `Comfy(api_key=...)` / `new Comfy({ apiKey })`, with `client.workflows`, `client.assets` and `client.jobs`. See [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks). For this model’s price and how it compares with other models, see [router.comfy.org/pricing](https://router.comfy.org/pricing/).

## Headers

Authentication, idempotency, request IDs, error buckets, retry pacing, spend limits.

## Using the Router API

Model discovery, validation errors, retries, and billing.

## Limitations

What Router does not do today, and what to use instead.

Last modified on December 29, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/black-forest-labs/flux-3-1-video/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/black-forest-labs/flux-3-1-video/code)

[FLUX 3.1 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-1-image/code)[FLUX 3 Image](https://docs.comfy.org/development/comfy-router/models/black-forest-labs/flux-3-image/code)
