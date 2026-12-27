---
url: https://docs.fish.audio/developer-guide/integrations/livekit/
title: LiveKit - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-27T14:43:45.056484+00:00
---

# LiveKit - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/livekit/

## On this page

Back to top

  * Installation
  * Run a complete agent
    * Connect it to a LiveKit server
    * Run it in Node.js
  * Check it by voice
  * Next steps
  * Resources



LiveKit

# LiveKit

Copy pageCopy page

Pick the Fish Audio class for your LiveKit agent, then run a complete file you can talk to.

Copy pageCopy page

You write| Listen| Decide the turn| Think| Speak  
---|---|---|---|---  
`RealtimeModel()` [Fish Realtime](https://docs.fish.audio/features/fish-realtime) Python, Node.js ListenDecide the turnThinkSpeak| Fish Audio: one speech-to-speech model  
`ConverseModel()` [Duplex API](https://docs.fish.audio/features/duplex-api) Python ListenDecide the turnThinkSpeak| Fish Audio| Your LLM| Fish Audio  
`STT()` \+ `TTS()` [Your own pipeline](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent) Python ListenDecide the turnThinkSpeak| Fish Audio| LiveKit, or [Fish Audio](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#who-ends-the-turn)| Your LLM| Fish Audio  
`TTS()` [Text to speech](https://docs.fish.audio/features/text-to-speech/realtime) only Python, Node.js ListenDecide the turnThinkSpeak| Your STT| LiveKit| Your LLM| Fish Audio  
  
Filled: Fish Audio runs it. Dashed: you or [LiveKit Agents](https://github.com/livekit/agents) run it. “Decide the turn” means noticing that the caller has finished. Not sure which row? [Choose how to build a voice agent](https://docs.fish.audio/features/choose-voice-agent).

## Installation

You need a [Fish Audio API key](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=livekit) and Python 3.10 or later. This page needs version 1.9.3 or later of the `fishaudio` plugin. LiveKit’s `openai` plugin comes with it.
    
    
    pip install "livekit-agents[fishaudio]"
    export FISH_API_KEY=your_api_key_here
    export OPENAI_API_KEY=your_openai_key  # for your own LLM
    

## Run a complete agent

Save the first file as `agent.py`: it needs only your Fish Audio key. The other two use your own LLM, so they need `OPENAI_API_KEY` too. For Node.js, see below.

Fish Realtime

Duplex API

Your own pipeline
    
    
    # agent.py
    from livekit.agents import (
        Agent,
        AgentServer,
        AgentSession,
        JobContext,
        cli,
    )
    from livekit.plugins import fishaudio
    
    server = AgentServer()
    
    
    @server.rtc_session()
    async def entrypoint(ctx: JobContext):
        session = AgentSession(
            llm=fishaudio.realtime.RealtimeModel(language="en"),
        )
        agent = Agent(
            instructions="You are a friendly assistant. "
            "Answer in one or two short sentences.",
        )
    
        await session.start(agent=agent, room=ctx.room)
        await session.generate_reply(
            instructions="Greet the user and offer your help.",
        )
    
    
    if __name__ == "__main__":
        cli.run_app(server)
    
    
    
    # agent.py
    from livekit.agents import (
        Agent,
        AgentServer,
        AgentSession,
        JobContext,
        cli,
    )
    from livekit.plugins import fishaudio, openai
    
    server = AgentServer()
    
    
    @server.rtc_session()
    async def entrypoint(ctx: JobContext):
        session = AgentSession(
            llm=fishaudio.realtime.ConverseModel(
                llm=openai.LLM(model="gpt-6.1-terra"),
            ),
            aec_warmup_duration=None,
        )
        agent = Agent(
            instructions="You are a friendly assistant. "
            "Answer in one or two short sentences.",
        )
    
        await session.start(agent=agent, room=ctx.room)
        await session.generate_reply(
            instructions="Greet the user and offer your help.",
        )
    
    
    if __name__ == "__main__":
        cli.run_app(server)
    
    
    
    # agent.py
    from livekit.agents import (
        Agent,
        AgentServer,
        AgentSession,
        JobContext,
        cli,
    )
    from livekit.plugins import fishaudio, openai
    
    server = AgentServer()
    
    
    @server.rtc_session()
    async def entrypoint(ctx: JobContext):
        session = AgentSession(
            stt=fishaudio.STT(),  # transcribe-stream-2
            llm=openai.LLM(model="gpt-6.1-terra"),
            tts=fishaudio.TTS(),  # s3-pro
        )
        agent = Agent(
            instructions="You are a friendly assistant. "
            "Answer in one or two short sentences.",
        )
    
        await session.start(agent=agent, room=ctx.room)
        await session.generate_reply(
            instructions="Greet the user and offer your help.",
        )
    
    
    if __name__ == "__main__":
        cli.run_app(server)
    

In the Duplex API file, `aec_warmup_duration=None` lets the agent hear the caller even during its own first words or “mm-hm”; leave it out for browser and inbound callers on a loudspeaker, whose echo can interrupt the greeting. Put on headphones and run it in your terminal:
    
    
    python agent.py console         # talk
    python agent.py console --text  # type
    

LiveKit plans to remove the commands built into `agent.py`. [LiveKit’s CLI](https://docs.livekit.io/agents/server/startup-modes#console-mode) replaces them: in a folder with a `requirements.txt`, run `lk agent console --legacy-auth agent.py`. The warning `using the local turn detector` is normal without a LiveKit account.

### Connect it to a LiveKit server

For calls from a browser, an app or a phone, run the same file with the address and keys of [your LiveKit server](https://docs.livekit.io/agents/server/startup-modes):
    
    
    export LIVEKIT_URL=wss://your-livekit-server
    export LIVEKIT_API_KEY=your_livekit_key
    export LIVEKIT_API_SECRET=your_livekit_secret
    python agent.py start
    

LiveKit’s own guides show how callers join: [web and mobile apps](https://docs.livekit.io/frontends), [phone](https://docs.livekit.io/telephony).

### Run it in Node.js

You need Node.js 22 or later, and `@livekit/agents-plugin-fishaudio` 1.12.1 or later:
    
    
    npm install @livekit/agents @livekit/agents-plugin-fishaudio
    

Save this file as `agent.mjs`. It is the same Fish Realtime agent:

agent.mjs
    
    
    import {
      ServerOptions,
      cli,
      defineAgent,
      voice,
    } from "@livekit/agents";
    import { realtime } from "@livekit/agents-plugin-fishaudio";
    
    export default defineAgent({
      entry: async ctx => {
        const session = new voice.AgentSession({
          llm: new realtime.RealtimeModel({ language: "en" }),
        });
        const agent = new voice.Agent({
          instructions:
            "You are a friendly assistant. " +
            "Answer in one or two short sentences.",
        });
    
        await session.start({ agent, room: ctx.room });
        await ctx.connect();
        session.generateReply({
          instructions: "Greet the user and offer your help.",
        });
      },
    });
    
    cli.runApp(
      new ServerOptions({ agent: import.meta.filename }),
    );
    

Set `FISH_API_KEY`, then talk to it in your terminal with [LiveKit’s CLI](https://docs.livekit.io/agents/server/startup-modes#console-mode). With `--legacy-auth`, you need no LiveKit account:
    
    
    lk agent console --legacy-auth agent.mjs
    

For calls, set the three `LIVEKIT_` variables above too, and run:
    
    
    node agent.mjs start
    

For text to speech only, the same package exports `TTS`, whose voice option is `voiceId`.

## Check it by voice

If a check fails, see [When a call goes wrong](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#when-a-call-goes-wrong).

1

Pause in the middle of a sentence

Say “I would like to book a table for”, wait a moment, then “four people”. You should get one answer, to the whole sentence.`ConverseModel()` may say its own “mm-hm” while you pause. That is not an answer.

2

Say “mm-hm” while it talks

It should talk on. `STT()` may need [one setting](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions#ignore-mm-hm-with-stt) for that.

3

Talk over a long answer

It should stop and answer you.

## Next steps

## Turns and interruptions

Who ends the turn, “mm-hm”, and settings that conflict.

## Plugin options

What each option of our four classes does, and Python against Node.js.

## Resources

  * [LiveKit Agents Documentation](https://docs.livekit.io/agents/)
  * LiveKit’s pages on this plugin, with every option: [speech to text](https://docs.livekit.io/agents/models/stt/fishaudio), [text to speech](https://docs.livekit.io/agents/models/tts/fishaudio), [Fish Realtime](https://docs.livekit.io/agents/models/realtime/fishaudio)
  * [LiveKit’s tuning guide](https://docs.livekit.io/agents/logic/turns/tuning) for its own turn settings
  * [LiveKit GitHub](https://github.com/livekit/agents)
  * [Fish Audio Plugin Reference](https://docs.livekit.io/reference/python/v1/livekit/plugins/fishaudio/index.html)
  * [Fish Audio plugin for Node.js](https://github.com/livekit/agents-js/tree/main/plugins/fishaudio)
  * [Fish Audio Voice Library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=livekit)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/livekit.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/livekit)

[Brand Guidelines](https://docs.fish.audio/developer-guide/resources/brand)[Turns and interruptions](https://docs.fish.audio/developer-guide/integrations/livekit/turns-and-interruptions)
