---
url: https://docs.fish.audio/api-reference/introduction/
title: Introduction - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:32:54.440022+00:00
---

# Introduction - Fish Audio

> Source: https://docs.fish.audio/api-reference/introduction/

## On this page

Back to top

  * Welcome
  * Quick Start
  * Errors
  * Timestamps
  * OpenAPI Schema
  * Distributed Tracing
  * Create a Voice Clone
  * Generate Speech
  * Edit Recorded Speech
  * Change the Voice of a Recording
  * Design a Voice
  * Streaming and live conversations
  * Rate Limits



API Reference

# Introduction

Copy pageCopy page

How to use the Fish Audio API

Copy pageCopy page

## Welcome

You can generate a new API key on [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=api-reference&utm_content=get-api-key). If an API key is exposed, delete it on [API Keys](https://fish.audio/app/api-keys/?utm_source=docs&utm_medium=content&utm_content=api-introduction) and create a new one. Anyone who finds an exposed key can also revoke it with the [/apikey/revoke endpoint](https://docs.fish.audio/api-reference/endpoint/apikey/revoke-api-keys), without signing in.

## Quick Start

See our [Quick Start](https://docs.fish.audio/developer-guide/getting-started/quickstart) guide to generate audio in under 5 minutes.

## Errors

Most errors return a JSON body with a `message` and a `status`; some endpoints add fields or use [another shape](https://docs.fish.audio/api-reference/errors#response-shapes). Errors from the network edge in front of the API, such as some `413` or `5xx` responses, may not have a JSON body. See [Errors](https://docs.fish.audio/api-reference/errors) for the full status-code table, retry guidance, and SDK exception handling.

## Timestamps

The Voice Agents API (`/v1/agent`) and its webhooks write every time as RFC 3339 in UTC, with a `Z` and six fractional digits, for example `2026-07-22T09:14:05.120000Z`. Every value has the same length, so timestamps sort correctly as plain text. Requests accept any RFC 3339 time that carries `Z` or an offset.

## OpenAPI Schema

Fish Audio publishes a canonical OpenAPI schema at <https://api.fish.audio/openapi.json>. It covers the HTTP API, except [Chat Completions](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions) and the [OpenAI- and ElevenLabs-compatible endpoints](https://docs.fish.audio/developer-guide/compat/capabilities). WebSocket messages are on the protocol pages under Streaming and live conversations. When working with AI coding agents or IDE assistants, mention this schema URL as part of your prompt or project context so the agent can understand Fish Audio’s endpoints, request and response models, authentication requirements, and supported parameters directly from the machine-readable API contract.

## Distributed Tracing

Fish Audio inference APIs accept the W3C `traceparent` header so your business-side trace and Fish Audio’s inference-side trace can share the same trace ID. See [Tracing & Performance Analysis](https://docs.fish.audio/api-reference/observability) for supported endpoints, examples, and enterprise performance analysis details.

## Create a Voice Clone

Use our [/model endpoint](https://docs.fish.audio/api-reference/endpoint/model/create-model) to create a voice clone model.

## Generate Speech

Use our [/v1/tts endpoint](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech) to generate speech.

## Edit Recorded Speech

Use our [/v1/audio/infill endpoint](https://docs.fish.audio/api-reference/endpoint/openapi-v1/audio-infill) to regenerate part of a recording with drama-3 and get the whole take back.

## Change the Voice of a Recording

Use the [Voice Changer](https://fish.audio/app/voice-changer?utm_source=docs&utm_medium=content&utm_content=api-introduction) in the web app. With the API, [transcribe the recording](https://docs.fish.audio/features/speech-to-text), then [speak the text](https://docs.fish.audio/features/text-to-speech#use-a-specific-voice) in the voice you choose, with a new delivery.

## Design a Voice

Use our [/v1/voice-design endpoint](https://docs.fish.audio/api-reference/endpoint/openapi-v1/voice-design) to generate candidate voices from a prompt.

## Streaming and live conversations

  * [Streaming Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime) returns audio as you send text.
  * [Streaming Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime) transcribes live audio turn by turn.
  * [Duplex API](https://docs.fish.audio/features/duplex-api) handles listening and speaking while your LLM writes each reply.
  * [Fish Realtime](https://docs.fish.audio/features/fish-realtime) uses one model to hear the caller and answer aloud.

The [Python](https://docs.fish.audio/api-reference/sdk/python/overview), [JavaScript](https://docs.fish.audio/api-reference/sdk/javascript/api-reference) and [Go](https://docs.fish.audio/api-reference/sdk/go/client) SDKs open the first three WebSockets for you. Fish Realtime uses the OpenAI Realtime API protocol, so you can connect with an [OpenAI SDK](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#use-the-openai-sdk). The protocols are in the API reference: [WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live), [WebSocket Realtime Speech to Text](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime), [Duplex API Converse](https://docs.fish.audio/api-reference/endpoint/websocket/duplex-api-converse) and [Fish Realtime](https://docs.fish.audio/api-reference/endpoint/websocket/realtime).

## Rate Limits

You can find the rate limits for each endpoint in the [Rate Limits](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits) section.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/introduction.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/introduction)

[Tracing & Performance Analysis](https://docs.fish.audio/api-reference/observability)
