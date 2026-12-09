---
url: https://docs.comfy.org/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/
title: Use Dola Seed TTS 3.0 with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-09T22:11:59.069460+00:00
---

# Use Dola Seed TTS 3.0 with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code/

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

# Use Dola Seed TTS 3.0 with Comfy Router

Copy pageCopy page

Call byteplus/dola-seed-tts-3.0 through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `byteplus/dola-seed-tts-3.0`, served by Comfy Router from BytePlus. **Input:** Text · **Output:** Audio

## Quick start

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. The Python and TypeScript snippets use the Comfy SDKs (`pip install comfy-sdk` and `npm install @comfyorg/sdk`); the cURL snippet is the same call over raw HTTP. **Model ID:** `byteplus/dola-seed-tts-3.0` **Endpoint:** `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0`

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
            "byteplus/dola-seed-tts-3.0",
            {
                "language_code": "en",
                "text": "Hello from Comfy Router.",
                "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
            },
        )
    
    print(result)
    
    
    
    import { comfy } from "@comfyorg/sdk";
    
    // Reads COMFY_API_KEY from the environment.
    // The SDK automatically creates an idempotency key and reuses it for automatic retries.
    const { data } = await comfy.models.run("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
    });
    
    console.log(data);
    
    
    
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0 \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    

The same body, sent to `POST https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests`. Router answers `201` with a `request_id` as soon as the run is admitted, and the result is collected once it is ready, from this process or another one. [Queued delivery](https://docs.comfy.org/development/comfy-router/queue) walks through status, cancellation and collection.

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
                "byteplus/dola-seed-tts-3.0",
                {
                    "language_code": "en",
                    "text": "Hello from Comfy Router.",
                    "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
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
    const handle = await comfy.models.submit("byteplus/dola-seed-tts-3.0", {
      language_code: "en",
      text: "Hello from Comfy Router.",
      voice_id: "multi_female_xinwenjieshuonv_v3_uranus_bigtts",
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
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests \
      -H "X-API-Key: $COMFY_API_KEY" \
      -H "Idempotency-Key: $(uuidgen)" \
      -H "Content-Type: application/json" \
      -d "{\"language_code\": \"en\", \"text\": \"Hello from Comfy Router.\", \"voice_id\": \"multi_female_xinwenjieshuonv_v3_uranus_bigtts\"}"
    
    # 2. Poll until status is COMPLETED, waiting the Retry-After seconds each response names.
    REQUEST_ID="<request_id from the 201 body>"
    curl -i https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID/status \
      -H "X-API-Key: $COMFY_API_KEY"
    
    # 3. Collect. 200 with the model's native output, 202 with the status body while it is still running.
    curl https://api.comfy.org/v2/models/byteplus/dola-seed-tts-3.0/requests/$REQUEST_ID \
      -H "X-API-Key: $COMFY_API_KEY"
    

## Schema

### Input

enable_markdown_filter

boolean

Set true to parse Markdown in the text. Default false.

enable_subtitle

boolean

Set true to receive word timings in `alignment` events. Default false.

language_code

string

Output language or dialect code, for example `en` or `zh-CN-x-sichuan`. Default `auto`. See <https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3-0-language-support>.

model_id

string

Model identifier. Supported model: dola-seed-tts-3.0. A direct call to POST /proxy/byteplus/api/v3/text-to-speech/{voice_id}/streaming must send it. Comfy Router fills it from the `{model}` path segment.

output_format

object

Audio format, sample rate and bit rate. Through Comfy Router the whole answer, base64 included, must fit in about 168 MB. mp3 at 160000 bps fits the longest text (10,000 Chinese characters at speed 0.5 is about 133 MB). Long text as pcm can pass that limit; such an answer fails with a 502 and is not billed. Use mp3 or ogg_opus for long text.

output_format.bit_rate

integer

64000 (default) or 160000 bps for mp3 and ogg_opus. Omit it for pcm.

output_format.format

string

mp3 (default), pcm or ogg_opus.

output_format.sample_rate

integer

8000, 16000, 22050, 24000 (default), 32000, 44100 or 48000 Hz for mp3 and pcm. ogg_opus is always 48000.

silence_duration

number

Silence in milliseconds added after the last sentence, 0 to 30000. Default 0.Range: `0` to `30000`

ssml

string

A complete SSML document to speak instead of `text`. The markup bills as characters too.

text

string

The text to speak, at most 10,000 characters. Audio tags such as `[laughs]` direct the delivery (<https://docs.byteplus.com/en/docs/byteplusvoice/audiotags>). Each Han character bills as 2 characters and every other character as 1.

text_normalization

boolean

Set false to stop the reading of numbers, dates and similar text as words. Default true.

voice_settings

object

Voice delivery settings.

voice_settings.instructions

string[]

Delivery instructions, for example [“Warm and natural”].

voice_settings.pitch

integer

Pitch change, -12 to 12. Default 0.Range: `-12` to `12`

voice_settings.similarity_boost

boolean

Cloned voices only. Set true to make the speech closer to the cloned voice. Default false.

voice_settings.speed

number

Speech rate multiplier, 0.5 to 2.0. Default 1.0.Range: `0.5` to `2`

voice_settings.volume

number

Volume multiplier, 0.5 to 2.0. Default 1.0.Range: `0.5` to `2`

voice_id

string

required

The voice: a preset voice id from <https://docs.byteplus.com/en/docs/byteplusvoice/voicelist-3-0> (letters, digits, `_` and `-` only, with at least one letter or digit). Router places it in the BytePlus request path.

Generated from the schema Router serves at `GET /v2/models/byteplus/dola-seed-tts-3.0/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

text/plain

string

Comfy Router output for BytePlus Seed TTS 3.0: BytePlus’s own answer, returned unchanged. It is newline-delimited JSON, one JSON object per line: a `ready` line, one or more `audio` lines with base64 chunks of the audio, optional `alignment` lines, and a `final` line. Decode each `audio` chunk and append the bytes in order. Router does not re-host the audio. Router holds at most about 168 MB of one answer. A longer answer fails with a 502, and Comfy does not bill it (see `output_format`).

## Examples

### Input
    
    
    {
      "language_code": "en",
      "text": "Hello from Comfy Router.",
      "voice_id": "multi_female_xinwenjieshuonv_v3_uranus_bigtts"
    }
    

### Output

Non-JSON body: `string` content rather than a JSON document, returned as `text/plain`, so there is no JSON example to show. The response `Content-Type` and encoding follow the request, as the Output schema above describes.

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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/byteplus/dola-seed-tts-3-0/code)

[Video Edit Replace Background](https://docs.comfy.org/development/comfy-router/models/bria/video-edit-replace-background/code)[Dreamina Seedance 2.0 260128](https://docs.comfy.org/development/comfy-router/models/byteplus/dreamina-seedance-2-0-260128/code)
