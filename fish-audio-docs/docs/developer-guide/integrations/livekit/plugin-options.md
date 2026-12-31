---
url: https://docs.fish.audio/developer-guide/integrations/livekit/plugin-options/
title: LiveKit: plugin options - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-31T15:32:54.071949+00:00
---

# LiveKit: plugin options - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/livekit/plugin-options/

## On this page

Back to top

  * Python and Node.js
  * RealtimeModel
  * ConverseModel
  * STT
  * TTS
  * Change options during a call
  * Use TTS in your own script



LiveKit

# LiveKit: plugin options

Copy pageCopy page

What each Fish Audio option in LiveKit does, when to change it, and what differs between Python and Node.js.

Copy pageCopy page

Every option has a default that works. Change one when the table names your reason.

## Python and Node.js

Class| Python| Node.js  
---|---|---  
`RealtimeModel`| 1.9.3 or later| 1.12.1 or later  
`ConverseModel`| 1.9.2 or later| Use `RealtimeModel`  
`STT`| 1.9.0 or later, 1.9.1 for `transcribe-stream-2`| Use another provider’s STT plugin  
`TTS`| 1.9.1 or later for `s3-pro`| 1.12.1 or later. It always outputs PCM  
  
The names below are the Python ones. In Node.js, write them in camel case, such as `voiceId` for `voice_id`; `base_url` is `baseURL`. All four read your key from `FISH_API_KEY`, or from `api_key`.

## RealtimeModel

[Fish Realtime](https://docs.fish.audio/features/fish-realtime): one model hears, thinks and speaks.

Option| Default| Change it to  
---|---|---  
`voice`| A default voice| Use a voice ID: 32 lowercase hexadecimal characters. Any other value is ignored  
`language`| Detected for each sentence| Keep one language, such as `en`, `ja` or `es-MX`  
`turn_detection`| Automatic| [Wait longer](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#who-ends-the-turn). To end turns yourself, set `turn_detection="manual"` in `turn_handling`  
`input_transcription`| `True`| Turn off the text of what the caller says  
`clock`| `"wall"`| Test with a recording sent faster than real time: `"input"`. Keep `"wall"` in calls  
  
## ConverseModel

The [Duplex API](https://docs.fish.audio/features/duplex-api): Live 3 hears and speaks, your LLM writes the replies.
    
    
    from livekit.plugins import fishaudio, openai
    
    model = fishaudio.realtime.ConverseModel(
        llm=openai.LLM(model="gpt-6.1-terra"),
        voice="933563129e564b19a115bedd57b7406a",  # Sarah
    )
    

Function tools on your `Agent` work as with any LiveKit LLM: your LLM calls them. The plugin can speak words your LLM writes before the call, such as “Let me check”, without waiting for the result.

Option| Default| Change it to  
---|---|---  
`llm`| Required| Use any LiveKit LLM, or a [LiveKit Inference](https://docs.livekit.io/agents/models) name such as `"google/gemma-4-31b-it"`  
`voice`| A default voice| Use a voice ID from the [Voice Library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=livekit-plugin-options)  
`language`| `en`| Speak `zh`, `ja`, `es`, `pt`, `fr`, `de` or `ko`. Tell your LLM to write in it  
`own_speech`| `"natural"`| Stop its own “mm-hm” and breaths: `"quiet"`  
`backchannel_strength`| Set by Fish Audio| Say “mm-hm” less or more often, from `1` to `10`  
`eager_turns`| `True`| Call your LLM only when the turn has ended. Fewer calls, later answers  
`answer_asides`| `False`| Answer what the caller said over a reply, once the reply has ended. Leave it off on a speakerphone  
`noise_cancellation`| `True`| Use [another noise filter](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#settings-that-conflict)  
`playback_delay_ms`| `300`| Match the delay until the caller hears the audio, up to `2000`  
`text_rules`| `True`| Remove the added instructions on how to write for speech  
  
## STT

[Realtime speech to text](https://docs.fish.audio/features/speech-to-text/realtime). The language is detected.

Option| Default| Change it to  
---|---|---  
`keyterms`| None| Get names and terms right: up to 100, each up to 32 characters  
`turn_detection_mode`| `"auto"`| End turns after a fixed silence, `"vad"`, or yourself, `"manual"`  
`silence_timeout_ms`| `5000`; `700` in `"vad"`; `60000` in `"manual"`| Wait longer or shorter in `"vad"`, from `300`  
`eager_eot`| `True`| Ignore early guesses that the turn has ended. `"auto"` mode only  
`tag_audio_events`| `False`| Keep tags such as `[laughter]` in the text  
`interim_results`| `True`| Get finished text only  
`sample_rate`| `16000`| Send `8000`, `12000`, `22050`, `24000`, `32000`, `44100` or `48000`  
`model`| `"transcribe-stream-2"`| Use `"transcribe-stream-1"`  
  
`"vad"` and `silence_timeout_ms` decide when the agent answers only if you let [Fish Audio end the turn](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#who-ends-the-turn).

## TTS

[Realtime text to speech](https://docs.fish.audio/features/text-to-speech/realtime).

Option| Default| Change it to  
---|---|---  
`voice_id`| Sarah| Use a voice ID from the [Voice Library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=livekit-plugin-options). The API calls it `reference_id`  
`model`| `"s3-pro"`| Use [another model](https://docs.fish.audio/developer-guide/models-pricing/models-overview)  
`latency_mode`| `"balanced"`| Hear the first sound sooner, `"low"`, or favor quality, `"normal"`  
`speed`| The voice’s own| Speak slower, below `1.0`, or faster  
`volume`| `0`| Speak louder or softer, in decibels  
`language`| Detected| Read numbers and dates in one language. It does not change the accent. Python 1.9.5 or later  
`normalize`| `True`| Read numbers and dates exactly as written  
`temperature`, `top_p`| `0.7`| Vary more, up to `1`, or less. No effect on `s3-pro`  
`chunk_length`| `100`| Keep long sentences together, up to `300` characters. No effect on `s3-pro`  
`output_format`| `"wav"`| Get `"pcm"`, `"mp3"` or `"opus"`. Python only  
`sample_rate`| `24000`| Match your output. `"mp3"` starts at `32000`; `"opus"` is always `48000`  
  
LiveKit lists [every option](https://docs.livekit.io/reference/python/v1/livekit/plugins/fishaudio/index.html), such as bitrates.

## Change options during a call

Keep the `STT` and `TTS` you give to `AgentSession` in variables, then set new values while the agent runs:
    
    
    tts.update_options(speed=0.9)
    stt.update_options(keyterms=["Fish Audio", "Nguyen"])
    

`TTS` uses them from the next reply. `STT` uses them at once, `tag_audio_events` from the next turn; `keyterms` replaces the whole list. `TTS` takes every option above except `output_format` and `sample_rate`. `STT` takes `keyterms`, `silence_timeout_ms`, `eager_eot` and `tag_audio_events`.

## Use TTS in your own script

In an agent, `AgentSession` streams for you. In your own script, send the whole text at once, or piece by piece:
    
    
    import asyncio
    
    from livekit.agents import utils
    from livekit.plugins.fishaudio import TTS
    
    
    async def main():
        # Outside a LiveKit agent, open the HTTP session yourself
        async with utils.http_context.open():
            tts = TTS(voice_id="933563129e564b19a115bedd57b7406a")
    
            # Chunked: the whole text in one request
            async for audio in tts.synthesize("Hello, world!"):
                print("chunked:", audio.frame.duration)
    
            # WebSocket: send text as you get it
            async with tts.stream() as stream:
                stream.push_text("Hello, ")
                stream.push_text("world!")
                stream.end_input()
                async for audio in stream:
                    print("streamed:", audio.frame.duration)
    
            await tts.aclose()
    
    
    asyncio.run(main())
    

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/livekit/plugin-options.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/livekit/plugin-options)

[Turns and interruptions](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions)[Telnyx](https://docs.fish.audio/developer-guide/integrations/telnyx)
