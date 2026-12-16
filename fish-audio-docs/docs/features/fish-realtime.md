---
url: https://docs.fish.audio/features/fish-realtime/
title: Fish Realtime - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T03:02:49.483231+00:00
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

**Fish Realtime** runs **Realtime1-Mini** (`realtime-1-mini`), a full-duplex speech-to-speech voice agent, over a single WebSocket. You stream the caller’s audio in; the model hears the caller directly without a separate speech-to-text step, decides when to speak or yield on interruption, responds in a Fish Audio voice, and invokes the function tools you define. To see benchmark results and try live demo calls, visit the [Fish Audio Realtime1-Mini page](https://fish.audio/realtime1-mini/).

## Choosing the right voice product

Product| Best for| Model / protocol  
---|---|---  
**Fish Realtime**|  End-to-end speech-to-speech voice agents over a single WebSocket with minimal integration work| `realtime-1-mini` over OpenAI Realtime API (GA) WebSocket (`wss://api.fish.audio/v1/realtime`)  
[Duplex API](https://docs.fish.audio/features/duplex-api)| Bringing your own text or audio-native LLM while letting Fish handle turn detection, interruptions, and `live-3` speech| `live-3` over MessagePack WebSocket (`wss://api.fish.audio/v1/duplex/converse`)  
[Fish Audio Agents](https://docs.fish.audio/agents/overview)| Managed voice agents with configuration, telephony, testing, monitoring, and [realtime mode](https://docs.fish.audio/agents/build/realtime-mode)| Managed platform (supports `realtime-1-mini` and `live-3`)  
  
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

`realtime-1-mini` costs $1.20 per session hour ($0.00033333 per second), billed from `session.created` until the WebSocket closes (rounded up to the next whole second once per session). Connections that fail before `session.created` are not billed.

## Next steps

## API Reference & Quickstart

Run the Python and Node.js quickstarts and inspect the full session schema, client/server events, and differences from OpenAI Realtime.

## Realtime Mode in Agents

Use `realtime-1-mini` inside Fish Audio Agents with built-in telephony, knowledge bases, and monitoring.

## Ephemeral Tokens

Mint time-limited session tokens for browser and mobile Realtime clients.

## Duplex API

Bring your own LLM with `live-3` turn detection, backchannels, and streamed speech.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/fish-realtime.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/fish-realtime)

[Duplex API](https://docs.fish.audio/features/duplex-api)[Voice Design](https://docs.fish.audio/features/voice-design)
