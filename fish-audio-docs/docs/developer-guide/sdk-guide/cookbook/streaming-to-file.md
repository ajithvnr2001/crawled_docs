---
url: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/streaming-to-file/
title: Stream TTS to a file - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:43.979594+00:00
---

# Stream TTS to a file - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/streaming-to-file/

## On this page

Back to top

  * Prerequisites
  * Recipe
  * Collect instead of iterate
  * Related



Text to Speech

# Stream TTS to a file

Copy pageCopy page

Generate long audio and write it to disk chunk-by-chunk, without buffering it all in memory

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

For long text, use [`stream()`](https://docs.fish.audio/api-reference/sdk/python/resources#stream) and write each chunk as it arrives instead of holding the whole file in memory. Install the SDK first: `pip install fish-audio-sdk` or `npm install fish-audio`.

Synchronous

Asynchronous

JavaScript
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()
    
    with open("output.mp3", "wb") as f:
        for chunk in client.tts.stream(text="A very long passage of text...", model="s3-pro"):
            f.write(chunk)
    
    
    
    import asyncio
    from fishaudio import AsyncFishAudio
    
    async def main():
        async with AsyncFishAudio() as client:
            audio_stream = await client.tts.stream(text="A very long passage of text...", model="s3-pro")
            with open("output.mp3", "wb") as f:
                async for chunk in audio_stream:
                    f.write(chunk)
    
    asyncio.run(main())
    
    
    
    // Save as stream.mjs: top-level await needs an ES module
    import { FishAudioClient } from "fish-audio";
    import { createWriteStream } from "fs";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    // convert() returns a ReadableStream<Uint8Array>. Iterate it and write each
    // chunk as it arrives, so you never hold the whole file in memory.
    const stream = await client.textToSpeech.convert(
      { text: "A very long passage of text...", format: "mp3" },
      "s3-pro"
    );
    
    const file = createWriteStream("output.mp3");
    for await (const chunk of stream) {
      file.write(Buffer.from(chunk));
    }
    file.end();
    

## Collect instead of iterate

If you just want the full bytes, call `.collect()`:
    
    
    audio = client.tts.stream(text="Hello!", model="s3-pro").collect()  # -> bytes
    

`convert()` already returns the complete audio as `bytes`. Reach for `stream()` when you want to start writing/forwarding bytes before generation finishes, or to avoid buffering large files.

## Related

  * [Text-to-Speech guide](https://docs.fish.audio/features/text-to-speech)
  * [Realtime: LLM tokens → speech](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-llm-to-speech)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/cookbook/streaming-to-file.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/cookbook/streaming-to-file)

[Errors & Retries](https://docs.fish.audio/developer-guide/sdk-guide/python/errors)[Telephony-grade audio (8 kHz) for IVR and phone](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/telephony-8khz-audio)
