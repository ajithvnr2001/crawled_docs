---
url: https://docs.fish.audio/agents/build/realtime-mode/
title: Realtime Mode for Voice Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T03:02:49.368594+00:00
---

# Realtime Mode for Voice Agents - Fish Audio

> Source: https://docs.fish.audio/agents/build/realtime-mode/

## On this page

Back to top

  * Turn it on
  * What a realtime call uses
  * When realtime cannot take a call
  * Going further



Build

# Realtime Mode for Voice Agents

Copy pageCopy page

Run an agent’s voice calls on one speech-to-speech model that listens, takes turns, and speaks

Copy pageCopy page

In realtime mode (preview), one model runs the agent’s voice calls: Fish Audio’s speech-to-speech model `realtime-1-mini`. It hears the caller directly, with no speech-to-text step in between. It decides when the caller has finished, then writes and speaks the reply itself, in the agent’s voice and with the agent’s prompt and tools. Calls in every language run in realtime mode: no language sends a call to the pipeline. The model has been evaluated on English calls only, as the [Fish Realtime](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#language) page says. Keep the default pipeline mode if your calls need knowledge base documents, your own language model, or your turn-taking settings. Realtime calls do not use them. The agent’s `mode` field picks how voice calls run:

Mode| What runs a voice call  
---|---  
`pipeline` (default)| The language model (`llm`) writes the replies and the speech model (`voice.engine`) speaks them. Live 3 listens itself; the cascade listens through speech recognition (`asr`).  
`realtime`| `realtime-1-mini` alone.  
  
Realtime mode is a setting of a hosted agent. [Fish Realtime](https://docs.fish.audio/api-reference/endpoint/websocket/realtime) is a separate API: you connect to `realtime-1-mini` over your own WebSocket and run the tools in your own code.

## Turn it on

  * Console

  * API




On your agent’s **Configuration** page, pick **Realtime** in the switch next to the **Model** title, then click **Publish**.

Publish the agent with `mode` set to `realtime`. The change and the publish succeed or fail together.

curl

Python

JavaScript

Go
    
    
    curl --request POST \
      "https://api.fish.audio/v1/agent/agents/$AGENT_ID/publish" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{ "config": { "mode": "realtime" } }'
    
    
    
    import os
    
    from fishaudio import FishAudio
    
    agents = FishAudio().agents  # reads FISH_API_KEY
    
    version = agents.publish(os.environ["AGENT_ID"], config={"mode": "realtime"})
    print(version.version_number, version.config.mode)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    const { agents } = new FishAudioClient(); // reads FISH_API_KEY
    
    const version = await agents.publish(process.env.AGENT_ID, {
      config: { mode: "realtime" },
    });
    console.log(version.version_number, version.config.mode);
    
    
    
    ctx := context.Background()
    client := fishaudio.NewClient() // reads FISH_API_KEY
    
    mode := fishaudio.AgentConfigPatchModeRealtime
    config := fishaudio.AgentConfigPatch{Mode: fishaudio.Value(mode)}
    version, err := client.Agents.Publish(ctx, os.Getenv("AGENT_ID"),
        &fishaudio.AgentsPublishParams{Config: fishaudio.Value(config)})
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(version.VersionNumber, version.Config.Mode)
    

The SDK examples need Python `fish-audio-sdk` 1.16.0, JavaScript `fish-audio` 0.15.0, or Go `fish-audio-go` v1.10.0, or later. To change only the draft, send `mode` to [Update Draft Config](https://docs.fish.audio/api-reference/endpoint/agent/update-draft-config). You can also send `mode` in `config` when you [create the agent](https://docs.fish.audio/api-reference/endpoint/agent/create-agent).

Callers get realtime mode after you [publish](https://docs.fish.audio/agents/deploy/versions-publishing). To hear it first, start a [preview call](https://docs.fish.audio/agents/test/preview-calls): it runs the draft. To switch back, set `mode` to `pipeline`, or pick **Pipeline** in the Builder, then publish. Voice calls run on the agent’s stored pipeline settings again, including any change you made to them while realtime mode was on.

## What a realtime call uses

Setting| On a realtime call  
---|---  
[System prompt](https://docs.fish.audio/agents/build/configuration#system-prompt)| Used. `realtime-1-mini` takes up to 32,000 tokens.  
[First message](https://docs.fish.audio/agents/build/configuration#first-message)| Used  
[Dynamic variables](https://docs.fish.audio/agents/build/dynamic-variables)| Used  
Tools (`tools`)| Used, including the built-in tools that [hang up](https://docs.fish.audio/agents/build/system-tools#hang-up-call) and [transfer](https://docs.fish.audio/agents/build/system-tools#transfer-call) the call  
Speech before a tool runs (a tool’s `pre_tool_speech`)| Not used. The model fills the wait itself.  
Voice (`voice.voice_id`)| Used. A [Live 3 voice](https://docs.fish.audio/agents/build/voice-language#live-3-voices) such as `clara` is spoken as its Voice Library counterpart.  
[Call duration](https://docs.fish.audio/agents/build/configuration#call-duration) (`conversation.max_duration_seconds`)| Used  
Language model (`llm`)| Kept, not used  
Speech recognition (`asr`)| Kept, not used  
Text-to-speech model (`voice.tts_model`)| Kept, not used  
Speech model (`voice.engine`)| Kept, not used. Not used on fallback calls either.  
[Turn-taking settings](https://docs.fish.audio/agents/build/configuration#turn-taking)| Kept, not used  
[Knowledge base](https://docs.fish.audio/agents/build/knowledge-base) documents| Not used  
  
The settings marked “Kept, not used” stay stored, and you can still change them. The language model, speech recognition, and text-to-speech model run any call that realtime mode does not take; see When realtime cannot take a call. The language model also runs the agent’s text conversations and its [tests](https://docs.fish.audio/agents/test/agent-tests), which run as text. A realtime call is billed at the conversation rate like any other call. It makes no language model calls, so a token-billed `llm` adds no LLM usage charge. See [Pricing](https://docs.fish.audio/agents/pricing).

## When realtime cannot take a call

A call that `realtime-1-mini` cannot take runs, from its start, on the agent’s speech recognition (`asr`), language model (`llm`), and text-to-speech model (`voice.tts_model`). This is also the case when the agent’s speech model is Live 3. The session reports this in `engine_fallbacks`: an entry whose `from.engine` is `realtime` and whose `to.engine` is `fish_tts`, for example with `reason` `engine_unavailable`. An empty `engine_fallbacks` means realtime took the call. Read it in the [session detail](https://docs.fish.audio/api-reference/endpoint/agent/get-agent-session) or in the [post-call webhook](https://docs.fish.audio/agents/monitor/webhooks).

## Going further

## Configuration

The prompt, first message, and turn-taking settings.

## Voice & language

The voice, speech model, and speech recognition the pipeline uses.

## Preview calls

Talk to the draft agent in the Builder before you publish.

## Versions & publishing

Turn the draft into a live version.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/build/realtime-mode.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/build/realtime-mode)

[Voice & Language](https://docs.fish.audio/agents/build/voice-language)[Background Sound & Voice Effect](https://docs.fish.audio/agents/build/background-sound-voice-effect)
