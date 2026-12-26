---
url: https://docs.fish.audio/features/fix-a-bad-call/
title: Fix a bad call - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:21:28.817825+00:00
---

# Fix a bad call - Fish Audio

> Source: https://docs.fish.audio/features/fix-a-bad-call/

## On this page

Back to top

  * It answers or interrupts itself
  * It cuts people off
  * It stops when the caller says mm-hm
  * It keeps talking when the caller interrupts
  * It hears nothing, and there is no error
  * It takes too long to answer
  * Its voice is choppy, too fast or too slow
  * The call drops
  * Where each setting goes
  * Still wrong? Send us the call



Build a Voice Agent

# Fix a bad call

Copy pageCopy page

When a call with your voice agent goes wrong, find what the caller noticed and what to change.

Copy pageCopy page

What the caller noticed| Often because  
---|---  
It answers or interrupts itself| It hears its own voice  
It cuts people off| It mistakes a pause for the end  
It stops when the caller says mm-hm| It mistakes it for an interruption  
It keeps talking when the caller interrupts| Queued sound still plays  
It hears nothing, and there is no error| The audio format differs  
It takes too long to answer| A long wait, or a slow LLM  
Its voice is choppy, too fast or too slow| Player rate, or too little queued  
The call drops| A time limit, or no audio sent  
[It does not connect](https://docs.fish.audio/api-reference/errors#find-your-error)| API key, credit, too many calls  
  
Each fix depends on [how you built the agent](https://docs.fish.audio/features/choose-voice-agent). The tables shorten setting names; the full paths are in Where each setting goes.

Way| What you built  
---|---  
Agent Platform| Built in the console; Fish Audio runs it  
Fish Realtime| `realtime-1-mini`: one model hears and speaks  
Duplex API| `live-3`: your LLM writes the replies  
Your own pipeline| Speech to text, your LLM, text to speech  
  
## It answers or interrupts itself

[Try headphones](https://docs.fish.audio/features/echo-cancellation#check-that-the-echo-is-gone): if it stops, it was echo.

Way| Change this  
---|---  
Agent Platform| Outbound calls: turn on **Echo guard** , `echo_guard.phone_outbound`  
Every other way| [Cancel the echo](https://docs.fish.audio/features/echo-cancellation) before you send audio  
  
  * [Echo guard](https://docs.fish.audio/agents/build/configuration#echo-guard) covers the agent’s first 3 seconds. It is already on for web and inbound calls.
  * For echo later in the call, use the [Agents SDK](https://docs.fish.audio/agents/deploy/overview) in your app: its echo cancellation is on by default. On a phone call, follow the [phone call steps](https://docs.fish.audio/features/echo-cancellation#phone-calls).



## It cuts people off

Way| Change this  
---|---  
Agent Platform| Speech recognition by Deepgram, and neither Live 3 nor [realtime mode](https://docs.fish.audio/agents/build/realtime-mode): raise [`conversation.response_wait_ms`](https://docs.fish.audio/agents/build/configuration#turn-taking). Otherwise, send us the call  
Fish Realtime| Set `turn_detection.eagerness` to `"low"`; answers come later  
Duplex API| With `turns.transcription` `false`: set [`turns.eagerness`](https://docs.fish.audio/features/duplex-api#audio-only-turns-for-audio-in-llms) to `"low"`. Otherwise, send us the call  
Your own pipeline| Use `"auto"` mode. In `"vad"`, raise `silence_timeout_ms`  
  
## It stops when the caller says mm-hm

Way| Stop the sound only on this event  
---|---  
Agent Platform| Send us the call  
Fish Realtime| `input_audio_buffer.speech_started`  
Duplex API| `reply.interrupted`, [not on an aside](https://docs.fish.audio/features/duplex-api#4-reconcile-interruptions)  
Your own pipeline| `user_turn_taken` in `auto` mode; send [`agent_speaking`](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#agent_speaking)  
  
If “mm-hm” triggers that event, send us the call.

## It keeps talking when the caller interrupts

In your own app, stop playing and empty your sound queue when this event arrives. If it never came, or came late, send us the call.

Way| Look for this  
---|---  
Agent Platform| `interruptible` is `true`; for the greeting, [`first_message_interruptible`](https://docs.fish.audio/agents/build/configuration#interrupting-the-first-message)  
Fish Realtime| `input_audio_buffer.speech_started`  
Duplex API| `reply.interrupted`  
Your own pipeline| `user_turn_taken`; in `vad` and `manual` mode, `speech_start`  
  
On Fish Realtime, leave `turn_detection.interrupt_response` on: with `false`, the event still comes, but the agent talks on. On the Agent Platform, nobody can interrupt a [disclosure](https://docs.fish.audio/agents/build/configuration#disclosure), or the agent’s first 3 seconds while [Echo guard](https://docs.fish.audio/agents/build/configuration#echo-guard) is on. To allow it in those seconds, turn Echo guard off for that kind of call, such as `echo_guard.web_voice: false`.

## It hears nothing, and there is no error

Fish Audio reads your audio in the format you name. MP3 or the 32-bit samples of a browser usually give silence or wrong words, not an error.

Way| Send this  
---|---  
Agent Platform| A microphone that is allowed and [not muted](https://docs.fish.audio/agents/deploy/web-sdk)  
Fish Realtime| 16-bit mono PCM in base64, [default 24000 Hz](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#audio-formats)  
Duplex API| 16-bit mono PCM [in `audio` messages](https://docs.fish.audio/features/duplex-api#1-start-the-session-and-audio-clock)  
Your own pipeline| 16-bit mono PCM [in `audio` messages](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#audio)  
  
To check, save three seconds of the audio you send to a file, before you turn it into base64. Play it at the rate you named, here 16000 Hz, with `ffplay`, which comes with FFmpeg:
    
    
    ffplay -f s16le -ar 16000 -ch_layout mono sent.pcm
    

  * **Noise, or the wrong speed:** the format or the rate is not the one you named. In a browser, [convert the samples to 16-bit](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-transcription#capture-from-a-browser-microphone).
  * **A clear voice:** log every `error` event. The Duplex API and speech to text send one for base64 in an `audio` message; if they keep coming, the Duplex API closes with `4400`.
  * **A clear voice and no`error`:** send us the call.



## It takes too long to answer

Way| Change this  
---|---  
Agent Platform| High [`llm_ms`](https://docs.fish.audio/agents/monitor/conversation-history#turn-latency): use a faster LLM  
Fish Realtime| [Play each piece as it arrives](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#playing-the-agent%E2%80%99s-audio); remove `eagerness: "low"`  
Duplex API| Set `turns.eager` and [start early](https://docs.fish.audio/features/duplex-api#2-prepare-a-response-during-a-pause)  
Your own pipeline| Set `turn_detection.eager` and [start early](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent#start-early-with-eager-end-of-turn)  
  
Already doing this, is `llm_ms` low, or does the agent also cut people off? Send us the call.

## Its voice is choppy, too fast or too slow

Play at the rate you asked for, or at this default.

Way| Wrong speed| Choppy  
---|---|---  
Agent Platform| Set [`voice.speed`](https://docs.fish.audio/agents/build/voice-language#speaking-speed), except on Live 3| Send us the call  
Fish Realtime| Play at 24000 Hz| Raise `audio_lead_ms`, to `500` at most  
Duplex API| Play at the rate in `session.started`| Queue 240 ms, set `delay_ms`  
Your own pipeline| Play PCM at 44100 Hz| Queue more sound before you start  
  
New agents start on Live 3, which sets its own pace. To set the speed, choose another [speech model](https://docs.fish.audio/agents/build/voice-language#text-to-speech-model); below `1.0` is slower.

## The call drops

Way| Look for this  
---|---  
Agent Platform| [`end_reason`](https://docs.fish.audio/agents/monitor/conversation-history#status-and-end-reason) `conversation_timeout`: raise `max_duration_seconds`, to `3600` at most  
Fish Realtime| [Close code](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#connect) `1012`: connect again  
Duplex API| `4408`: keep sending audio, silence too  
Your own pipeline| `4408`: send [`keepalive`](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#keepalive) while there is no audio  
  
  * `4413` means the session reached its time limit: open a new one.
  * `4008` means your one-time token did: [create a new token](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens) first.
  * For any other code, see [Errors](https://docs.fish.audio/api-reference/errors#websocket-errors).
  * No code, or no reason you can see? Send us the call.



## Where each setting goes

The values are examples: send only the settings you need. The Duplex API and your own pipeline always need `audio`.

  * Agent Platform

  * Fish Realtime

  * Duplex API

  * Your own pipeline




In the console, open the agent’s **Configuration** page. With the API:
    
    
    curl --request PATCH \
      "https://api.fish.audio/v1/agent/agents/$AGENT_ID/config" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "conversation": {
          "echo_guard": { "phone_outbound": true },
          "interruptible": true,
          "max_duration_seconds": 3600
        },
        "prompt": { "first_message_interruptible": true }
      }'
    

Both ways change the draft, which preview calls use. Other calls get it after you [publish](https://docs.fish.audio/agents/deploy/versions-publishing), with the button or `POST /v1/agent/agents/$AGENT_ID/publish`.`voice.speed` has [its own command](https://docs.fish.audio/agents/build/voice-language#speaking-speed); Live 3 ignores it.

Send this before the first audio. Use `"low"` if the agent cuts people off:
    
    
    {
      "type": "session.update",
      "session": {
        "type": "realtime",
        "audio": {
          "input": {
            "format": { "type": "audio/pcm", "rate": 16000 },
            "turn_detection": { "type": "semantic_vad", "eagerness": "auto" }
          },
          "output": { "format": { "type": "audio/pcm", "rate": 24000 } }
        },
        "fish": { "audio_lead_ms": 200 }
      }
    }
    

Then each piece of audio, with the PCM in base64:
    
    
    { "type": "input_audio_buffer.append", "audio": "<base64>" }
    

Send every message as MessagePack in a binary frame; they are written here as JSON. The first message:
    
    
    {
      "type": "session.start",
      "audio": {
        "encoding": "pcm_s16le",
        "sample_rate": 16000,
        "output_sample_rate": 24000
      },
      "playback": { "delay_ms": 240 },
      "turns": { "eager": true }
    }
    

After `session.started`, each piece of audio, with the PCM as raw bytes, not base64:
    
    
    { "type": "audio", "data": "<bytes>" }
    

Send every speech to text message as MessagePack in a binary frame; they are written here as JSON. The first message:
    
    
    {
      "type": "config",
      "audio": { "format": "pcm_s16le", "sample_rate": 16000, "channels": 1 },
      "turn_detection": { "mode": "auto", "eager": true }
    }
    

After `session_started`, each piece of audio, with the PCM as raw bytes, not base64:
    
    
    { "type": "audio", "data": "<bytes>" }
    

When you start a reply, and again with `false` when its last sound has played or you stop it:
    
    
    { "type": "agent_speaking", "speaking": true }
    

While you send no audio, more often than every 30 seconds:
    
    
    { "type": "keepalive" }
    

In the text-to-speech request, for a player that runs at 24000 Hz:
    
    
    { "text": "We close at nine.", "format": "pcm", "sample_rate": 24000 }
    

## Still wrong? Send us the call

Email [support@fish.audio](mailto:support@fish.audio) with:

  * **What you heard** , and what you expected.
  * **The time** it happened, with the time zone.
  * **The IDs** from this table.
  * **Three seconds** of the audio you sent, if your app sends it.



Way| IDs to copy  
---|---  
Agent Platform| `session_id` from the [list of sessions](https://docs.fish.audio/agents/monitor/conversation-history)  
A preview call| The agent ID: preview calls are not listed  
Fish Realtime| `session.id` from `session.created`  
Duplex API| `session_id` from `session.started`  
Your own pipeline| `session_id` and `request_id` from `session_started`  
  
If your app opens the WebSocket, also send the `x-fish-trace-id` response header, if you can read it. Log it with the IDs on every call.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/fix-a-bad-call.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/fix-a-bad-call)

[Echo Cancellation](https://docs.fish.audio/features/echo-cancellation)[Overview](https://docs.fish.audio/features/speech-to-text)
