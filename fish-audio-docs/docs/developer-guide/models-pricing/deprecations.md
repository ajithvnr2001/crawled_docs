---
url: https://docs.fish.audio/developer-guide/models-pricing/deprecations/
title: Model Deprecations - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:41.661183+00:00
---

# Model Deprecations - Fish Audio

> Source: https://docs.fish.audio/developer-guide/models-pricing/deprecations/

## On this page

Back to top

  * Available Models
  * Deprecated Models
  * Support



Models & Pricing

# Model Deprecations

Copy pageCopy page

Track deprecated models and migration timelines for Fish Audio services

Copy pageCopy page

## Available Models

Currently available models:

  * **Fish Audio S3 Pro** (Recommended: `s3-pro`) - Latest generation
  * **Fish Audio S3 Pro Free** (`s3-pro-free`) - Free tier of S3 Pro
  * **Fish Audio Drama 3** (`drama-3`) - Expressive text to speech
  * **Fish Audio S2** (`s2.1-pro`, `s2-pro`) - Previous generation
  * **Fish Audio Live 3** (`live-3`) - Full-duplex voice agents (Duplex API and Agent Platform)
  * **Realtime1-Mini** (`realtime-1-mini`) - Speech-to-speech voice agents on Fish Realtime
  * **Transcribe 2 Pro** (Recommended: `transcribe-2-pro`) - Speech to text for recordings
  * **Transcribe 1 Pro** (`transcribe-1-pro`) - Speech to text for recordings
  * **Transcribe Stream 1** (`transcribe-stream-1`) - Streaming Speech to Text
  * **Transcribe Stream 2** (Recommended: `transcribe-stream-2`) - Streaming Speech to Text
  * **Voice Design 1** (`voice-design-1`) - Voices from a text description



## Deprecated Models

  * **s1** \- S1 is deprecated and will be retired on December 31, 2026. After that date, requests that specify `s1` are served by `s3-pro`. See [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1).
  * **transcribe-1** \- transcribe-1 is deprecated and will be retired on December 31, 2026. After that date, the requests it serves, including those with no `model` header and those through the compatible endpoints, are served by `transcribe-2-pro`. See [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1).
  * **s2.1-pro-free** \- The legacy free S2.1 Pro model (`s2.1-pro-free`) is replaced by `s3-pro-free`, the free tier of S3 Pro. Requests that specify `s2.1-pro-free` are still served by the legacy S2.1 free model and are not automatically routed to `s3-pro-free`; update your requests to `model: s3-pro-free` to use S3 Pro Free.
  * **speech-1.6** \- Fish Speech v1.6 has been deprecated on February, 28th, 2026
  * **speech-1.5** \- Fish Speech v1.5 has been deprecated on February, 28th, 2026



We recommend using **`s3-pro`** for all new projects. If you use `s1`, follow [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1) before December 31, 2026. If your speech-to-text requests are served by `transcribe-1`, follow [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1) before the same date.

## Support

Need help? Check out these resources:

  * [API Reference](https://docs.fish.audio/api-reference/introduction) \- Complete API documentation
  * [Create a Voice Clone](https://docs.fish.audio/api-reference/endpoint/model/create-model) \- Create a voice clone model
  * [Generate Speech](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech) \- Generate realistic speech
  * [Streaming Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime) \- Stream audio over HTTP or WebSocket
  * [Discord Community](https://discord.com/invite/dF9Db2Tt3Y) \- Get help from the community
  * [Support Email](mailto:support@fish.audio) \- Contact our support team



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/models-pricing/deprecations.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/models-pricing/deprecations)

[Legacy Models](https://docs.fish.audio/developer-guide/models-pricing/models/legacy)[Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1)
