---
url: https://docs.fish.audio/developer-guide/models-pricing/models-overview/
title: Models Overview - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:44.665157+00:00
---

# Models Overview - Fish Audio

> Source: https://docs.fish.audio/developer-guide/models-pricing/models-overview/

## On this page

Back to top

  * Choose a Model
  * Model Evolution
  * Text to Speech
  * Speech to Text
  * Voice Design
  * Legacy and Deprecated Models
  * Support



Models & Pricing

# Models Overview

Copy pageCopy page

Choose a Fish Audio model for text to speech, speech to text, or voice design, and see how the model families evolved. We recommend Fish Audio S3 Pro for text to speech.

Copy pageCopy page

## Choose a Model

Fish Audio has released models for text to speech, speech to text, speech to speech, and voice design. Start with the recommended model for your task:

You want to| Use| Where  
---|---|---  
Generate speech for apps, voice agents, IVR, or enterprise use| [`s3-pro`](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro) (recommended)| `POST /v1/tts`, the with-timestamps routes, the TTS WebSocket  
Try the API or prototype at no cost| [`s3-pro-free`](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro#free-tier-s3-pro-free)| `POST /v1/tts`, the with-timestamps routes, the TTS WebSocket  
Direct an expressive performance for content or entertainment| [`drama-3`](https://docs.fish.audio/features/text-to-speech/drama-3)| `POST /v1/tts`  
Run a full-duplex voice agent| [`live-3`](https://docs.fish.audio/features/duplex-api)| [Duplex API](https://docs.fish.audio/features/duplex-api) (`wss://api.fish.audio/v1/duplex/converse`, 8 languages, $1.00 / session hour) and [Fish Audio Agent Platform](https://docs.fish.audio/agents/overview) (`voice.engine: "live3"`, the same 8 languages)  
Run a speech-to-speech voice agent| [`realtime-1-mini`](https://docs.fish.audio/features/fish-realtime)| [Fish Realtime](https://docs.fish.audio/features/fish-realtime): the [Realtime API](https://docs.fish.audio/api-reference/endpoint/websocket/realtime) (`wss://api.fish.audio/v1/realtime`, OpenAI Realtime API protocol with the GA event names, $1.20 / session hour) or [Chat Completions](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions) (`POST /v1/chat/completions`, per token)  
Transcribe recordings, with audio tags and speakers| [`transcribe-2-pro`](https://docs.fish.audio/developer-guide/models-pricing/models/transcribe-2#transcribe-2-pro) (recommended)| `POST /v1/asr`  
Transcribe live audio for a voice agent| [`transcribe-stream-2`](https://docs.fish.audio/developer-guide/models-pricing/models/transcribe-2#transcribe-stream-2) (recommended)| `wss://api.fish.audio/v1/asr/realtime`  
Create a new voice from a text description| [`voice-design-1`](https://docs.fish.audio/features/voice-design)| `POST /v1/voice-design`  
  
S3 Pro costs $15.00 / M UTF-8 bytes. TTFA, DPA, and zero data retention (ZDR) guarantees are available under an enterprise agreement. See [Pricing & Rate Limits](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits). To listen to the model, see the [Fish Audio S3 Pro page](https://fish.audio/s3-pro/?utm_source=docs&utm_medium=content&utm_content=models-overview). Realtime1-Mini costs $1.20 / session hour on the Realtime API, and per token on Chat Completions (about $1.20 per call-hour). Its independent benchmark results against other speech-to-speech models are on the [Fish Audio Realtime1-Mini page](https://fish.audio/realtime1-mini/?utm_source=docs&utm_medium=content&utm_content=models-overview).

## Model Evolution

Text to speech: S2.1-Pro branches into three model series. S3 Pro is for accurate, steady speech, Drama 3 for directed performances, and Live 3 for full-duplex conversation. Speech to text: after `transcribe-1`, one series handles recordings and one handles live audio. Transcribe 2 is the current generation of both.

## Text to Speech

## S3 Pro (recommended)

`s3-pro`. Best all-around TTS: top benchmark results, lower latency, 68 languages.

## Drama 3 (expressive)

`drama-3`. Line-by-line voice direction, sounds, and pauses for creators.

## Live 3 (full duplex)

`live-3`. Listens while it speaks. 8 languages on the Duplex API ($1.00 / session hour) and on the Agent Platform.

## Speech to Text

## Transcribe 2 Pro (recommended)

`transcribe-2-pro`. Recordings with speakers, audio tags, and key terms.

## Transcribe Stream 2 (recommended)

`transcribe-stream-2`. Live audio for voice agents, with turn detection.

## Voice Design

## Voice Design 1

`voice-design-1`. A new voice from a text description, in seconds.

## Legacy and Deprecated Models

Legacy & deprecated models

These models are still served. For new projects, use the models above.

Model| Status| Notes  
---|---|---  
`s2.1-pro`| Legacy| TTFA and DPA guarantees available under an enterprise agreement. 83 languages.  
`s2-pro`| Legacy| Previous-generation S2 model. Open weights under the [Fish Audio Research License](https://huggingface.co/fishaudio/s2-pro/blob/main/LICENSE.md).  
`s1`| Deprecated, retiring December 31, 2026| 4 billion parameters, 0.008 WER, `(parenthesis)` emotion tags. After retirement, requests for `s1` are served by `s3-pro`. See [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1).  
`transcribe-1-pro`| Legacy| Recordings with speakers and audio tags. Followed by `transcribe-2-pro`.  
`transcribe-stream-1`| Legacy| Live audio with turn detection. The realtime endpoint’s default when no model is named. Followed by `transcribe-stream-2`.  
`transcribe-1`| Deprecated, retiring December 31, 2026| Short recordings. Serves speech-to-text requests whose `model` header is missing or not an exact match. After retirement, those requests are served by `transcribe-2-pro`. See [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1).  
  
Full specifications, languages, and control syntax: [Legacy Models](https://docs.fish.audio/developer-guide/models-pricing/models/legacy), including [Transcribe 1](https://docs.fish.audio/developer-guide/models-pricing/models/legacy#transcribe-1). Retirement dates: [Model Deprecations](https://docs.fish.audio/developer-guide/models-pricing/deprecations).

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/models-pricing/models-overview.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/models-pricing/models-overview)

[Skills for coding agents](https://docs.fish.audio/developer-guide/resources/coding-agents)[S3 Pro](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro)
