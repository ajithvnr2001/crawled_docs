---
url: https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech/
title: Text to Speech API - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-30T15:22:53.438911+00:00
---

# Text to Speech API - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech/

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    curl --fail --request POST https://api.fish.audio/v1/tts \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "mp3"
      }' \
      --output speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    audio = client.tts.convert(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="mp3",
    )
    Path("speech.mp3").write_bytes(audio)
    print("Wrote speech.mp3")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const stream = await client.textToSpeech.convert(
      {
        text: "Hello! Welcome to Fish Audio.",
        reference_id: "933563129e564b19a115bedd57b7406a",
        format: "mp3",
      },
      "s3-pro"
    );
    await writeFile("speech.mp3", stream);
    console.log("Wrote speech.mp3");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	params := &fishaudio.ConvertParams{
    		Text:        "Hello! Welcome to Fish Audio.",
    		ReferenceID: "933563129e564b19a115bedd57b7406a",
    		Model:       "s3-pro",
    		Format:      "mp3",
    	}
    	audio, err := client.TTS.Convert(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	err = os.WriteFile("speech.mp3", audio, 0o644)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Wrote speech.mp3")
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    Content-Type: audio/mpeg
    
    (the MP3 audio bytes)
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 2",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

TTS (v1)

# Text to Speech API

Copy pageCopy page

POST /v1/tts reference: JSON or MessagePack body, model header (default s3-pro), reference_id, prosody, latency, and MP3, WAV, PCM, or Opus output.

Copy pageCopy page

POST

/

v1

/

tts

Try it

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    curl --fail --request POST https://api.fish.audio/v1/tts \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "mp3"
      }' \
      --output speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    audio = client.tts.convert(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="mp3",
    )
    Path("speech.mp3").write_bytes(audio)
    print("Wrote speech.mp3")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const stream = await client.textToSpeech.convert(
      {
        text: "Hello! Welcome to Fish Audio.",
        reference_id: "933563129e564b19a115bedd57b7406a",
        format: "mp3",
      },
      "s3-pro"
    );
    await writeFile("speech.mp3", stream);
    console.log("Wrote speech.mp3");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	params := &fishaudio.ConvertParams{
    		Text:        "Hello! Welcome to Fish Audio.",
    		ReferenceID: "933563129e564b19a115bedd57b7406a",
    		Model:       "s3-pro",
    		Format:      "mp3",
    	}
    	audio, err := client.TTS.Convert(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	err = os.WriteFile("speech.mp3", audio, 0o644)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Wrote speech.mp3")
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    Content-Type: audio/mpeg
    
    (the MP3 audio bytes)
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 2",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

This endpoint accepts `application/json` and `application/msgpack`.An unknown model name in the `model` header, such as a typo (`s3-pro-fre`), is not an error: the request is served and billed as `s3-pro`. Check the spelling, above all for `s3-pro-free`.The maximum size of `text` in one request depends on the model: see [Text length](https://docs.fish.audio/features/text-to-speech#text-length).For best results, upload reference audio using the [create model](https://docs.fish.audio/api-reference/endpoint/model/create-model) before using this one. This improves speech quality and reduces latency.To upload audio clips directly, without pre-uploading, serialize the request body with MessagePack as per the [instructions](https://docs.fish.audio/features/text-to-speech#direct-api-messagepack).

Audio formats supported:

  * WAV / PCM 
    * Sample Rate: 8kHz, 16kHz, 24kHz, 32kHz, 44.1kHz
    * Default Sample Rate: 44.1kHz
    * 16-bit, mono
  * MP3 
    * Sample Rate: 32kHz, 44.1kHz
    * Default Sample Rate: 44.1kHz
    * mono
    * Bitrate: 64kbps, 128kbps (default), 192kbps
  * Opus 
    * Sample Rate: 48kHz
    * Default Sample Rate: 48kHz
    * mono
    * Bitrate: -1000 (auto, default), 24kbps, 32kbps, 48kbps, 64kbps



cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    curl --fail --request POST https://api.fish.audio/v1/tts \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: s3-pro" \
      --data '{
        "text": "Hello! Welcome to Fish Audio.",
        "reference_id": "933563129e564b19a115bedd57b7406a",
        "format": "mp3"
      }' \
      --output speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    audio = client.tts.convert(
        text="Hello! Welcome to Fish Audio.",
        reference_id="933563129e564b19a115bedd57b7406a",
        model="s3-pro",
        format="mp3",
    )
    Path("speech.mp3").write_bytes(audio)
    print("Wrote speech.mp3")
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const stream = await client.textToSpeech.convert(
      {
        text: "Hello! Welcome to Fish Audio.",
        reference_id: "933563129e564b19a115bedd57b7406a",
        format: "mp3",
      },
      "s3-pro"
    );
    await writeFile("speech.mp3", stream);
    console.log("Wrote speech.mp3");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	params := &fishaudio.ConvertParams{
    		Text:        "Hello! Welcome to Fish Audio.",
    		ReferenceID: "933563129e564b19a115bedd57b7406a",
    		Model:       "s3-pro",
    		Format:      "mp3",
    	}
    	audio, err := client.TTS.Convert(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	err = os.WriteFile("speech.mp3", audio, 0o644)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Wrote speech.mp3")
    }
    

200

400 Unknown reference_id

400 Missing text

401
    
    
    Content-Type: audio/mpeg
    
    (the MP3 audio bytes)
    
    
    
    {
      "message": "Reference not found",
      "status": 400
    }
    
    
    
    {
      "message": "Failed to parse json request body: missing field `text` at line 1 column 2",
      "status": 400
    }
    
    
    
    {
      "status": 401,
      "message": "Invalid Token"
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Headers

model

enum<string>

default:s3-pro

Specify which TTS model to use. Use `s3-pro-free` for the free developer tier. If omitted or set to an unrecognized value, the request falls back to `s3-pro`.

Available options: 

`s1`, 

`s2-pro`, 

`s2.1-pro`, 

`s2.1-pro-free`, 

`drama-3`, 

`s3-pro`, 

`s3-pro-free`

#### Body

application/jsonapplication/msgpackapplication/jsonapplication/msgpack

Request body for text-to-speech synthesis. Supports single-speaker synthesis on all compatible TTS models. Multi-speaker dialogue synthesis is available with `s3-pro`, `s3-pro-free`, the S2 family (`s2-pro`, `s2.1-pro`), and `drama-3`, not `s1`.

## Single Speaker

Provide either `reference_id` (string) pointing to a voice model, or `references` (array of ReferenceAudio) for zero-shot cloning.

## Multiple Speakers (Dialogue — `s3-pro`, `s3-pro-free`, S2 family and `drama-3`)

For multi-speaker synthesis, provide:

  * `reference_id`: array of voice model IDs, e.g., ["speaker-0-id", "speaker-1-id"]
  * `text`: use speaker tags `<|speaker:0|>`, `<|speaker:1|>`, etc. to indicate speaker changes, e.g., "<|speaker:0|>Hello!<|speaker:1|>Hi there!"



Alternatively, for zero-shot multi-speaker:

  * `references`: 2D array where each inner array contains references for one speaker
  * `reference_id`: array of identifiers (can be arbitrary strings for zero-shot)



## Example (Multi-Speaker with Model IDs)
    
    
    {
      "text": "<|speaker:0|>Good morning!<|speaker:1|>Good morning! How are you?<|speaker:0|>I'm great, thanks!",
      "reference_id": ["model-id-alice", "model-id-bob"]
    }
    

text

string

required

Text to convert to speech.

temperature

number

default:0.7

Controls expressiveness. Higher is more varied, lower is more consistent.

Required range: `0 <= x <= 1`

top_p

number

default:0.7

Controls diversity via nucleus sampling.

Required range: `0 <= x <= 1`

references

ReferenceAudio · object[]ReferenceAudio · object[][]ReferenceAudio · object[]ReferenceAudio · object[][]

Single speaker: array of reference audio samples

Show child attributes

reference_id

stringstring[]stringstring[]

Single speaker: voice model ID string

prosody

ProsodyControl · object | null

Speed and volume adjustments for the output.

Show child attributes

chunk_length

integer

default:300

Text segment size for processing.

Required range: `100 <= x <= 300`

normalize

boolean

default:true

Rewrites numbers, dates, units and symbols as spoken words before synthesis, improving stability. Uses `language` when it is set and otherwise detects the language of each text chunk.

language

string | null

BCP-47 language tag of the text, for example `en`, `es-MX` or `zh-CN`. Case-insensitive, and `_` is read as `-`. Used only by text normalization (how numbers, dates, units and symbols are spelled out before synthesis) and by word-timestamp alignment. It is not passed to the speech model and does not change the voice, accent or audio quality; a wrong tag only changes how those tokens are spelled out. Omit it, or send `auto` or an empty string, to detect the language per chunk. A tag without dedicated normalization rules skips normalization instead of failing. Without a region, Spanish follows Spain conventions; send `es-MX` for Mexican readings. When `normalize` is false it only affects word timestamps. For text that mixes languages, leave it unset.

Maximum string length: `35`

Pattern: `^[A-Za-z0-9_-]*$`

Example:

`"en"`

format

enum<string>

default:mp3

Output audio format.

Available options: 

`wav`, 

`pcm`, 

`mp3`, 

`opus`

sample_rate

integer | null

Audio sample rate in Hz. When null, uses the format's default (44100 Hz for most formats, 48000 Hz for opus).

mp3_bitrate

enum<integer>

default:128

MP3 bitrate in kbps. Only applies when format is mp3.

Available options: 

`64`, 

`128`, 

`192`

opus_bitrate

enum<integer>

default:-1000

Opus bitrate in bps. -1000 for automatic. Only applies when format is opus.

Available options: 

`-1000`, 

`24000`, 

`32000`, 

`48000`, 

`64000`

latency

enum<string>

default:balanced

Latency-quality trade-off. normal: best quality, balanced: reduced latency, low: lowest latency.

Available options: 

`low`, 

`normal`, 

`balanced`

max_new_tokens

integer

default:1024

Maximum audio tokens to generate per text chunk.

repetition_penalty

number

default:1.2

Penalty for repeating audio patterns. Values above 1.0 reduce repetition.

min_chunk_length

integer

default:50

Minimum characters before splitting into a new chunk.

Required range: `0 <= x <= 100`

condition_on_previous_chunks

boolean

default:true

Use previous audio as context for voice consistency.

early_stop_threshold

number

default:1

Early stopping threshold for batch processing.

Required range: `0 <= x <= 1`

features

string[]

Optional request-scoped TTS feature flags forwarded verbatim to the inference backend. Use ["quality-guard"] to enable the quality guard for this synthesis request. Feature availability is determined by the inference backend.

pronunciation_dictionary

PronunciationDictionaryRef · object

Reference to a server-managed pronunciation dictionary. The server resolves contents via the platform pronunciation-dictionaries API and forwards the full merged dictionary to the inference engine, which performs the substitution.

  * PronunciationDictionaryRef · object[]

  * PronunciationDictionaryInline · object[]




Show child attributes

#### Response

200

audio/mpeg

Request fulfilled, document follows

The response is of type `file`.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/openapi-v1/text-to-speech.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/openapi-v1/text-to-speech)

[Errors](https://docs.fish.audio/api-reference/errors)[Text to Speech Stream with Timestamps](https://docs.fish.audio/api-reference/endpoint/openapi-v1/text-to-speech-stream-with-timestamps)
