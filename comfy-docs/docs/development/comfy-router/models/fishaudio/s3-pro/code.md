---
url: https://docs.comfy.org/development/comfy-router/models/fishaudio/s3-pro/code/
title: Use S3 Pro with Comfy Router - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-10T23:50:04.134804+00:00
---

# Use S3 Pro with Comfy Router - ComfyUI

> Source: https://docs.comfy.org/development/comfy-router/models/fishaudio/s3-pro/code/

## On this page

Back to top

  * Request setup
  * Schema
    * Input
    * Output
  * Examples
    * Output
  * Before you ship



Fishaudio

# Use S3 Pro with Comfy Router

Copy pageCopy page

Call fishaudio/s3-pro through Comfy Router: endpoint, request shape and the response Router returns.

Copy pageCopy page

API Reference for `fishaudio/s3-pro`, served by Comfy Router from Fishaudio. **Input:** Text · **Output:** Audio

## Request setup

Create a key in [your Comfy workspace](https://platform.comfy.org/profile/api-keys?onboarding=router) and export it as `COMFY_API_KEY`. For Python, run `pip install comfy-sdk`. For TypeScript, run `npm install @comfyorg/sdk`. cURL uses raw HTTP. **Model ID:** `fishaudio/s3-pro` **Endpoint:** `POST https://api.comfy.org/v2/models/fishaudio/s3-pro`

This model has no runnable request example. Build the body from the input documentation below, then use it with the [Router quickstart](https://docs.comfy.org/development/comfy-router/quickstart).

## Schema

### Input

chunk_length

integer

Text segment size for processing. Range 100-300, default 300.

condition_on_previous_chunks

boolean

Use previous audio as context for voice consistency. Default true.

early_stop_threshold

number

Early stopping threshold for batch processing. Range 0-1, default 1.

features

string[]

Optional request-scoped TTS feature flags forwarded verbatim to the inference backend.

format

string

Output audio format: wav, pcm, mp3 or opus. Default mp3.

latency

string

Latency-quality trade-off: normal (best quality), balanced (reduced latency) or low (lowest latency). Default normal.

max_new_tokens

integer

Maximum audio tokens to generate per text chunk. Default 1024.

min_chunk_length

integer

Minimum characters before splitting into a new chunk. Range 0-100, default 50.

mp3_bitrate

integer

MP3 bitrate in kbps: 64, 128 or 192. Only applies when format is mp3. Default 128.

normalize

boolean

Normalizes text for English and Chinese, improving stability for numbers. Default true.

opus_bitrate

integer

Opus bitrate in bps: -1000 (automatic), 24000, 32000, 48000 or 64000. Only applies when format is opus. Default -1000.

prosody

object

Speed and volume adjustments for Fish Audio TTS output.

prosody.normalize_loudness

boolean

Normalize output loudness for more consistent perceived volume. Default true.

prosody.speed

number

Speaking rate multiplier. Range 0.5-2.0, default 1.0.

prosody.volume

number

Volume adjustment in decibels. 0 = no change. Default 0.

reference_id

string | string[]

Voice model ID(s) from the Fish Audio library or custom models. A string for single-speaker synthesis; an array of model IDs for multi-speaker dialogue (S2 and Drama 3 families only), with `<|speaker:N|>` tags in the text marking speaker changes.

repetition_penalty

number

Penalty for repeating audio patterns. Values above 1.0 reduce repetition. Default 1.2.

sample_rate

integer

Audio sample rate in Hz. When null, uses the format’s default (44100 Hz for most formats, 48000 Hz for opus).

temperature

number

Controls expressiveness. Higher is more varied, lower is more consistent. Range 0-1, default 0.7.

text

string

required

The text to convert to speech.

top_p

number

Controls diversity via nucleus sampling. Range 0-1, default 0.7.

Generated from the schema Router serves at `GET /v2/models/fishaudio/s3-pro/openapi.json`, the same document it validates a call against before the request reaches the provider.

### Output

*/*

string (binary)

Raw audio bytes. The Content-Type and encoding follow the requested format and are forwarded from Fish Audio. The example is a placeholder for the binary body, not JSON or base64.

## Examples

### Output

Binary body: raw bytes rather than a JSON document, returned as `*/*`, so there is no JSON example to show. The response `Content-Type` and encoding follow the request, as the Output schema above describes.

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

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/comfy-router/models/fishaudio/s3-pro/code.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/comfy-router/models/fishaudio/s3-pro/code)

[S2.1 Pro](https://docs.comfy.org/development/comfy-router/models/fishaudio/s2-1-pro/code)[AI Image Relight](https://docs.comfy.org/development/comfy-router/models/freepik/ai-image-relight/code)
