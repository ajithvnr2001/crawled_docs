---
url: https://docs.fish.audio/developer-guide/getting-started/migration/
title: Migrate to Fish Audio - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:59.885135+00:00
---

# Migrate to Fish Audio - Fish Audio

> Source: https://docs.fish.audio/developer-guide/getting-started/migration/

## On this page

Back to top

  * From a framework
  * Speech to text
  * Models
  * Voices
  * Going further



Get Started

# Migrate to Fish Audio

Copy pageCopy page

Pick the provider your code calls today: OpenAI, OpenRouter, ElevenLabs, or Groq. Each has one Fish Audio base URL and one guide.

Copy pageCopy page

Keep the SDK your code uses today: set its base URL to Fish Audio and pass your [Fish Audio API key](https://docs.fish.audio/developer-guide/getting-started/api-key) as its key. Then follow the guide for your provider; it covers text to speech, speech to text, and what behaves differently.

Your SDK| Base URL| Guide  
---|---|---  
OpenAI| `https://api.fish.audio/compat/v1`| [Migrate from OpenAI](https://docs.fish.audio/developer-guide/compat/migrate-from-openai)  
OpenRouter| `https://api.fish.audio/compat/api/v1`| [Migrate from OpenRouter](https://docs.fish.audio/developer-guide/compat/migrate-from-openrouter)  
ElevenLabs| `https://api.fish.audio/compat/elevenlabs`| [Migrate from ElevenLabs](https://docs.fish.audio/developer-guide/compat/migrate-from-elevenlabs)  
Groq| `https://api.fish.audio/compat`| [Migrate from Groq](https://docs.fish.audio/developer-guide/compat/migrate-from-groq)  
  
With the ElevenLabs Python SDK, update to `elevenlabs` 2.67.0 or later before you set your Fish Audio key: some earlier releases don’t use the base URL for realtime text to speech. Moving an ElevenLabs voice agent? Agents need the Fish Audio SDK; [Voice agents](https://docs.fish.audio/developer-guide/compat/migrate-from-elevenlabs#voice-agents) maps each call. The guides read the key from the `FISH_API_KEY` environment variable:
    
    
    export FISH_API_KEY="your_api_key"
    

## From a framework

Frameworks that speak the OpenAI protocol work the same way: point them at `/compat/v1`:

LangChain

Vercel AI SDK
    
    
    import base64
    import os
    from langchain_openai import ChatOpenAI
    
    llm = ChatOpenAI(
        base_url="https://api.fish.audio/compat/v1",
        api_key=os.environ["FISH_API_KEY"],
        model="fish-audio/s3-pro",
        model_kwargs={"modalities": ["text", "audio"],
                      "audio": {"voice": "9a9cf47702da476aa4629e2506d4a857", "format": "mp3"}},
    )
    
    resp = llm.invoke("Hello from Fish Audio!")
    audio = base64.b64decode(resp.additional_kwargs["audio"]["data"])
    open("hello.mp3", "wb").write(audio)
    
    
    
    import { experimental_generateSpeech as generateSpeech } from "ai";
    import { createOpenAI } from "@ai-sdk/openai";
    import fs from "node:fs";
    
    // Without this check, the SDK would send your OPENAI_API_KEY to Fish Audio.
    if (!process.env.FISH_API_KEY) throw new Error("Set FISH_API_KEY to your Fish Audio API key.");
    const openai = createOpenAI({
      baseURL: "https://api.fish.audio/compat/v1",
      apiKey: process.env.FISH_API_KEY,
    });
    
    const { audio } = await generateSpeech({
      model: openai.speech("fish-audio/s3-pro"),
      text: "Hello from Fish Audio!",
      voice: "9a9cf47702da476aa4629e2506d4a857", // Hannah, a public English voice
      outputFormat: "mp3",
    });
    fs.writeFileSync("hello.mp3", audio.uint8Array);
    

Building a voice agent with Pipecat or LiveKit? Fish Audio has native integrations for [Pipecat](https://docs.fish.audio/developer-guide/integrations/pipecat) and [LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit).

## Speech to text

Each guide shows the transcription call for its SDK. On every protocol, with `fish-audio/transcribe-2-pro` or `fish-audio/transcribe-1-pro`, the transcript text comes back as the model writes it, including inline [speaker markers](https://docs.fish.audio/features/speech-to-text#speaker-markers) such as `<|speaker:0|>` and cues such as `[laughter]`. On the ElevenLabs protocol, `tag_audio_events=false` leaves out the cues, and `diarize=false` does not remove the markers.

Set `X-Fish-*` headers on each synthesis request (for example `extra_headers` or `request_options` in Python), not as a client’s default headers. On a transcription request, synthesis-only headers such as `X-Fish-Latency` are ignored and, except on OpenAI Realtime sessions, listed in the `Fish-Ignored-Headers` response header. See [Compatibility](https://docs.fish.audio/developer-guide/compat/capabilities#on-transcription-requests).

## Models

Model| What it is  
---|---  
`fish-audio/s3-pro`| Multilingual TTS with voice cloning and lower latency (recommended)  
`fish-audio/s3-pro-free`| S3 Pro at no cost under fair-use limits, for testing and prototyping  
`fish-audio/drama-3`| Expressive TTS you direct line by line, for content and entertainment; not with timestamps (ElevenLabs `with-timestamps`, `sync_alignment=true`) or on `/v1/tts/live`  
`fish-audio/s2.1-pro`| Production multilingual TTS with voice cloning (legacy)  
`fish-audio/s2-pro`| Expressive TTS for narration and multi-speaker content (legacy)  
`fish-audio/s1`| Multilingual TTS (deprecated; retires December 31, 2026, then served by `s3-pro`)  
`fish-audio/transcribe-2-pro`| Speech-to-text for recordings, with speakers and audio tags (recommended)  
`fish-audio/transcribe-1-pro`| Speech-to-text for recordings, with speakers and audio tags (legacy; followed by `transcribe-2-pro`)  
`fish-audio/transcribe-1`| Multilingual speech-to-text with word-level timestamps (deprecated; retires December 31, 2026, then served by `transcribe-2-pro`)  
  
`transcribe-1` needs no language hint. The `language` field in a transcription response echoes what you sent: empty when you sent none, never a detection result (the [ElevenLabs protocol](https://docs.fish.audio/developer-guide/compat/migrate-from-elevenlabs#speech-to-text) echoes `language_code` the same way). For speaker labels, long recordings, and inline emotion cues, use [`transcribe-2-pro`](https://docs.fish.audio/features/speech-to-text) on each protocol’s transcription endpoint: send `model="fish-audio/transcribe-2-pro"` on the OpenAI protocol, or `model_id="fish-audio/transcribe-2-pro"` with `diarize=true` on the ElevenLabs protocol to get a speaker on every word.

## Voices

For the same voice on every call, pass a **voice ID** : browse the [Voice Library](https://docs.fish.audio/overview/platform) and copy the id of any voice, or make your own with [Voice Cloning](https://docs.fish.audio/features/voice-cloning) or [Voice Design](https://docs.fish.audio/overview/platform/create-voice/voice-design). `voice=""` (OpenAI, OpenRouter, Groq) and `voice_id="default"` (ElevenLabs) leave the voice to the model. Vendor preset names (`nova`, `echo`, `Rachel`, …) don’t exist here.
    
    
    # OpenAI / OpenRouter / Groq
    voice="9a9cf47702da476aa4629e2506d4a857"
    # ElevenLabs
    voice_id="9a9cf47702da476aa4629e2506d4a857"
    

## Going further

Wondering whether an option you rely on is supported? See [Compatibility](https://docs.fish.audio/developer-guide/compat/capabilities). Starting fresh instead? The [native API](https://docs.fish.audio/api-reference/introduction) and [official SDK](https://docs.fish.audio/developer-guide/sdk-guide/quickstart) expose every Fish Audio capability directly.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/getting-started/migration.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/getting-started/migration)

[Quick Start](https://docs.fish.audio/developer-guide/getting-started/quickstart)[Changelog](https://docs.fish.audio/developer-guide/getting-started/changelog)
