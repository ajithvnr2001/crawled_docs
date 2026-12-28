---
url: https://docs.fish.audio/features/choose-voice-agent/
title: Choose how to build a voice agent - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:58.616548+00:00
---

# Choose how to build a voice agent - Fish Audio

> Source: https://docs.fish.audio/features/choose-voice-agent/

## On this page

Back to top

  * Who runs each part
  * Compare
  * Agent Platform
  * Fish Realtime
  * Duplex API
  * Your own pipeline



Build a Voice Agent

# Choose how to build a voice agent

Copy pageCopy page

Four ways to build an AI agent that talks with callers: from Fish Audio running all of it to you assembling each part yourself. With Agent Platform or Fish Realtime, one account and one API key cover listening, thinking (the LLM), and speaking.

Copy pageCopy page

## Agent Platform

Nothing built yet, or you need a phone number: Fish Audio runs the agent and every call.

## Fish Realtime

The agent should hear how the caller sounds (tone, hesitation, sighs): one AI model hears the voice itself and answers aloud.

## Duplex API

Your own chatbot or AI model (LLM) writes the replies; Fish Audio listens, speaks, and knows when to talk or stop.

## Your own pipeline

You pick every part, or bring a model you trained (fine-tuned): speech recognition, LLM, voice.

## Who runs each part

Option| Listen| Think| Speak| Phone and hosting  
---|---|---|---|---  
**[Agent Platform](https://docs.fish.audio/agents/overview)** [From $0.0325 / min through Dec 31](https://docs.fish.audio/agents/pricing) ListenThinkSpeakPhone and hosting| Fish Audio hosts it all. Use our LLM or bring your own.  
**[Fish Realtime](https://docs.fish.audio/features/fish-realtime)** $1.20 / session hour ListenThinkSpeakPhone and hosting| Fish Audio: one speech-to-speech model| You  
**[Duplex API](https://docs.fish.audio/features/duplex-api)** $1.00 / session hour One connection. Turn‑taking included. ListenThinkSpeakPhone and hosting| Fish AudioYour LLMFish Audio| You  
**Your own pipeline** [Billed per API](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits) Three APIs you connect. ListenThinkSpeakPhone and hosting| [Speech to Text](https://docs.fish.audio/features/speech-to-text/realtime)| Your LLM| [Text to Speech](https://docs.fish.audio/features/text-to-speech/realtime)| You  
  
## Compare

Compare| Agent Platform| Fish Realtime| Duplex API| Your own pipeline  
---|---|---|---|---  
Hears tone of voice| Only in realtime mode¹| Yes (Realtime1-Mini)| If your own model reads the audio| No: a transcript  
You can replace| LLM¹, voice, speech recognition¹| Voice| LLM, voice, speech recognition| Every part, turn-taking included  
Languages| 52¹| [Evaluated on English calls only](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#language)| 8| 52 language hints for speech to text, 68 for text to speech  
Price| From [$0.0325 / min](https://docs.fish.audio/agents/pricing) through Dec 31, 2026| [$1.20 / session hour](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#fish-realtime)| [$1.00 / session hour](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#duplex-api) \+ your LLM| [$0.12 / session hour](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#api-pricing) speech to text through Dec 31, 2026, + text to speech and your LLM  
  
¹ Agent Platform: the default, Live 3, listens itself and speaks 8 languages; a text-to-speech voice (the cascade) speaks the others and listens through speech recognition, Deepgram Nova-3 by default. [Realtime mode](https://docs.fish.audio/agents/build/realtime-mode) runs Realtime1-Mini alone, without your LLM or speech recognition, evaluated on English calls only; picked as the LLM of a pipeline, it reads the transcript.

## Agent Platform

  * **Call:** no code for an inbound call to a bound phone number or a [public agent](https://docs.fish.audio/agents/deploy/public-agents) (the widget included); an [outbound call](https://docs.fish.audio/agents/telephony/outbound-calls) is `POST /v1/agent/phone-calls`. For a [private agent](https://docs.fish.audio/agents/deploy/authenticated-sessions), your server creates a join token per call with `POST /v1/agent/sessions`, and your app joins with its `livekit_url` and `token`:



  * Python

  * JavaScript

  * Go



    
    
    # fish-audio-sdk 1.13.0 or later
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    session = client.agents.sessions.create(agent_id=agent_id)
    
    
    
    // fish-audio 0.11.0 or later
    import { FishAudioClient } from "fish-audio";
    
    const client = new FishAudioClient(); // reads FISH_API_KEY
    const session = await client.agents.sessions.create({
      agent_id,
    });
    
    
    
    // fish-audio-go v1.8.0 or later
    import fishaudio "github.com/fishaudio/fish-audio-go"
    
    client := fishaudio.NewClient() // reads FISH_API_KEY
    payload := &fishaudio.AgentSessionCreatePayload{
    	AgentID: agentID,
    }
    session, err := client.Agents.Sessions.Create(ctx, payload)
    // session.LivekitURL, session.Token
    

  * **Price:** phone calls add a surcharge ([Agents pricing](https://docs.fish.audio/agents/pricing)).
  * [Agents quickstart →](https://docs.fish.audio/agents/quickstart)



## Fish Realtime

  * **Call:** `wss://api.fish.audio/v1/realtime?model=realtime-1-mini` on the OpenAI Realtime protocol, or `POST /v1/chat/completions` when your app takes the turns. No Fish Audio SDK client; use the OpenAI SDK:



  * Python

  * JavaScript

  * Go



    
    
    # pip install "openai[realtime]"
    from openai import AsyncOpenAI
    
    client = AsyncOpenAI(
        base_url="https://api.fish.audio/v1",
        api_key=fish_api_key,
    )
    model = "realtime-1-mini"
    async with client.realtime.connect(model=model) as conn:
        ...
    
    
    
    // npm install openai ws
    import OpenAI from "openai";
    import { OpenAIRealtimeWS } from "openai/realtime/ws";
    
    const client = new OpenAI({
      apiKey: fishApiKey,
      baseURL: "https://api.fish.audio/v1",
    });
    const rt = await OpenAIRealtimeWS.create(client, {
      model: "realtime-1-mini",
    });
    
    
    
    // go get github.com/openai/openai-go/v3
    import (
    	"github.com/openai/openai-go/v3"
    	"github.com/openai/openai-go/v3/option"
    	"github.com/openai/openai-go/v3/realtime"
    )
    
    client := openai.NewClient(
    	option.WithAPIKey(fishAPIKey),
    	option.WithBaseURL("https://api.fish.audio/v1"),
    )
    conn, err := client.Realtime.Connect(ctx,
    	realtime.RealtimeConnectionOptions{},
    	option.WithQuery("model", "realtime-1-mini"),
    )
    

  * **LiveKit, through LiveKit Inference:** `AgentSession(llm="fishaudio/realtime-1-mini")`, with LiveKit credentials (Python, `livekit-agents` 1.9.4 or later).
  * **[LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit), with your Fish Audio key:** `AgentSession(llm=fishaudio.realtime.RealtimeModel())` after `from livekit.plugins import fishaudio` (`livekit-plugins-fishaudio` 1.9.3 or later; Node.js: `@livekit/agents-plugin-fishaudio` 1.12.1 or later).
  * **[Pipecat](https://docs.fish.audio/developer-guide/integrations/pipecat):** no Realtime API service; [Chat Completions](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions) works through `OpenAILLMService(api_key=os.environ["FISH_API_KEY"], base_url="https://api.fish.audio/v1", settings=OpenAILLMService.Settings(model="realtime-1-mini"))` from `pipecat.services.openai.llm` (text replies, `pipecat-ai` 1.19.0 or later).
  * **Price:** Chat Completions is billed by tokens ([Fish Realtime pricing](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#fish-realtime)).
  * [Quickstart →](https://docs.fish.audio/api-reference/endpoint/websocket/realtime#quickstart)



## Duplex API

Live 3 (`live-3`) is the model, also on the Agent Platform; the Duplex API is the product, `wss://api.fish.audio/v1/duplex/converse` its endpoint, `ConverseModel` its LiveKit class.

  * Python

  * JavaScript

  * Go



    
    
    # fish-audio-sdk 1.16.0 or later
    from fishaudio import DuplexAudioConfig, FishAudio
    
    cfg = DuplexAudioConfig(
        encoding="pcm_s16le", sample_rate=16000
    )
    duplex = FishAudio().duplex
    with duplex.converse(audio_stream, audio=cfg) as call:
        for event in call:
            if (
                event.type == "turn.committed"
                and event.kind == "turn"
            ):
                call.reply_text(
                    f"r-{event.turn_id}", reply, last=True
                )
    
    
    
    // fish-audio 0.15.0 or later, Node.js only
    import { FishAudioClient } from "fish-audio";
    
    const call = new FishAudioClient().duplex.converse(
      { audio: { encoding: "pcm_s16le", sample_rate: 16000 } },
      audioStream,
    );
    for await (const event of call) {
      if (
        event.type === "turn.committed" &&
        event.kind === "turn"
      ) {
        const id = `r-${event.turn_id}`;
        call.replyText(id, reply, { last: true })
          .catch(console.error);
      }
    }
    
    
    
    // fish-audio-go v1.10.0 or later
    import fishaudio "github.com/fishaudio/fish-audio-go"
    
    client := fishaudio.NewClient()
    cfg := fishaudio.DuplexAudioConfig{
    	Encoding:   fishaudio.DuplexEncodingPCMS16LE,
    	SampleRate: 16000,
    }
    params := &fishaudio.DuplexParams{Audio: cfg}
    stream, err := client.Duplex.Converse(
    	ctx, audio, params, nil)
    opts := &fishaudio.DuplexReplyTextOptions{Last: true}
    for stream.Next() {
    	switch e := stream.Event().(type) {
    	case *fishaudio.DuplexTurnCommittedEvent:
    		if e.Kind != "turn" {
    			break
    		}
    		id := "r-" + e.TurnID
    		err = stream.ReplyText(id, reply, opts)
    	}
    }
    

  * **Audio-only turns:** with `turns.transcription: false`, Fish Audio marks each turn in the audio instead of transcribing it, for your own recognizer or an LLM that reads audio (Python 1.18.0, JavaScript 0.17.0, Go v1.12.0 or later).
  * **[LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit):** `AgentSession(llm=fishaudio.realtime.ConverseModel(llm=...))` after `from livekit.plugins import fishaudio`, with your Fish Audio key (Python, `livekit-plugins-fishaudio` 1.9.2 or later). It always transcribes the caller: your LLM gets text.
  * **[Pipecat](https://docs.fish.audio/developer-guide/integrations/pipecat):** no Duplex API service yet.
  * **Price:** [Duplex API pricing](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#duplex-api).
  * [Quickstart →](https://docs.fish.audio/features/duplex-api#connect-with-an-sdk)



## Your own pipeline

  * **Pick it when:** you need a fallback for each part, or text logs of every step (the cascade).
  * **Call:** [speech to text](https://docs.fish.audio/features/speech-to-text/realtime) on `wss://api.fish.audio/v1/asr/realtime`, [text to speech](https://docs.fish.audio/features/text-to-speech/realtime) on `wss://api.fish.audio/v1/tts/live`. Each turn’s final text is the `committed` event.



  * Python

  * JavaScript

  * Go



    
    
    # fish-audio-sdk 1.12.0 or later
    from fishaudio import FishAudio
    
    client = FishAudio()
    events = client.asr.stream_websocket(
        audio_chunks, model="transcribe-stream-2"
    )
    audio = client.tts.stream_websocket(
        text_chunks, model="s3-pro"
    )
    
    
    
    // fish-audio 0.9.0 or later, Node.js only
    import { FishAudioClient } from "fish-audio";
    
    const client = new FishAudioClient();
    const events = client.speechToText.convertRealtime(
      { model: "transcribe-stream-2" },
      audioChunks,
    );
    const speech = await client.textToSpeech.convertRealtime(
      { text: "" }, textChunks, "s3-pro",
    );
    
    
    
    // fish-audio-go v1.6.0 or later
    import fishaudio "github.com/fishaudio/fish-audio-go"
    
    client := fishaudio.NewClient()
    asr := &fishaudio.ASRRealtimeParams{
    	Model: fishaudio.ASRModelTranscribeStream2,
    }
    events, err := client.ASR.StreamWebSocket(
    	ctx, audio, asr, nil)
    tts := &fishaudio.StreamParams{Model: fishaudio.ModelS3Pro}
    speech, err := client.TTS.StreamWebSocket(
    	ctx, text, tts, nil)
    

  * **[LiveKit](https://docs.fish.audio/developer-guide/integrations/livekit):** `AgentSession(stt="fishaudio/transcribe-stream-2", llm=..., tts="fishaudio/s3-pro")` through LiveKit Inference (no Fish Audio key; Python, `livekit-agents` 1.9.4 or later). With your Fish Audio key: `fishaudio.STT()` (Python only) and `fishaudio.TTS()` from `livekit.plugins`, which use these models by default since `livekit-plugins-fishaudio` 1.9.1.
  * **[Pipecat](https://docs.fish.audio/developer-guide/integrations/pipecat):** `FishAudioTTSService` speaks (`pipecat-ai[fish]`, `s3-pro` by default since `pipecat-ai` 1.19.0); no Fish Speech to Text service yet.
  * [Quickstart →](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/choose-voice-agent.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/choose-voice-agent)

[Web App](https://docs.fish.audio/overview/platform)[Fish Realtime](https://docs.fish.audio/features/fish-realtime)
