---
url: https://docs.fish.audio/features/fish-realtime/
title: Fish Realtime - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:20.704293+00:00
---

# Fish Realtime - Fish Audio

> Source: https://docs.fish.audio/features/fish-realtime/

## On this page

Back to top

  * First call
  * Capabilities
  * Architecture
  * Pricing
  * Other ways to build a voice agent
  * More



Build a Voice Agent

# Fish Realtime

Copy pageCopy page

Realtime1-Mini is an AI model that listens and speaks at once, voice to voice (full-duplex speech-to-speech). One account and one API key cover listening, thinking (the LLM), and speaking. Use it two ways with the OpenAI SDKs.

Copy pageCopy page

Compare| Realtime API Like a phone call: the line stays open, and the caller can talk over the agent| Chat Completions Like trading voice messages: your app sends what the caller said, one reply comes back  
---|---|---  
Use it when| Your app streams the live call to the model; so does the [Fish Audio plugin for LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit)| Your voice agent tool already decides turns: LiveKit Agents, [Pipecat](https://docs.fish.audio/features/choose-voice-agent#fish-realtime) or Vapi through their OpenAI-compatible LLM; Retell through your custom LLM server  
Who decides the caller has finished turn detection| The model (by default); the caller can interrupt| You or your voice agent tool  
Who remembers the conversation| Fish Audio, during the call; you can’t choose where an added message goes| You: resend the conversation each request; you can insert memory between earlier turns  
Audio| Both directions at once| A recording of the caller in; speech or text back  
Connection for developers| One WebSocket, open for the whole call `wss://api.fish.audio/v1/realtime?model=realtime-1-mini`| One HTTP request per reply `POST /v1/chat/completions`  
Price| $1.20 per hour connected| By usage (tokens of text and audio), about $1.20 per hour of a typical multi-turn call  
Start| [Quickstart →](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#quickstart)| [Quickstart →](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions#quickstart)  
  
Fish Audio does it You do it

## First call

`pip install "openai[realtime]>=3.25"`, set `FISH_API_KEY`, and run one:

  * Realtime API

  * Chat Completions



    
    
    import asyncio
    import base64
    import os
    
    from openai import AsyncOpenAI
    
    
    async def main():
        client = AsyncOpenAI(
            api_key=os.environ["FISH_API_KEY"],
            base_url="https://api.fish.audio/v1",
        )
        async with client.realtime.connect(model="realtime-1-mini") as conn:
            await conn.session.update(
                session={
                    "type": "realtime",
                    "instructions": "Greet the caller in one short sentence.",
                }
            )
            await conn.response.create()  # the agent speaks first
            with open("reply.pcm", "wb") as reply:  # 16-bit PCM, mono, 24 kHz
                async for event in conn:
                    if event.type == "response.output_audio.delta":
                        reply.write(base64.b64decode(event.delta))
                    elif event.type == "response.output_audio_transcript.delta":
                        print(event.delta, end="", flush=True)
                    elif event.type == "error":
                        raise SystemExit(event.error.message)
                    elif event.type == "response.done":
                        if event.response.status != "completed":
                            raise SystemExit(event.response.status)
                        break
                else:
                    raise SystemExit("closed before the response completed")
    
    
    asyncio.run(main())
    
    
    
    import base64
    import os
    
    from openai import OpenAI
    
    client = OpenAI(
        api_key=os.environ["FISH_API_KEY"],
        base_url="https://api.fish.audio/v1",
    )
    completion = client.chat.completions.create(
        model="realtime-1-mini",
        modalities=["text", "audio"],
        # A Fish Audio voice ID, or an OpenAI voice name for the default voice
        audio={"voice": "alloy", "format": "wav"},
        messages=[{"role": "user", "content": "Greet me in one short sentence."}],
    )
    audio = completion.choices[0].message.audio
    print(audio.transcript)
    with open("reply.wav", "wb") as f:
        f.write(base64.b64decode(audio.data))
    

To speak with it yourself, [talk to Fish Realtime in a browser](https://docs.fish.audio/features/fish-realtime-browser): one page and one small server.

## Capabilities

Capability| Realtime API| Chat Completions  
---|---|---  
Direct audio understanding| Caller audio goes straight to the model; no transcription step.  
Turn detection and barge-in| Hears when the caller is done, lets them talk over the agent (barge-in), ignores “mm-hm” (backchannels). Manual: `turn_detection: null`.| —  
Custom Fish Audio voices (32-hex ID, cloned and designed included)| In `session.update`| In `audio.voice`, required; an OpenAI voice name plays the default voice  
System prompt (stored memory can go here)| `instructions` in `session.update`| A `system` message at the start of `messages`  
Function calling (JSON-schema tools)| In `session.update`; reply with `function_call_output`. Forced `tool_choice` acts as `"auto"`.| Standard `tools`; reply with a `tool` message next request. Forced `tool_choice`: `400`.  
Protocol| OpenAI Realtime GA event names; existing clients need minimal changes| OpenAI Chat Completions; some parameters [refused or ignored](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions#request-parameters)  
Audio in| Raw PCM16, 8–48 kHz; phone-line G.711 μ-law / A-law, 8 kHz| WAV files, 8–192 kHz; 0.1 s minimum per clip, 300 s per request  
Output| Speech and transcript, or text only (`output_modalities: ["text"]`); optional caller transcript (`audio.input.transcription`)| Text (default), or text and 24 kHz speech (`modalities: ["text", "audio"]`): `pcm16` streamed, `wav` whole  
Limits| 240 KiB per server event; tool results within 120 s| 32 MiB body; ~65,000-token context; 8,192 completion tokens; 300 s timeout  
Concurrency| One [concurrency slot](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#concurrent-request-limits) per open connection or in-flight request  
Authentication| Server: `Authorization: Bearer YOUR_FISH_API_KEY`; [scoped keys](https://docs.fish.audio/developer-guide/getting-started/api-keys-and-scopes) need `realtime:write`, Classic keys include it. Browser or mobile: a short-lived `ek-fish-` [ephemeral token](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens) (a temporary key), never your API key.  
  
## Architecture

  * Realtime API

  * Chat Completions




## Pricing

  * **Realtime API** : $0.00033333 per second from `session.created` to close, rounded up to a whole second once per session; connections that fail before `session.created` are free.
  * **Chat Completions** , [per 1M tokens](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions#pricing): $1.00 uncached text input, $0.15 cached input (earlier turns sent again), $8.00 uncached audio input, $3.00 text output including reasoning, $20.00 audio output.



## Other ways to build a voice agent

Option| Listen| Think| Speak| Phone and hosting  
---|---|---|---|---  
**[Agent Platform](https://docs.fish.audio/agents/overview)** [From $0.065 / min](https://docs.fish.audio/agents/pricing) (standard rate) ListenThinkSpeakPhone and hosting| Fish Audio hosts it all. Use our LLM or bring your own.  
**[Fish Realtime](https://docs.fish.audio/features/fish-realtime)** $1.20 / session hour ListenThinkSpeakPhone and hosting| Fish Audio: one speech-to-speech model| You  
**[Duplex API](https://docs.fish.audio/features/duplex-api)** $1.00 / session hour One connection. Turn‑taking included. ListenThinkSpeakPhone and hosting| Fish AudioYour LLMFish Audio| You  
**Your own pipeline** [Billed per API](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits) Three APIs you connect. ListenThinkSpeakPhone and hosting| [Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime)| Your LLM| [Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime)| You  
  
If you only need OpenAI-compatible text to speech and speech to text without a conversational agent or turn detection, see the [OpenAI-compatible Realtime endpoint](https://docs.fish.audio/developer-guide/compat/realtime-protocol) (`/compat/v1/realtime`).

## More

## Realtime Mode in Agents

Hosted agents with telephony and monitoring.

## Benchmarks and demo calls

Model page and [launch post](https://fish.audio/blog/fish-audio-realtime1-mini/?utm_source=docs&utm_medium=content&utm_content=fish-realtime).

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/fish-realtime.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/fish-realtime)

[Choose a voice agent](https://docs.fish.audio/features/choose-voice-agent)[Realtime in a browser](https://docs.fish.audio/features/fish-realtime-browser)
