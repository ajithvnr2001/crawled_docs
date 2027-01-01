---
url: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/voice-agent-loop/
title: Build a voice agent loop from a recorded file - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:22.099415+00:00
---

# Build a voice agent loop from a recorded file - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/voice-agent-loop/

## On this page

Back to top

  * Prerequisites
  * Recipe
  * Reply in the caller’s voice
  * Related



Realtime

# Build a voice agent loop from a recorded file

Copy pageCopy page

Transcribe an utterance, generate a reply with your own LLM, and stream that reply back out as speech

Copy pageCopy page

## Prerequisites

Create a Fish Audio account

Sign up for a free Fish Audio account to get started with our API.

  1. [Sign up on fish.audio](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=sign-up)
  2. Fill in your details to create an account, complete steps to verify your account.
  3. Log in to your account and open [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=developer-dashboard)



Get your API key

Once you have an account, you’ll need an API key to authenticate your requests.

  1. Log in and open [Get Started](https://fish.audio/app/developers/get-started/?utm_source=docs&utm_medium=prerequisites&utm_content=get-api-key)
  2. Click “Get your API key”: the key is created in one click and shown only once
  3. Copy your key and store it securely



Keep your API key secret! Never commit it to version control or share it publicly.

## Recipe

A voice agent is three stages chained together: [`asr.transcribe()`](https://docs.fish.audio/api-reference/sdk/python/resources#transcribe) turns the caller’s audio into text, your own LLM turns that text into a reply, and [`tts.stream()`](https://docs.fish.audio/api-reference/sdk/python/resources#stream) turns the reply back into speech. The transcript and the reply are just strings, so the only Fish Audio-specific parts are the first and last calls. Streaming the reply lets you start writing (or forwarding) audio before the whole sentence is synthesized. The recipe transcribes with `transcribe-2-pro`, the recommended model. Every tab selects it with the `model` request header, which the Python SDK sends for its `model` argument; without that header, the request is served and billed as `transcribe-2-pro`. Install the SDK first: `pip install --upgrade fish-audio-sdk` or `npm install fish-audio`.

The `model` argument of `asr.transcribe()` requires `fish-audio-sdk` 1.5.0 or later.

Synchronous

Asynchronous

JavaScript
    
    
    import re
    
    from fishaudio import FishAudio
    from fishaudio.utils import save
    
    client = FishAudio()
    
    def reply_from_llm(text: str) -> str:
        # ---- PLACEHOLDER ----
        # Call your own LLM here and return its reply as a string.
        # e.g. return openai_client.chat.completions.create(...).choices[0].message.content
        return f"You said: {text}. How can I help?"
    
    def voice_agent_turn(audio_path: str, out_path: str) -> str:
        with open(audio_path, "rb") as f:
            heard = client.asr.transcribe(
                audio=f.read(),
                model="transcribe-2-pro",
                include_timestamps=False,
            )
    
        # Drop speaker markers such as <|speaker:0|>; keep cues such as [laughter].
        said = re.sub(r"\s*<\|speaker:\d+\|>\s*", " ", heard.text).strip()
        reply = reply_from_llm(said)
    
        audio_stream = client.tts.stream(text=reply)
        save(audio_stream, out_path)  # writes chunks as they arrive
        return reply
    
    reply = voice_agent_turn("speech.wav", "reply.mp3")
    print("Agent:", reply)
    
    
    
    import asyncio
    import re
    
    from fishaudio import AsyncFishAudio
    from fishaudio.utils import save
    
    def reply_from_llm(text: str) -> str:
        # ---- PLACEHOLDER ----
        # Call your own LLM here and return its reply as a string.
        return f"You said: {text}. How can I help?"
    
    async def main():
        async with AsyncFishAudio() as client:
            with open("speech.wav", "rb") as f:
                heard = await client.asr.transcribe(
                    audio=f.read(),
                    model="transcribe-2-pro",
                    include_timestamps=False,
                )
    
            # Drop speaker markers such as <|speaker:0|>; keep cues such as [laughter].
            said = re.sub(r"\s*<\|speaker:\d+\|>\s*", " ", heard.text).strip()
            reply = reply_from_llm(said)
    
            audio_stream = await client.tts.stream(text=reply)
            with open("reply.mp3", "wb") as out:
                async for chunk in audio_stream:
                    out.write(chunk)
            print("Agent:", reply)
    
    asyncio.run(main())
    
    
    
    // Save as agent.mjs: top-level await needs an ES module
    import { FishAudioClient } from "fish-audio";
    import { readFile, writeFile } from "fs/promises";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    function replyFromLlm(text) {
      // ---- PLACEHOLDER ----
      // Call your own LLM here and return its reply as a string.
      // e.g. return openaiClient.chat.completions.create(...).choices[0].message.content
      return `You said: ${text}. How can I help?`;
    }
    
    async function voiceAgentTurn(audioPath, outPath) {
      const heard = await client.speechToText.convert({
        audio: new File([await readFile(audioPath)], audioPath),
        model: "transcribe-2-pro", // requires fish-audio 0.2.0 or later
        ignore_timestamps: true,
      });
    
      // Drop speaker markers such as <|speaker:0|>; keep cues such as [laughter].
      const said = heard.text.replace(/\s*<\|speaker:\d+\|>\s*/g, " ").trim();
      const reply = replyFromLlm(said);
    
      const stream = await client.textToSpeech.convert(
        { text: reply, format: "mp3" },
        "s3-pro"
      );
      const chunks = [];
      for await (const chunk of stream) chunks.push(Buffer.from(chunk));
      await writeFile(outPath, Buffer.concat(chunks));
      return reply;
    }
    
    const reply = await voiceAgentTurn("speech.wav", "reply.mp3");
    console.log("Agent:", reply);
    

`heard` is an [`ASRResponse`](https://docs.fish.audio/api-reference/sdk/python/types#asrresponse-objects): `heard.text` is the full transcript and `heard.duration` is the clip length in seconds. With `transcribe-2-pro`, `heard.text` can contain inline speaker markers such as `<|speaker:0|>` and cues such as `[laughter]`. The recipe removes the speaker markers before it calls your LLM and keeps the cues as context; see [Speaker markers](https://docs.fish.audio/features/speech-to-text#speaker-markers). The Python calls pass `include_timestamps=False`, and the JavaScript call `ignore_timestamps: true`, because the loop needs only the text, and word timestamps add processing time. Pass `language` as a hint only when you know the caller’s language: `transcribe-2-pro` uses it to transcribe. See [Language hints with transcribe-2-pro](https://docs.fish.audio/features/speech-to-text#language-hints-with-transcribe-2-pro).

For the lowest latency, feed your LLM’s token stream straight into [`stream_websocket()`](https://docs.fish.audio/api-reference/sdk/python/resources#stream_websocket) instead of waiting for the full reply string. See [Realtime: LLM tokens → speech](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-llm-to-speech).

## Reply in the caller’s voice

The recipe does not set a voice. To keep one voice across replies, pass the ID of a saved voice as `reference_id`. Passing `references` instead clones the speaker of the clip you just transcribed, for that request only. See [Instant voice cloning](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/instant-voice-cloning).

This recipe handles one recorded utterance at a time. To listen to a live conversation, with turn detection, interruptions and backchannels, see [Build a realtime voice agent](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent).

## Related

  * [Speech-to-Text guide](https://docs.fish.audio/features/speech-to-text)
  * [Build a realtime voice agent](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent)
  * [Realtime: LLM tokens → speech](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-llm-to-speech)
  * [Stream TTS to a file](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/streaming-to-file)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/cookbook/voice-agent-loop.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/cookbook/voice-agent-loop)

[Realtime: LLM tokens → speech](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-llm-to-speech)[Build a realtime voice agent: streaming speech in, reply, speech out](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-voice-agent)
