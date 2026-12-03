---
url: https://docs.fish.audio/developer-guide/models-pricing/deprecations/
title: Model Deprecations - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-03T09:16:18.504536+00:00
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
  * **Fish Audio Drama 3** (`drama-3`) - Expressive text to speech
  * **Fish Audio S2** (`s2.1-pro`, `s2-pro`) - Previous generation
  * **Transcribe 2 Pro** (Recommended: `transcribe-2-pro`) - Speech to text for recordings
  * **Transcribe 1 Pro** (`transcribe-1-pro`) - Speech to text for recordings
  * **Transcribe Stream 1** (`transcribe-stream-1`) - Realtime speech to text
  * **Transcribe Stream 2** (Recommended: `transcribe-stream-2`) - Realtime speech to text
  * **Voice Design 1** (`voice-design-1`) - Voices from a text description



## Deprecated Models

  * **s1** \- S1 is deprecated and will be retired on December 31, 2026. After that date, requests that specify `s1` are served by `s3-pro`. See [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1).
  * **transcribe-1** \- transcribe-1 is deprecated and will be retired on December 31, 2026. After that date, the requests it serves, including those with no `model` header and those through the compatible endpoints, are served by `transcribe-2-pro`. See [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1).
  * **s2.1-pro-free** \- The free `s2.1-pro-free` model is replaced by `s3-pro-free`, the free tier of S3 Pro. Requests that send `model: s2.1-pro-free` are routed to `s3-pro-free` and stay free. Update your requests to `model: s3-pro-free`.
  * **speech-1.6** \- Fish Speech v1.6 has been deprecated on February, 28th, 2026
  * **speech-1.5** \- Fish Speech v1.5 has been deprecated on February, 28th, 2026



We recommend using **`s3-pro`** for all new projects. If you use `s1`, follow [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1) before December 31, 2026. If your speech-to-text requests are served by `transcribe-1`, follow [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1) before the same date.

## Support

Need help? Check out these resources:

  * [API Reference](https://docs.fish.audio/api-reference/introduction) \- Complete API documentation
  * [Create a Voice Clone](https://docs.fish.audio/api-reference/endpoint/model/create-model) \- Create a voice clone model
  * [Generate Speech](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech) \- Generate realistic speech
  * [Real-time Streaming](https://docs.fish.audio/features/text-to-speech/realtime) \- WebSocket for real-time streaming
  * [Discord Community](https://discord.com/invite/dF9Db2Tt3Y) \- Get help from the community
  * [Support Email](mailto:support@fish.audio) \- Contact our support team



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/models-pricing/deprecations.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/models-pricing/deprecations)

[Legacy Models](https://docs.fish.audio/developer-guide/models-pricing/models/legacy)[Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1)
