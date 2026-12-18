---
url: https://docs.fish.audio/features/fish-realtime/
title: Fish Realtime - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-18T14:10:27.038643+00:00
---

# Fish Realtime - Fish Audio

> Source: https://docs.fish.audio/features/fish-realtime/

## On this page

Back to top

  * Choosing the right voice product
  * Capabilities
  * Architecture
  * Pricing
  * Next steps



Core Features

# Fish Realtime

Copy pageCopy page

Run a full-duplex speech-to-speech voice agent with Realtime1-Mini over one WebSocket using the OpenAI Realtime API protocol.

Copy pageCopy page

**Fish Realtime** runs **Realtime1-Mini** (`realtime-1-mini`), a full-duplex speech-to-speech voice agent, over a single WebSocket. You stream the caller’s audio in; the model hears the caller directly without a separate speech-to-text step, decides when to speak or yield on interruption, responds in a Fish Audio voice, and invokes the function tools you define. To see benchmark results and try live demo calls, visit the [Fish Audio Realtime1-Mini page](https://fish.audio/realtime1-mini/), or read the [launch announcement](https://fish.audio/blog/fish-audio-realtime1-mini/).

## Choosing the right voice product

Option| Listen| Think| Speak| Phone and hosting  
---|---|---|---|---  
**[Agent Platform](https://docs.fish.audio/agents/overview)** [From $0.0325 / min through Dec 31](https://docs.fish.audio/agents/pricing) ListenThinkSpeakPhone and hosting| Fish Audio hosts it all. Use our LLM or bring your own.  
**[Fish Realtime](https://docs.fish.audio/features/fish-realtime)** $1.20 / session hour ListenThinkSpeakPhone and hosting| Fish Audio: one speech-to-speech model| You  
**[Duplex API](https://docs.fish.audio/features/duplex-api)** $1.00 / session hour One connection. Turn‑taking included. ListenThinkSpeakPhone and hosting| Fish AudioYour LLMFish Audio| You  
**Your own pipeline** [Billed per API](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits) Three APIs you connect. ListenThinkSpeakPhone and hosting| [Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime)| Your LLM| [Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime)| You  
  
No backend yet? Start with [Agent Platform](https://docs.fish.audio/agents/overview). Already have an LLM app? Start with the [Duplex API](https://docs.fish.audio/features/duplex-api).

If you only need OpenAI-compatible text to speech and speech to text without a conversational agent or turn detection, see the [OpenAI-compatible Realtime endpoint](https://docs.fish.audio/developer-guide/compat/realtime-protocol) (`/compat/v1/realtime`).

## Capabilities

Capability| How it works  
---|---  
Direct audio understanding| The model processes caller audio directly—no intermediate transcription step is required between the caller and the model.  
Turn detection and barge-in| The model decides when the caller has finished, when they interrupt, and which short acknowledgements (such as “mm-hm”) are not interruptions. You can also switch to manual turn commits (`turn_detection: null`).  
Custom Fish Audio voices| Select any 32-hex Fish Audio voice reference ID in `session.update`, including cloned and designed voices.  
Function calling| Declare JSON-schema function tools in `session.update`. Fish Realtime emits tool call events; your backend executes the tools and returns `function_call_output`.  
OpenAI Realtime GA protocol| Uses OpenAI Realtime GA event names (`session.update`, `input_audio_buffer.append`, `response.output_audio.delta`, and so on) so existing Realtime clients require minimal changes.  
Flexible audio and text modes| Supports PCM16 (8–48 kHz), G.711 μ-law / A-law (8 kHz), optional asynchronous caller transcription (`audio.input.transcription`), and text-only output (`output_modalities: ["text"]`).  
  
## Architecture

Open one WebSocket connection per conversation to `wss://api.fish.audio/v1/realtime?model=realtime-1-mini`.

  * **Server-to-server** : authenticate the WebSocket upgrade with `Authorization: Bearer YOUR_FISH_API_KEY`. Scoped API keys require the `realtime:write` scope; Classic API keys include it automatically (see [API Key Types, Scopes, and Spend Limits](https://docs.fish.audio/developer-guide/getting-started/api-keys-and-scopes)).
  * **Browser or mobile clients** : never embed your long-lived API key in client code. Mint a short-lived `ek-fish-` credential from your backend using [Ephemeral Tokens](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens).



## Pricing

  * **WebSocket (`wss://api.fish.audio/v1/realtime`)**: `realtime-1-mini` costs $1.20 per session hour ($0.00033333 per second), billed from `session.created` until the WebSocket closes (rounded up to the next whole second once per session). Connections that fail before `session.created` are not billed.
  * **Chat Completions (`POST /v1/chat/completions`)**: use `realtime-1-mini` with any OpenAI SDK and pay per token ($1.00 / 1M uncached text input, $0.15 / 1M cached prefix input, $8.00 / 1M uncached audio input, $3.00 / 1M text output including reasoning, $20.00 / 1M audio output—about $1.20 per call-hour on typical multi-turn voice calls). See [Chat Completions (Realtime1-Mini)](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions).



## Next steps

## WebSocket API Reference & Quickstart

Run the Python and Node.js quickstarts and inspect the full session schema, client/server events, and differences from OpenAI Realtime.

## Chat Completions API Reference

Call `realtime-1-mini` via `POST /v1/chat/completions` with any OpenAI SDK, automatic prefix caching, and 5-bucket per-token pricing.

## Realtime Mode in Agents

Use `realtime-1-mini` inside Fish Audio Agents with built-in telephony, knowledge bases, and monitoring.

## Ephemeral Tokens

Mint time-limited session tokens for browser and mobile Realtime clients.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/fish-realtime.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/fish-realtime)

[Duplex API](https://docs.fish.audio/features/duplex-api)[Voice Design](https://docs.fish.audio/features/voice-design)
