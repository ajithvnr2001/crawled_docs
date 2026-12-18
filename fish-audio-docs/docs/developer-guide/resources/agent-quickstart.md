---
url: https://docs.fish.audio/developer-guide/resources/agent-quickstart/
title: Coding Assistant Quickstart - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-18T14:10:28.436601+00:00
---

# Coding Assistant Quickstart - Fish Audio

> Source: https://docs.fish.audio/developer-guide/resources/agent-quickstart/

## On this page

Back to top

  * Install options
  * Next steps
  * For autonomous agents & RAG pipelines



Get Started

# Coding Assistant Quickstart

Copy pageCopy page

Build with Fish Audio using your AI coding assistant: install the skill and start prompting in a minute

Copy pageCopy page

To run commands directly from a terminal, start with the [Fish Audio CLI](https://docs.fish.audio/cli/quickstart) and its [offline command and API catalog](https://docs.fish.audio/cli/reference). Install the Fish Audio **agent skill** and your coding agent (Claude Code, Cursor, Codex, and others) writes correct, current Fish Audio code: right method names, units, and error types, instead of guessing. Here’s the fastest path.

1

Install the skill
    
    
    npx skills add https://docs.fish.audio
    

This installs the Fish Audio skills (a canonical copy in `.agents/skills/`, with symlinks for Claude Code and Cursor). Run `npx skills update` later to refresh them.

## fish-audio-sdk

Python (`fish-audio-sdk`) and JavaScript (`fish-audio`): exact method signatures, sync + async, model selection, and the real exception types.

## fish-audio-api

Raw REST + WebSocket for any language: auth, endpoints, MessagePack/JSON/multipart rules, and the streaming protocol.

## fish-audio-agents

Voice agents over the Agents API: create and publish an agent, reach it in the console, on your own page, or by phone, and read the conversation back.

## fish-audio-cli

Terminal, shell scripts, and CI with `fa` / `fishaudio`: TTS, ASR, voices, dictionaries, audio infill, duplex, Voice Agent drafts/tests, and offline API schemas.

2

Connect the docs MCP (optional)

The skills carry the core rules; the docs MCP lets your agent search every page of these docs as it works, in every project. In Claude Code:
    
    
    claude mcp add --transport http --scope user \
      fish-audio-docs https://docs.fish.audio/mcp
    

For Codex, VS Code, and Cursor, see [Docs MCP](https://docs.fish.audio/developer-guide/resources/coding-agents#docs-mcp).

3

Set your API key

[Create a key](https://docs.fish.audio/developer-guide/getting-started/api-key) and export it; the code your agent writes reads it from the environment:
    
    
    export FISH_API_KEY="your_api_key_here"
    

4

Ask your agent

Prompt in plain language; it uses the correct client, methods, and error types:

## TTS in a cloned voice

“Generate speech with Fish Audio in a cloned voice and save it to a file.”

## Transcribe with timestamps

“Transcribe `speech.wav` with Fish Audio and print the segments.”

## Stream from an LLM

“Stream an LLM’s tokens to Fish Audio TTS over the WebSocket.”

## Raw API, any language

“Call the Fish Audio TTS REST API from Go, no SDK.”

## Build a voice agent

“Build a Fish Audio voice agent that takes orders for my bakery, and give me a browser demo I can talk to.”

## Automate with the CLI

“Use `fa` in a shell script to generate narration with SRT captions and run our Voice Agent test suite in GitHub Actions.”

## Install options

All skills

One skill

Target an agent

List / inspect first
    
    
    npx skills add https://docs.fish.audio
    
    
    
    npx skills add https://docs.fish.audio --skill fish-audio-sdk
    
    
    
    # claude-code, cursor, codex, ...
    npx skills add https://docs.fish.audio -a claude-code
    
    
    
    npx skills add https://docs.fish.audio --list
    

## AI Coding Assistants: full guide

Targeting specific agents, the docs and account MCP servers, and reading the skills before you install.

## Next steps

## Get your API key

Create a key and make your first request.

## Quick Start

Generate your first audio by hand, in any language.

## Text to Speech

Voices, formats, streaming, and the direct API.

## API reference

Endpoints, parameters, and the OpenAPI schema.

## For autonomous agents & RAG pipelines

Not a coding agent installing a skill, but an autonomous agent, RAG pipeline, or crawler? Start from these low-noise, machine-readable entry points:

  * [llms.txt](https://docs.fish.audio/llms.txt): curated documentation index (read this first)
  * [llms-full.txt](https://docs.fish.audio/llms-full.txt): broader context across the whole site
  * [OpenAPI](https://docs.fish.audio/api-reference/openapi.json): REST schemas, parameters, and examples
  * [WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live.md) and [WebSocket Realtime Speech to Text](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime.md): the WebSocket protocols, each page ending with its AsyncAPI schema



Canonical API facts

  * Base API URL: `https://api.fish.audio`
  * Authentication: `Authorization: Bearer <FISH_API_KEY>`
  * TTS model selection: optional `model` header (`s1` (deprecated), `s2-pro`, `s2.1-pro`, `drama-3`, `s3-pro`). Recommended: `s3-pro`, which the server also uses when the header is omitted. S1 is deprecated and will be retired on December 31, 2026. After that date, requests that specify `s1` are served by `s3-pro`
  * Speech to text has separate models for recordings and for live audio, each on its own endpoint (not one model with a streaming mode). A model name sent to the other endpoint is not refused; that endpoint’s default model serves the request instead
  * ASR model selection for recordings: `model` header on `POST /v1/asr` (`transcribe-2-pro`, `transcribe-1-pro`, `transcribe-1`). Recommended: `transcribe-2-pro` (speaker turns, long recordings, emotion cues, key terms); send it explicitly. If the header is missing or not an exact match, the request is served and billed as `transcribe-1` through December 31, 2026, and as `transcribe-2-pro` after that. `transcribe-2-pro` returns the same response format as `transcribe-1-pro` and also takes `text_format`, `verbatim`, and `keyterms`
  * ASR model selection for live audio: `model` header, `?model=`, or the subprotocol pair `"model"`, `"<name>"` on `wss://api.fish.audio/v1/asr/realtime` (`transcribe-stream-2`, `transcribe-stream-1`). Recommended: `transcribe-stream-2` (turn detection for voice agents, live drafts); send it explicitly. Without a model, or with a well-formed name that is not an exact match, the session runs on `transcribe-stream-1`; the SDKs default to `transcribe-stream-2` from Python `fish-audio-sdk` 1.12.0, JavaScript `fish-audio` 0.9.0, and Go `fish-audio-go` 1.6.0. Protocol: [WebSocket Realtime Speech to Text](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime.md)
  * Main REST endpoints: 
    * `POST /v1/tts`
    * `POST /v1/asr`
    * `GET /model`
    * `POST /model`
    * `GET /model/{id}`
    * `PATCH /model/{id}`
    * `DELETE /model/{id}`
  * WebSocket endpoints: 
    * `wss://api.fish.audio/v1/tts/live`: streaming text to speech (`s3-pro`)
    * `wss://api.fish.audio/v1/asr/realtime`: live speech to text (`transcribe-stream-2`)



Retrieval order

  1. Read [llms.txt](https://docs.fish.audio/llms.txt) for the curated documentation index.
  2. Read [llms-full.txt](https://docs.fish.audio/llms-full.txt) when broad site context is needed.
  3. Read [OpenAPI](https://docs.fish.audio/api-reference/openapi.json) for REST schemas, parameters, and examples.
  4. Read [WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live.md) or [WebSocket Realtime Speech to Text](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime.md) for the WebSocket protocols and their AsyncAPI schemas.
  5. Fetch individual `.md` pages only after narrowing to a specific task.



High-value URLs by task

**API specs**

  * [OpenAPI](https://docs.fish.audio/api-reference/openapi.json)
  * [AsyncAPI, WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live.md)
  * [AsyncAPI, WebSocket TTS with Timestamps](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech-live-with-timestamps.md)
  * [AsyncAPI, WebSocket Realtime Speech to Text](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime.md)
  * [API Introduction](https://docs.fish.audio/api-reference/introduction.md)

**Auth & SDK setup**

  * [Python Authentication](https://docs.fish.audio/developer-guide/sdk-guide/python/authentication.md)
  * [JavaScript Authentication](https://docs.fish.audio/developer-guide/getting-started/api-key.md)
  * [Python SDK Overview](https://docs.fish.audio/api-reference/sdk/python/overview.md)
  * [JavaScript SDK Reference](https://docs.fish.audio/api-reference/sdk/javascript/api-reference.md)

**CLI & terminal automation**

  * [CLI Quickstart](https://docs.fish.audio/cli/quickstart.md)
  * [CLI Command & Offline API Reference](https://docs.fish.audio/cli/reference.md)
  * [Voice Agents as Code (`fa agent`)](https://docs.fish.audio/cli/agents.md)
  * [Run Voice Agent Tests in CI](https://docs.fish.audio/cli/ci.md)

**Voice agents**

  * [Agents Quickstart](https://docs.fish.audio/agents/quickstart.md)
  * [Authenticated Sessions](https://docs.fish.audio/agents/deploy/authenticated-sessions.md)
  * [Phone Numbers](https://docs.fish.audio/agents/telephony/phone-numbers.md)

**Core product tasks**

  * [Text to Speech Guide](https://docs.fish.audio/features/text-to-speech.md)
  * [Speech to Text Guide](https://docs.fish.audio/features/speech-to-text.md)
  * [Streaming Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime.md)
  * [Creating Voice Models](https://docs.fish.audio/features/voice-cloning.md)
  * [Emotion Control](https://docs.fish.audio/developer-guide/core-features/emotions.md)
  * [Fine-grained Control](https://docs.fish.audio/developer-guide/core-features/fine-grained-control.md)

**Real-time & integrations**

  * [WebSocket TTS Streaming](https://docs.fish.audio/api-reference/endpoint/websocket/tts-live.md)
  * [Real-time Streaming Best Practices](https://docs.fish.audio/developer-guide/best-practices/real-time-streaming.md)
  * [Streaming Text to Speech (SDK)](https://docs.fish.audio/features/text-to-speech/realtime.md)
  * [LiveKit Integration](https://docs.fish.audio/developer-guide/integrations/livekit.md)
  * [Pipecat Integration](https://docs.fish.audio/developer-guide/integrations/pipecat.md)

**Models, pricing & lifecycle**

  * [Models Overview](https://docs.fish.audio/developer-guide/models-pricing/models-overview.md)
  * [S3 Pro model card](https://docs.fish.audio/developer-guide/models-pricing/models/s3-pro.md)
  * [Pricing & Rate Limits](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits.md)
  * [Model Deprecations](https://docs.fish.audio/developer-guide/models-pricing/deprecations.md)



Task routing

  * **Generate speech** → Quick Start, the Text to Speech guide, and `POST /v1/tts`.
  * **Transcribe a recording** → the Speech to Text guide and `POST /v1/asr` with `model: transcribe-2-pro`.
  * **Transcribe live audio** → Streaming Speech to Text and `wss://api.fish.audio/v1/asr/realtime` with `model: transcribe-stream-2`.
  * **Clone or manage voices** → Creating Voice Models and the `/model` endpoints.
  * **Stream speech from text in real time** → WebSocket TTS Streaming and Streaming Text to Speech.
  * **Pick a model or estimate cost** → Models Overview and Pricing & Rate Limits.
  * **Run terminal commands, scripts, or CI checks** → CLI Quickstart, CLI Command Reference (`fa api show --schema`), and Voice Agents in CI.



Notes for agents

  * Prefer `openapi.json` for machine-readable REST schemas. For a WebSocket endpoint, the AsyncAPI schema is at the end of its page’s `.md` export.
  * Append `.md` to any page URL to fetch the human-authored page as plain Markdown.
  * Some richer pages use interactive MDX widgets. If a fetched page contains UI or component noise, fall back to `llms.txt`, `llms-full.txt`, or the API spec files.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/resources/agent-quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/resources/agent-quickstart)

[Migrate to Fish Audio](https://docs.fish.audio/developer-guide/getting-started/migration)[Changelog](https://docs.fish.audio/developer-guide/getting-started/changelog)
