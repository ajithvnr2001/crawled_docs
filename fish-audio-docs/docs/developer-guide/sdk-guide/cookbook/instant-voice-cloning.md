---
url: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/instant-voice-cloning/
title: Instant voice cloning - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:58.706272+00:00
---

# Instant voice cloning - Fish Audio

> Source: https://docs.fish.audio/developer-guide/sdk-guide/cookbook/instant-voice-cloning/

## On this page

Back to top

  * Prerequisites
  * Recipe
  * Reuse a voice across many requests
  * Related



Voice Cloning

# Instant voice cloning

Copy pageCopy page

Clone a voice from a short clip: save it with the audio alone, no transcript needed, or send the clip and its transcript with one request

Copy pageCopy page

  * **Only the audio:** [save the voice once](https://docs.fish.audio/features/voice-cloning#quick-start) and use its id. No transcript needed.
  * **The audio and its exact transcript:** send both with the request, as in the recipe. No voice model is created.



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

Pass a [`ReferenceAudio`](https://docs.fish.audio/api-reference/sdk/python/types#referenceaudio-objects) (raw audio bytes and the text of the clip) on the `convert` call. The clone applies to that request only. Install the SDK first: `pip install fish-audio-sdk` or `npm install fish-audio`. Download an 18-second sample clip to run the examples as written, or use your own recording and its transcript:
    
    
    curl -fO https://docs.fish.audio/samples/sample-voice.mp3
    

Synchronous

Asynchronous

JavaScript
    
    
    from fishaudio import FishAudio
    from fishaudio.types import ReferenceAudio
    from fishaudio.utils import save
    
    client = FishAudio()
    
    with open("sample-voice.mp3", "rb") as f:
        audio = client.tts.convert(
            text="This sentence is spoken in the cloned voice.",
            references=[ReferenceAudio(
                audio=f.read(),
                text=(
                    "Hello, and thank you for trying Fish Audio. "
                    "This recording is a short reference sample for "
                    "voice cloning. It has one speaker, a quiet "
                    "room, and clear, steady speech, which is all a "
                    "good clone needs. Upload it, and you will hear "
                    "new sentences spoken in this same voice."
                ),
            )],
            model="s3-pro",
        )
    
    save(audio, "cloned.mp3")
    
    
    
    import asyncio
    from fishaudio import AsyncFishAudio
    from fishaudio.types import ReferenceAudio
    from fishaudio.utils import save
    
    async def main():
        async with AsyncFishAudio() as client:
            with open("sample-voice.mp3", "rb") as f:
                audio = await client.tts.convert(
                    text="This sentence is spoken in the cloned voice.",
                    references=[ReferenceAudio(
                        audio=f.read(),
                        text=(
                            "Hello, and thank you for trying Fish Audio. "
                            "This recording is a short reference sample for "
                            "voice cloning. It has one speaker, a quiet "
                            "room, and clear, steady speech, which is all a "
                            "good clone needs. Upload it, and you will hear "
                            "new sentences spoken in this same voice."
                        ),
                    )],
                    model="s3-pro",
                )
        save(audio, "cloned.mp3")
    
    asyncio.run(main())
    
    
    
    // Save as clone.mjs: top-level await needs an ES module
    import { FishAudioClient } from "fish-audio";
    import { readFile, writeFile } from "fs/promises";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    const reference = new File(
      [await readFile("sample-voice.mp3")],
      "sample-voice.mp3",
    );
    
    const stream = await client.textToSpeech.convert(
      {
        text: "This sentence is spoken in the cloned voice.",
        references: [
          {
            audio: reference,
            text:
              "Hello, and thank you for trying Fish Audio. " +
              "This recording is a short reference sample for " +
              "voice cloning. It has one speaker, a quiet " +
              "room, and clear, steady speech, which is all a " +
              "good clone needs. Upload it, and you will hear " +
              "new sentences spoken in this same voice.",
          },
        ],
        format: "mp3",
      },
      "s3-pro",
    );
    
    const chunks = [];
    for await (const chunk of stream) chunks.push(Buffer.from(chunk));
    
    await writeFile("cloned.mp3", Buffer.concat(chunks));
    

Use 10–30 s of clean speech, and make `text` match the audio exactly (including punctuation) for the best prosody.

## Reuse a voice across many requests

Create a persistent model from the audio and pass its id as `reference_id`. When you no longer need it, [delete it](https://docs.fish.audio/features/manage-voices). See the [Voice Cloning guide](https://docs.fish.audio/features/voice-cloning). A new voice is usually `trained` right away. If its `state` is still `created` or `training`, [wait until it is ready](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/clone-and-wait-until-ready) before you use the id.
    
    
    with open("sample-voice.mp3", "rb") as f:
        voice = client.voices.create(title="My Voice", voices=[f.read()])
    
    audio = client.tts.convert(text="Reusing my saved voice.", reference_id=voice.id)
    

## Related

  * [Voice Cloning guide](https://docs.fish.audio/features/voice-cloning)
  * [Stream TTS to a file](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/streaming-to-file)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/sdk-guide/cookbook/instant-voice-cloning.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/sdk-guide/cookbook/instant-voice-cloning)

[Transcribe a live audio stream in realtime](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/realtime-transcription)[Clone a voice and wait until it is ready](https://docs.fish.audio/developer-guide/sdk-guide/cookbook/clone-and-wait-until-ready)
