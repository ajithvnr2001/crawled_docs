---
url: https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions/
title: LiveKit: turns and interruptions - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-26T14:21:28.707978+00:00
---

# LiveKit: turns and interruptions - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions/

## On this page

Back to top

  * Who ends the turn
  * Ignore mm-hm with STT()
  * Where agent_speaking fits
  * Settings that conflict
  * When a call goes wrong
  * Next steps



LiveKit

# LiveKit: turns and interruptions

Copy pageCopy page

Decide who ends the caller’s turn in a LiveKit agent, and what may interrupt a reply.

Copy pageCopy page

## Who ends the turn

You write| Who ends the turn  
---|---  
`RealtimeModel()`| Fish Audio. To wait longer: `eagerness="low"`  
`ConverseModel()`| Fish Audio. Nothing to set  
`STT()`| LiveKit. To wait longer: raise `min_delay`, and `max_delay` for a pause in mid-sentence  
`STT()`, `turn_detection` `"stt"`| Fish Audio. To wait longer: remove `"stt"`, so that LiveKit ends the turn, and raise the delays  
  
In your [complete file](https://docs.fish.audio/developer-guide/integrations/livekit#run-a-complete-agent), add the imports and replace `session`. All LiveKit options go in one `TurnHandlingOptions`:

Fish Realtime: wait longer

Node.js: wait longer

STT(): wait longer

STT(): Fish Audio ends it
    
    
    from livekit.agents import AgentSession
    from livekit.plugins import fishaudio
    from openai.types.realtime import (
        realtime_audio_input_turn_detection as turns,
    )
    
    session = AgentSession(
        llm=fishaudio.realtime.RealtimeModel(
            language="en",
            turn_detection=turns.SemanticVad(
                type="semantic_vad",
                eagerness="low",
            ),
        ),
    )
    
    
    
    import { voice } from "@livekit/agents";
    import { realtime } from "@livekit/agents-plugin-fishaudio";
    
    const session = new voice.AgentSession({
      llm: new realtime.RealtimeModel({
        language: "en",
        turnDetection: { type: "semantic_vad", eagerness: "low" },
      }),
    });
    
    
    
    from livekit.agents import AgentSession, TurnHandlingOptions
    from livekit.plugins import fishaudio, openai
    
    session = AgentSession(
        stt=fishaudio.STT(),
        llm=openai.LLM(model="gpt-6.1-terra"),
        tts=fishaudio.TTS(),
        turn_handling=TurnHandlingOptions(
            # Seconds. Defaults: 0.3 and 2.5
            endpointing={"min_delay": 0.5, "max_delay": 4.0},
        ),
    )
    
    
    
    from livekit.agents import AgentSession, TurnHandlingOptions
    from livekit.plugins import fishaudio, openai
    
    session = AgentSession(
        stt=fishaudio.STT(),
        llm=openai.LLM(model="gpt-6.1-terra"),
        tts=fishaudio.TTS(),
        turn_handling=TurnHandlingOptions(turn_detection="stt"),
    )
    

## Ignore mm-hm with STT()

With the keys of a LiveKit Cloud project, LiveKit can tell “mm-hm” from a [real interruption](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling). Without them, as on a self-hosted server, set a minimum of two words. A single “stop” then no longer interrupts. It works with `turn_detection="stt"` too: put both in the same `TurnHandlingOptions`.

With LiveKit Cloud keys

Without Cloud keys
    
    
    from livekit.agents import AgentSession, TurnHandlingOptions
    from livekit.plugins import fishaudio, openai
    
    session = AgentSession(
        stt=fishaudio.STT(),
        llm=openai.LLM(model="gpt-6.1-terra"),
        tts=fishaudio.TTS(),
        turn_handling=TurnHandlingOptions(
            interruption={"mode": "adaptive"},
        ),
    )
    
    
    
    from livekit.agents import AgentSession, TurnHandlingOptions
    from livekit.plugins import fishaudio, openai
    
    session = AgentSession(
        stt=fishaudio.STT(),
        llm=openai.LLM(model="gpt-6.1-terra"),
        tts=fishaudio.TTS(),
        turn_handling=TurnHandlingOptions(
            interruption={"min_words": 2},
        ),
    )
    

## Where agent_speaking fits

`agent_speaking` is for apps that call the [speech-to-text API](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#agent_speaking) directly: it lets Fish Audio tell “mm-hm” from an interruption. In LiveKit, set `interruption` instead, as above. It does not remove echo. If the agent hears itself, [cancel the echo](https://docs.fish.audio/features/echo-cancellation).

## Settings that conflict

Some jobs can be done by LiveKit or by the plugin. Let only one do each. LiveKit’s `turn_detection`, `endpointing` (with `min_delay`) and `interruption` go in `turn_handling`, shown above.

If both are set| Do this  
---|---  
`noise_cancellation` in `ConverseModel()` and in LiveKit’s `AudioInputOptions`| Keep the plugin’s. It is on by default  
`turn_detection` in `turn_handling`, and `RealtimeModel()` or `ConverseModel()`| Remove it from `turn_handling`. Only one is used. Keep `"manual"` with `RealtimeModel()` if you end turns yourself  
`mode` in `interruption`, and `RealtimeModel()`| Remove `mode`. With it, LiveKit ends the turn, not Fish Audio  
`"stt"` as `turn_detection`, and `"manual"` as `turn_detection_mode` in `STT()`| Remove `"manual"`. With it, the caller gets no answer  
`"stt"` as `turn_detection`, and `min_delay`| Leave `min_delay` unset. It overlaps with Fish Audio’s own wait  
`{"enabled": False}` as `interruption`, and `RealtimeModel()` or `ConverseModel()`| Remove it. With it, the session does not start (`ValueError`)  
  
To use a LiveKit noise filter instead, set the plugin’s to `False`. LiveKit’s filters need LiveKit Cloud, or [ai-coustics with your own license](https://docs.livekit.io/transport/media/noise-cancellation#self-hosted-auth): without either, there is no filter, and only the log tells you. Sample rates need no setting: LiveKit and the plugin convert them.

## When a call goes wrong

What you notice| Change this  
---|---  
[It cuts people off](https://docs.fish.audio/features/fix-a-bad-call#it-cuts-people-off)| `RealtimeModel()`: `eagerness="low"`  
`STT()`: wait longer  
`ConverseModel()`: [send us the call](https://docs.fish.audio/features/fix-a-bad-call#still-wrong-send-us-the-call)  
[It stops at “mm-hm”](https://docs.fish.audio/features/fix-a-bad-call#it-stops-when-the-caller-says-mm-hm)| `STT()`: set `interruption`  
The others: [send us the call](https://docs.fish.audio/features/fix-a-bad-call#still-wrong-send-us-the-call)  
[It keeps talking when you interrupt](https://docs.fish.audio/features/fix-a-bad-call#it-keeps-talking-when-the-caller-interrupts)| `STT()`: remove `min_words`, so that one word interrupts  
Otherwise: [send us the call](https://docs.fish.audio/features/fix-a-bad-call#still-wrong-send-us-the-call)  
It ignores you while it says its first words| `AgentSession()`: lower `aec_warmup_duration` from 3 seconds  
Outbound phone calls: leave it unset  
[It answers itself](https://docs.fish.audio/features/fix-a-bad-call#it-answers-or-interrupts-itself)| Try headphones. If that helps, [cancel the echo](https://docs.fish.audio/features/echo-cancellation) in your app  
[It takes too long to answer](https://docs.fish.audio/features/fix-a-bad-call#it-takes-too-long-to-answer)| `ConverseModel()`: a faster LLM  
`STT()`: a faster LLM, or `latency_mode="low"` in `TTS()`  
`RealtimeModel()`: no `eagerness="low"`  
[It does not connect](https://docs.fish.audio/api-reference/errors#find-your-error)| Look up the status, such as `401`, `402` or `403`  
  
Still wrong? [Send us the call](https://docs.fish.audio/features/fix-a-bad-call#still-wrong-send-us-the-call).

## Next steps

  * [Fix a bad call](https://docs.fish.audio/features/fix-a-bad-call), for agents built any way
  * In LiveKit’s documentation: [tuning guide](https://docs.livekit.io/agents/logic/turns/tuning) for LiveKit’s own turn settings



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/livekit/turns-and-interruptions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/livekit/turns-and-interruptions)

[Run an agent](https://docs.fish.audio/developer-guide/integrations/livekit)[Plugin options](https://docs.fish.audio/developer-guide/integrations/livekit/plugin-options)
