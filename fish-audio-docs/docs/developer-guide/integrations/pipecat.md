---
url: https://docs.fish.audio/developer-guide/integrations/pipecat/
title: Pipecat - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:44.949262+00:00
---

# Pipecat - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/pipecat/

## On this page

Back to top

  * Installation
  * Run a complete agent
  * Text to speech
    * Key parameters
    * Prosody controls
  * Resources



Integrations

# Pipecat

Copy pageCopy page

Run a complete Pipecat agent with a Fish Audio voice, then choose its voice, model and pace.

Copy pageCopy page

[Pipecat](https://github.com/pipecat-ai/pipecat) is an open source framework for voice agents. `FishAudioTTSService` gives your Pipecat agent a Fish Audio voice.

Part of Fish Audio| In Pipecat  
---|---  
[Text to speech](https://docs.fish.audio/features/text-to-speech/realtime)| `FishAudioTTSService`, on this page  
[Fish Realtime](https://docs.fish.audio/features/fish-realtime)| As your LLM, with text replies: [use `OpenAILLMService`](https://docs.fish.audio/features/choose-voice-agent#fish-realtime)  
[Duplex API](https://docs.fish.audio/features/duplex-api)| Not a Pipecat service. Connect [with an SDK](https://docs.fish.audio/features/duplex-api#connect-with-an-sdk) instead, or use [LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit)  
[Speech to text](https://docs.fish.audio/features/speech-to-text/realtime)| Not a Pipecat service. Use another provider’s, as in the agent below  
  
Not sure what to build on? [Choose how to build a voice agent](https://docs.fish.audio/features/choose-voice-agent).

## Installation

You need a [Fish Audio API key](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=pipecat), an OpenAI API key for the sample, and Python 3.11 or later.
    
    
    pip install "pipecat-ai[fish,openai,webrtc,runner]>=1.19.0"
    export FISH_API_KEY=your_api_key_here
    export OPENAI_API_KEY=your_openai_key
    

In a project that already has the other parts, `pipecat-ai[fish]` is enough.

## Run a complete agent

OpenAI listens and thinks, Fish Audio speaks. Save this file as `bot.py`:

bot.py
    
    
    import os
    
    from pipecat.frames.frames import LLMRunFrame
    from pipecat.pipeline.pipeline import Pipeline
    from pipecat.pipeline.worker import PipelineWorker
    from pipecat.processors.aggregators.llm_context import LLMContext
    from pipecat.processors.aggregators.llm_response_universal import (
        LLMContextAggregatorPair,
    )
    from pipecat.runner.types import RunnerArguments
    from pipecat.runner.utils import create_transport
    from pipecat.services.fish.tts import FishAudioTTSService
    from pipecat.services.openai.llm import OpenAILLMService
    from pipecat.services.openai.stt import OpenAISTTService
    from pipecat.workers.runner import WorkerRunner
    
    
    async def bot(runner_args: RunnerArguments):
        transport = await create_transport(runner_args)
    
        # Listen
        stt = OpenAISTTService(api_key=os.environ["OPENAI_API_KEY"])
    
        # Think
        llm = OpenAILLMService(
            api_key=os.environ["OPENAI_API_KEY"],
            settings=OpenAILLMService.Settings(
                model="gpt-6.1-terra",
                system_instruction=(
                    "You are a friendly voice assistant. "
                    "Answer in one or two short sentences, "
                    "unless you are asked for a story."
                ),
            ),
        )
    
        # Speak
        tts = FishAudioTTSService(
            api_key=os.environ["FISH_API_KEY"],
            settings=FishAudioTTSService.Settings(
                voice="933563129e564b19a115bedd57b7406a",  # Sarah
            ),
        )
    
        context = LLMContext()
        user, assistant = LLMContextAggregatorPair(context)
    
        worker = PipelineWorker(
            Pipeline(
                [
                    transport.input(),
                    stt,
                    user,
                    llm,
                    tts,
                    transport.output(),
                    assistant,
                ]
            )
        )
        runner = WorkerRunner(handle_sigint=runner_args.handle_sigint)
        await runner.add_workers(worker)
    
        @transport.event_handler("on_client_connected")
        async def greet(transport, client):
            context.add_message(
                {"role": "user", "content": "Greet me and offer your help."}
            )
            await worker.queue_frames([LLMRunFrame()])
    
        @transport.event_handler("on_client_disconnected")
        async def hang_up(transport, client):
            await runner.cancel()
    
        await runner.run()
    
    
    if __name__ == "__main__":
        from pipecat.runner.run import main
    
        main()
    

1

Start it
    
    
    python bot.py
    

2

Talk to it

Open <http://localhost:7860>, select **Connect** and allow the microphone. The agent greets you.

3

Interrupt it

Ask for a story, then talk over it. The agent stops and answers you.

Pipecat decides when the caller has finished; [its turn settings](https://docs.pipecat.ai/pipecat/learn/speech-input) change that. If the agent hears itself, [cancel the echo](https://docs.fish.audio/features/echo-cancellation).

## Text to speech

Choose the voice and the model of `FishAudioTTSService`:
    
    
    import os
    
    from pipecat.services.fish.tts import FishAudioTTSService
    
    tts = FishAudioTTSService(
        api_key=os.getenv("FISH_API_KEY"),
        settings=FishAudioTTSService.Settings(
            model="s3-pro",
            voice="933563129e564b19a115bedd57b7406a",  # Optional: Sarah
            latency="balanced",
            prosody_speed=1.0,
        ),
    )
    

For a live agent, use `s3-pro`. `s3-pro-free` has no guaranteed time to first audio, and by default Pipecat can skip a reply whose first audio takes more than 3 seconds. A voice ID that does not exist also gives no audio, with the error “completed with no audio”. After three silent replies in a row, Pipecat marks the service unusable and stops speaking.

### Key parameters

Parameter| Description  
---|---  
`api_key`| Your Fish Audio API key  
`settings.model`| TTS model, for example `s3-pro` (the default since Pipecat 1.19.0; 1.18.0 defaults to `s2.1-pro`)  
`settings.voice`| Voice model ID from the [Fish Audio library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=pipecat) (the API calls it `reference_id`)  
`output_format`| Audio format: `pcm`, `mp3`, `wav`, or `opus` (default: `pcm`). Keep `pcm` in a pipeline: Pipecat does not decode the others  
  
Older Pipecat examples pass `reference_id`, `model_id` and `params=FishAudioTTSService.InputParams(...)`. These are deprecated since Pipecat 0.0.105 and will be removed in 2.0; `settings` replaces all three.

### Prosody controls

To change how the voice speaks, set these fields in the `settings` of the sample above, and keep its `model` and `voice`:
    
    
    settings=FishAudioTTSService.Settings(
        latency="balanced",      # "normal", "balanced" or "low"
        prosody_speed=1.2,       # 0.5 to 2.0, normal is 1.0
        prosody_volume=0,        # In dB, above 0 is louder
        normalize=True,          # Text normalization (numbers, dates)
    )
    

## Resources

  * [Pipecat Documentation](https://docs.pipecat.ai/server/services/tts/fish)
  * [Pipecat GitHub](https://github.com/pipecat-ai/pipecat)
  * [Fish Audio Voice Library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=pipecat)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/pipecat.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/pipecat)

[Telnyx](https://docs.fish.audio/developer-guide/integrations/telnyx)[n8n](https://docs.fish.audio/developer-guide/integrations/n8n)
