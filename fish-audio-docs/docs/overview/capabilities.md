---
url: https://docs.fish.audio/overview/capabilities/
title: Overview - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T03:02:49.294626+00:00
---

# Overview - Fish Audio

> Source: https://docs.fish.audio/overview/capabilities/

## On this page

Back to top

  * Core features
  * Also in the web app
  * Models
  * Pick your path



Get Started

# Overview

Copy pageCopy page

Everything Fish Audio can do, and how to build with it

Copy pageCopy page

Fish Audio is a voice AI platform. Use the [web app](https://docs.fish.audio/overview/platform) in your browser or the [CLI](https://docs.fish.audio/cli/quickstart) in your terminal. To integrate Fish Audio into an application, use the [REST API](https://docs.fish.audio/api-reference/introduction), [SDK](https://docs.fish.audio/developer-guide/sdk-guide/quickstart), or, over WebSocket, the [Duplex API](https://docs.fish.audio/features/duplex-api) and [Fish Realtime](https://docs.fish.audio/features/fish-realtime).

## Core features

## Text to Speech

Convert text into lifelike speech with the `s3-pro`, `drama-3`, `s2.1-pro`, `s2-pro`, and deprecated `s1` models.

## Realtime Text to Speech

Stream speech as it generates, for voice agents and live apps.

## Speech to Text

Transcribe recordings with `transcribe-2-pro`: multi-speaker conversations, long recordings, emotion and sound tags, key terms, and optional timestamps.

## Realtime Speech to Text

Transcribe live audio turn by turn with `transcribe-stream-2`, with turn detection for voice agents.

## Duplex API

Build full-duplex voice agents with `live-3` over a WebSocket API or `fa duplex converse` in the CLI (not yet in the web app or SDKs): turn detection, backchannels, interruption handling, and streamed speech.

## Fish Realtime

Run a speech-to-speech voice agent with `realtime-1-mini` over one WebSocket, using the OpenAI Realtime API protocol: the model hears the caller directly, takes turns, and calls your function tools.

## Voice Design

Create a new voice from a text description with `voice-design-1`. No voice actor, consent, or cloning needed.

## Voice Cloning

Clone a voice instantly from a clip, or train a persistent model.

## Also in the web app

These run in the browser, no code required. See the [Platform guide](https://docs.fish.audio/overview/platform).

## Professional Voice Clone

Clone a real, verified voice at studio quality, then release it.

## Voice Design in the web app

Design a voice from a plain-text description in your browser. Best for original characters.

## Voice Changer

Transform existing audio into a different voice.

## Story Studio

Produce multi-speaker, long-form audio: audiobooks and narration.

## Music & Sound Effects

Generate music and cinematic sound effects from a prompt.

## Audio Separation

Split audio into stems, and related processing utilities.

## Models

These text-to-speech models power most capabilities:

  * **`s3-pro`** : the recommended model. Tied for #1 overall on the Artificial Analysis Speech Arena, with lower latency than S2.1-Pro, TTFA, DPA, and ZDR guarantees available under an enterprise agreement, and the same `[bracket]` natural-language control and multi-speaker dialogue as the S2 models, plus paired scoped tags such as `<whisper>…</whisper>`.
  * **`s3-pro-free`** : the same model at $0 for testing, prototyping, and development, under fair-use limits and without the TTFA, DPA, and ZDR guarantees available for `s3-pro` under an enterprise agreement.
  * **`drama-3`** : built for voice direction and content creation, with plain-language directions, sounds and pauses, and paired scoped tags such as `<whisper>…</whisper>`. See [Drama 3](https://docs.fish.audio/features/text-to-speech/drama-3).
  * **Live 3** (`live-3`): full-duplex speech model for voice agents. Available on the [Duplex API](https://docs.fish.audio/features/duplex-api) (`wss://api.fish.audio/v1/duplex/converse`, 8 languages, $1.00 / session hour) and on the [Fish Audio Agent Platform](https://docs.fish.audio/agents/overview) (`voice.engine: "live3"`, the same 8 languages), where it is the default for new agents.
  * **Realtime1-Mini** (`realtime-1-mini`): speech-to-speech model for voice agents. It hears the caller’s audio directly, with no speech-to-text step, and answers in a Fish Audio voice. Available on [Fish Realtime](https://docs.fish.audio/api-reference/endpoint/websocket/realtime) (`wss://api.fish.audio/v1/realtime`, $1.20 / session hour) and in the Agent Platform’s [realtime mode](https://docs.fish.audio/agents/build/realtime-mode) (preview).
  * **`s2.1-pro`** : improved quality, latency, and throughput over S2-Pro, with TTFA and DPA guarantees available under an enterprise agreement.
  * **`s2-pro`** : the previous-generation S2 model, with multi-speaker and natural-language expression control.
  * **`s1`** : the previous generation, with `(parenthesis)` emotion tags. S1 is deprecated and will be retired on December 31, 2026. After that date, requests that specify `s1` are served by `s3-pro`. See [Migrate from S1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-s1).

For speech to text, select the model with the `model` header on `POST /v1/asr`:

  * **`transcribe-2-pro`** : the recommended model, with the same request fields and response format as `transcribe-1-pro`, plus language hints, written or spoken numbers, a verbatim option, and key terms. Send `model: transcribe-2-pro` explicitly. See [Transcribe 2](https://docs.fish.audio/developer-guide/models-pricing/models/transcribe-2).
  * **`transcribe-1-pro`** : the previous Pro model, for everything from short clips to multi-speaker conversations (speaker markers and speaker turns) and long recordings, with inline emotion cues. Send `model: transcribe-1-pro` explicitly.
  * **`transcribe-1`** (deprecated, retiring December 31, 2026): general transcription of short recordings. A request whose `model` header is missing or not an exact match is served by this model; after retirement, by `transcribe-2-pro`. See [Migrate from transcribe-1](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1).

To transcribe live audio, `transcribe-stream-2` (recommended) and `transcribe-stream-1` (the default when no model is named) stream transcripts turn by turn over a WebSocket, with turn detection for voice agents. They are available through the API; see [Realtime Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime). To create a new voice from a text description, use `voice-design-1` on `POST /v1/voice-design`; see [Voice Design](https://docs.fish.audio/features/voice-design). See [Models Overview](https://docs.fish.audio/developer-guide/models-pricing/models-overview) and the [S3 Pro model card](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro) for the full lineup and languages, and [Speech to Text](https://docs.fish.audio/features/speech-to-text#input-audio) for transcription formats and limits.

## Pick your path

## Use the web app

No code: generate audio, clone voices, and produce projects in your browser.

## Use the CLI

Synthesize speech, transcribe audio, and manage Voice Agents from your terminal or CI with `fa`.

## Build with the SDK

The Python library for your application.

## Call the API

Raw REST and WebSocket endpoints for any language.

## Use your AI coding agent

Install the Fish Audio skill so your agent writes correct code.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/overview/capabilities.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/overview/capabilities)

[Get Your API Key](https://docs.fish.audio/developer-guide/getting-started/api-key)
