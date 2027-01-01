---
url: https://docs.fish.audio/developer-guide/compat/migrate-from-openrouter/
title: Migrate from OpenRouter - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:25.828422+00:00
---

# Migrate from OpenRouter - Fish Audio

> Source: https://docs.fish.audio/developer-guide/compat/migrate-from-openrouter/

## On this page

Back to top

  * Text to speech
    * temperature, top_p, repetition_penalty
  * Transcription
  * Model catalog
  * Error handling
  * Going further



Compatible APIs

# Migrate from OpenRouter

Copy pageCopy page

Point the official OpenRouter TypeScript SDK at Fish Audio: TTS, STT, and the model catalog.

Copy pageCopy page

You need a [Fish Audio API key](https://docs.fish.audio/developer-guide/getting-started/api-key) in `FISH_API_KEY`. Configure the client once. `serverURL` takes the `/api/v1` prefix:
    
    
    import { OpenRouter } from "@openrouter/sdk";
    
    // Without this check, the SDK would send your OPENROUTER_API_KEY to Fish Audio.
    if (!process.env.FISH_API_KEY) throw new Error("Set FISH_API_KEY to your Fish Audio API key.");
    const client = new OpenRouter({
      apiKey: process.env.FISH_API_KEY,
      serverURL: "https://api.fish.audio/compat/api/v1",
    });
    

From Python, OpenRouter’s own SDK works the same way: `pip install openrouter`, then pass `server_url`:
    
    
    import os
    
    from openrouter import OpenRouter
    
    client = OpenRouter(
        api_key=os.environ["FISH_API_KEY"],
        server_url="https://api.fish.audio/compat/api/v1",
    )
    
    res = client.tts.create_speech(
        model="fish-audio/s3-pro",
        input="Hello from Fish Audio!",
        voice="9a9cf47702da476aa4629e2506d4a857",  # Hannah, a public English voice
        response_format="mp3",
    )
    open("hello.mp3", "wb").write(res.read())
    

The OpenAI SDK works against the same base URL too; the Python tabs below use it.

Feature| Supported  
---|---  
Text to speech (streamed)| ✓  
Speech to text + word timestamps| ✓  
Model catalog| ✓ (not with the OpenRouter SDKs)  
`temperature` / `top_p` / `repetition_penalty`| ✓ (top level)  
`input_references` (stateless cloning)| ✓  
Chat-modality audio & Realtime| via the OpenAI SDK  
TTS character timestamps| –  
Voice library listing| –  
  
## Text to speech

Node

Python

curl
    
    
    import fs from "node:fs";
    
    const stream = await client.tts.createSpeech({
      speechRequest: {
        model: "fish-audio/s3-pro",
        input: "Hello from Fish Audio!",
        voice: "9a9cf47702da476aa4629e2506d4a857", // Hannah, a public English voice
        responseFormat: "mp3", // defaults to pcm when omitted
      },
    });
    
    const chunks = [];
    for await (const chunk of stream) chunks.push(chunk);
    fs.writeFileSync("hello.mp3", Buffer.concat(chunks));
    
    
    
    import os
    
    from openai import OpenAI
    
    client = OpenAI(
        base_url="https://api.fish.audio/compat/api/v1",
        api_key=os.environ["FISH_API_KEY"],
    )
    
    with client.audio.speech.with_streaming_response.create(
        model="fish-audio/s3-pro",
        input="Hello from Fish Audio!",
        voice="9a9cf47702da476aa4629e2506d4a857",  # Hannah, a public English voice
        response_format="mp3",
    ) as r:
        r.stream_to_file("hello.mp3")
    
    
    
    curl https://api.fish.audio/compat/api/v1/audio/speech \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -H "Content-Type: application/json" \
      -d '{"model": "fish-audio/s3-pro",
           "input": "Hello from Fish Audio!",
           "voice": "9a9cf47702da476aa4629e2506d4a857",
           "response_format": "mp3"}' \
      --output hello.mp3
    

The response is a `ReadableStream`: audio bytes arrive as they are synthesized. For the same voice on every call, pass a Fish [voice ID](https://docs.fish.audio/developer-guide/getting-started/migration#voices) in `voice`. Omitted or empty, it leaves the voice to the model. `input_references` (OpenRouter’s first-class field for stateless voice cloning, reference audio plus its transcript) is supported: no saved voice model required. Both SDKs carry the field on their `SpeechRequest` type (`inputReferences` in TypeScript, `input_references` in Python).

### `temperature`, `top_p`, `repetition_penalty`

These three sit **at the top level of the speech request body** , next to `model` and `input` (no `provider.options` wrapper required), matching what the catalog advertises in each model’s `supported_parameters`. `s3-pro` accepts them, but the service sets its sampling, so they don’t change the audio.
    
    
    {
      "model": "fish-audio/s2.1-pro",
      "input": "Hello from Fish Audio!",
      "voice": "9a9cf47702da476aa4629e2506d4a857",
      "response_format": "mp3",
      "temperature": 0.4,
      "top_p": 0.7,
      "repetition_penalty": 1.1
    }
    

Neither SDK’s speech type declares them, so they still have to go around the typed request: as raw JSON via `fetch`, or through the OpenAI SDK’s `extra_body`. The same three are also reachable through `provider.options.fish-audio` and the `X-Fish-*` headers, set [per request](https://docs.fish.audio/developer-guide/compat/capabilities#on-transcription-requests), and if you set a value two ways the more specific one wins: **`X-Fish-*` header beats `provider.options`, and `provider.options` beats the top level.** Everything else in the Fish parameter set (`latency`, `chunk_length`, `normalize`, `prosody`, references) is available only through those two channels, not at the top level. See [Fish-native parameters](https://docs.fish.audio/developer-guide/compat/capabilities#reaching-fish-native-parameters).

## Transcription

Node

Python

curl
    
    
    import fs from "node:fs";
    
    const audio = fs.readFileSync("hello.mp3");
    
    const result = await client.stt.createTranscriptionMultipart({
      requestBody: {
        model: "fish-audio/transcribe-2-pro",
        file: { fileName: "hello.mp3", content: audio },
      },
    });
    console.log(result.text);
    
    
    
    import os
    
    from openai import OpenAI
    
    client = OpenAI(
        base_url="https://api.fish.audio/compat/api/v1",
        api_key=os.environ["FISH_API_KEY"],
    )
    
    tr = client.audio.transcriptions.create(
        model="fish-audio/transcribe-2-pro",
        file=open("hello.mp3", "rb"),
    )
    print(tr.text)
    
    
    
    curl https://api.fish.audio/compat/api/v1/audio/transcriptions \
      -H "Authorization: Bearer $FISH_API_KEY" \
      -F model=fish-audio/transcribe-2-pro \
      -F file=@hello.mp3
    

JSON bodies with base64 `input_audio` also work, matching OpenRouter’s schema. For word-level timing, ask for `response_format="verbose_json"` together with `timestamp_granularities=["word"]`. For speaker labels, long recordings, and inline emotion cues, use [`transcribe-2-pro`](https://docs.fish.audio/features/speech-to-text) here: send `model: "fish-audio/transcribe-2-pro"`, as in the samples above.

## Model catalog

Node

Python

curl
    
    
    // The OpenRouter SDK's models.list() rejects this catalog (see below).
    const res = await fetch("https://api.fish.audio/compat/api/v1/models");
    if (!res.ok) throw new Error(await res.text());
    const { data } = (await res.json()) as { data: { id: string }[] };
    const ids = data.map(m => m.id);
    // ["fish-audio/s3-pro", "fish-audio/s3-pro-free", ...]
    
    
    
    import os
    
    from openai import OpenAI
    
    client = OpenAI(
        base_url="https://api.fish.audio/compat/api/v1",
        api_key=os.environ["FISH_API_KEY"],
    )
    
    ids = [m.id for m in client.models.list()]
    # ["fish-audio/s3-pro", "fish-audio/s3-pro-free", ...]
    
    
    
    # No auth required
    curl https://api.fish.audio/compat/api/v1/models
    

Entries follow the OpenRouter `Model` schema, except that they have no `endpoints` list. Fields with no Fish counterpart are explicitly `null` rather than missing, so `model.context_length` reads as `None`/`null` instead of raising. Because `endpoints` is missing, `models.list()` in the OpenRouter SDKs fails with `ResponseValidationError` (checked with `@openrouter/sdk` 1.5.250 and `openrouter` 1.3.316 for Python on December 17, 2026): read the catalog with plain HTTP, as in the Node tab, or with the OpenAI SDK. Four fields are always `null`: `context_length`, `default_parameters`, `per_request_limits`, and `supported_voices`. Six optional ones (`alias_target`, `benchmarks`, `expiration_date`, `hugging_face_id`, `knowledge_cutoff`, and `reasoning`) are simply absent; don’t write code that expects the key to exist. Filter with `output_modalities=speech` or `text` to list one direction only.

## Error handling

Errors use the OpenRouter envelope, with the HTTP status as an integer in `error.code`. Failures from the Fish Audio API surface as `type: "provider_error"` with their original status and `metadata.provider_name: "fish-audio"`; errors from the compatibility layer itself carry no `metadata`, just `code`, `message`, and `type`.

## Going further

## Compatibility

The full contract: mappings, limits, and explicit refusals.

## Fish-native parameters

Reach `latency`, `chunk_length`, `normalize`, and more via `provider.options` or per-request `X-Fish-*` headers.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/compat/migrate-from-openrouter.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/compat/migrate-from-openrouter)

[From OpenAI](https://docs.fish.audio/developer-guide/compat/migrate-from-openai)[From ElevenLabs](https://docs.fish.audio/developer-guide/compat/migrate-from-elevenlabs)
