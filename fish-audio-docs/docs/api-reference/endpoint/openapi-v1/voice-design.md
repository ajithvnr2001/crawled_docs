---
url: https://docs.fish.audio/api-reference/endpoint/openapi-v1/voice-design/
title: Voice Design API - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:46.300097+00:00
---

# Voice Design API - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/openapi-v1/voice-design/

cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST https://api.fish.audio/v1/voice-design \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: voice-design-1" \
      --data '{
        "instruction": "Warm, confident studio narrator with a natural tone",
        "reference_text": "Welcome to Fish Audio.",
        "language": "en",
        "n": 2
      }' \
      --output candidates.json
    
    
    
    import base64
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for Voice Design yet; client.request() sends it.
    response = client.request(
        "POST",
        "/v1/voice-design",
        body={
            "instruction": "Warm, confident studio narrator with a natural tone",
            "reference_text": "Welcome to Fish Audio.",
            "language": "en",
            "n": 2,
        },
        request_options={"additional_headers": {"model": "voice-design-1"}},
    )
    for candidate in response.json()["candidates"]:
        name = f"candidate-{candidate['index']}.wav"
        Path(name).write_bytes(base64.b64decode(candidate["audio_base64"]))
        print("Wrote", name)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = { candidates: { index: number; audio_base64: string }[] };
    
    // The SDK has no method for Voice Design yet; client.request() sends it.
    const data = await client.request<Result>(
      "POST",
      "/v1/voice-design",
      {
        body: {
          instruction: "Warm, confident studio narrator with a natural tone",
          reference_text: "Welcome to Fish Audio.",
          language: "en",
          n: 2,
        },
      },
      { headers: { model: "voice-design-1" } }
    );
    for (const candidate of data.candidates) {
      const name = `candidate-${candidate.index}.wav`;
      await writeFile(name, Buffer.from(candidate.audio_base64, "base64"));
      console.log("Wrote", name);
    }
    
    
    
    package main
    
    import (
    	"context"
    	"encoding/base64"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for Voice Design yet; client.Request sends it.
    	resp, err := client.Request(ctx, "POST", "/v1/voice-design", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"instruction":    "Warm, confident studio narrator with a natural tone",
    			"reference_text": "Welcome to Fish Audio.",
    			"language":       "en",
    			"n":              2,
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "voice-design-1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Candidates []struct {
    			Index       int    `json:"index"`
    			AudioBase64 string `json:"audio_base64"`
    		} `json:"candidates"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, candidate := range data.Candidates {
    		audio, err := base64.StdEncoding.DecodeString(candidate.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		name := fmt.Sprintf("candidate-%d.wav", candidate.Index)
    		if err := os.WriteFile(name, audio, 0o644); err != nil {
    			log.Fatal(err)
    		}
    		fmt.Println("Wrote", name)
    	}
    }
    

200

422 Missing instruction
    
    
    {
      "candidates": [
        {
          "id": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "index": 0,
          "audio_base64": "UklGRiTgAQBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1393,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: adult (30s)\nTone: warm, resonant, deep\nEmotion: confident, welcoming\nPacing: normal pace\nLoudness: medium\nReverb: low\nDescription: A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "adult (30s)",
            "tone": "warm, resonant, deep",
            "emotion": "confident, welcoming",
            "pacing": "normal pace",
            "speed_factor": "1.0",
            "description": "A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "signature": "v1:e3204b223…"
        },
        {
          "id": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "index": 1,
          "audio_base64": "UklGRiQQAgBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1533,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: middle-aged (40s-50s)\nTone: resonant, mature, smooth\nEmotion: assured, professional\nPacing: deliberate\nLoudness: medium\nReverb: low\nDescription: A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "middle-aged (40s-50s)",
            "tone": "resonant, mature, smooth",
            "emotion": "assured, professional",
            "pacing": "deliberate",
            "speed_factor": "0.9",
            "description": "A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "signature": "v1:f13937a8c…"
        }
      ]
    }
    
    
    
    {
      "detail": [
        {
          "type": "missing",
          "loc": ["body", "instruction"],
          "msg": "Field required",
          "input": { "n": 1 }
        }
      ]
    }
    

Voice Design

# Voice Design API

Copy pageCopy page

POST /v1/voice-design: generate candidate voices from a text instruction and get them back as base64 audio

Copy pageCopy page

POST

/

v1

/

voice-design

Try it

cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST https://api.fish.audio/v1/voice-design \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: voice-design-1" \
      --data '{
        "instruction": "Warm, confident studio narrator with a natural tone",
        "reference_text": "Welcome to Fish Audio.",
        "language": "en",
        "n": 2
      }' \
      --output candidates.json
    
    
    
    import base64
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for Voice Design yet; client.request() sends it.
    response = client.request(
        "POST",
        "/v1/voice-design",
        body={
            "instruction": "Warm, confident studio narrator with a natural tone",
            "reference_text": "Welcome to Fish Audio.",
            "language": "en",
            "n": 2,
        },
        request_options={"additional_headers": {"model": "voice-design-1"}},
    )
    for candidate in response.json()["candidates"]:
        name = f"candidate-{candidate['index']}.wav"
        Path(name).write_bytes(base64.b64decode(candidate["audio_base64"]))
        print("Wrote", name)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = { candidates: { index: number; audio_base64: string }[] };
    
    // The SDK has no method for Voice Design yet; client.request() sends it.
    const data = await client.request<Result>(
      "POST",
      "/v1/voice-design",
      {
        body: {
          instruction: "Warm, confident studio narrator with a natural tone",
          reference_text: "Welcome to Fish Audio.",
          language: "en",
          n: 2,
        },
      },
      { headers: { model: "voice-design-1" } }
    );
    for (const candidate of data.candidates) {
      const name = `candidate-${candidate.index}.wav`;
      await writeFile(name, Buffer.from(candidate.audio_base64, "base64"));
      console.log("Wrote", name);
    }
    
    
    
    package main
    
    import (
    	"context"
    	"encoding/base64"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for Voice Design yet; client.Request sends it.
    	resp, err := client.Request(ctx, "POST", "/v1/voice-design", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"instruction":    "Warm, confident studio narrator with a natural tone",
    			"reference_text": "Welcome to Fish Audio.",
    			"language":       "en",
    			"n":              2,
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "voice-design-1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Candidates []struct {
    			Index       int    `json:"index"`
    			AudioBase64 string `json:"audio_base64"`
    		} `json:"candidates"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, candidate := range data.Candidates {
    		audio, err := base64.StdEncoding.DecodeString(candidate.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		name := fmt.Sprintf("candidate-%d.wav", candidate.Index)
    		if err := os.WriteFile(name, audio, 0o644); err != nil {
    			log.Fatal(err)
    		}
    		fmt.Println("Wrote", name)
    	}
    }
    

200

422 Missing instruction
    
    
    {
      "candidates": [
        {
          "id": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "index": 0,
          "audio_base64": "UklGRiTgAQBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1393,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: adult (30s)\nTone: warm, resonant, deep\nEmotion: confident, welcoming\nPacing: normal pace\nLoudness: medium\nReverb: low\nDescription: A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "adult (30s)",
            "tone": "warm, resonant, deep",
            "emotion": "confident, welcoming",
            "pacing": "normal pace",
            "speed_factor": "1.0",
            "description": "A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "signature": "v1:e3204b223…"
        },
        {
          "id": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "index": 1,
          "audio_base64": "UklGRiQQAgBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1533,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: middle-aged (40s-50s)\nTone: resonant, mature, smooth\nEmotion: assured, professional\nPacing: deliberate\nLoudness: medium\nReverb: low\nDescription: A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "middle-aged (40s-50s)",
            "tone": "resonant, mature, smooth",
            "emotion": "assured, professional",
            "pacing": "deliberate",
            "speed_factor": "0.9",
            "description": "A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "signature": "v1:f13937a8c…"
        }
      ]
    }
    
    
    
    {
      "detail": [
        {
          "type": "missing",
          "loc": ["body", "instruction"],
          "msg": "Field required",
          "input": { "n": 1 }
        }
      ]
    }
    

This endpoint only accepts `application/json`.You must include the `model: voice-design-1` header. Extra request fields are rejected.

A successful request returns generated voice candidates with `audio_base64` audio payloads. Decode the base64 value to write the candidate audio to a file.

## Example
    
    
    curl --request POST https://api.fish.audio/v1/voice-design \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: voice-design-1" \
      --data '{
        "instruction": "Warm, confident studio narrator with a natural tone",
        "reference_text": "Welcome to Fish Audio.",
        "language": "en",
        "n": 2,
        "speed": 1,
        "num_step": 32,
        "guidance_scale": 2,
        "instruct_guidance_scale": 0,
        "seed": 42
      }'
    

## Usage notes

  * `instruction` is required and must be 1 to 2000 characters.
  * `reference_text` is optional preview text and can be up to 150 characters.
  * `n` controls how many candidates are returned. The supported range is 1 to 4.
  * `seed` is optional and can help reproduce candidate generation.
  * The endpoint is stateless: it does not create batches, samples, voice models, or presigned URLs.
  * Billing happens once per successful generation request, not once per candidate.



cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST https://api.fish.audio/v1/voice-design \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --header "model: voice-design-1" \
      --data '{
        "instruction": "Warm, confident studio narrator with a natural tone",
        "reference_text": "Welcome to Fish Audio.",
        "language": "en",
        "n": 2
      }' \
      --output candidates.json
    
    
    
    import base64
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for Voice Design yet; client.request() sends it.
    response = client.request(
        "POST",
        "/v1/voice-design",
        body={
            "instruction": "Warm, confident studio narrator with a natural tone",
            "reference_text": "Welcome to Fish Audio.",
            "language": "en",
            "n": 2,
        },
        request_options={"additional_headers": {"model": "voice-design-1"}},
    )
    for candidate in response.json()["candidates"]:
        name = f"candidate-{candidate['index']}.wav"
        Path(name).write_bytes(base64.b64decode(candidate["audio_base64"]))
        print("Wrote", name)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { writeFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = { candidates: { index: number; audio_base64: string }[] };
    
    // The SDK has no method for Voice Design yet; client.request() sends it.
    const data = await client.request<Result>(
      "POST",
      "/v1/voice-design",
      {
        body: {
          instruction: "Warm, confident studio narrator with a natural tone",
          reference_text: "Welcome to Fish Audio.",
          language: "en",
          n: 2,
        },
      },
      { headers: { model: "voice-design-1" } }
    );
    for (const candidate of data.candidates) {
      const name = `candidate-${candidate.index}.wav`;
      await writeFile(name, Buffer.from(candidate.audio_base64, "base64"));
      console.log("Wrote", name);
    }
    
    
    
    package main
    
    import (
    	"context"
    	"encoding/base64"
    	"fmt"
    	"log"
    	"os"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for Voice Design yet; client.Request sends it.
    	resp, err := client.Request(ctx, "POST", "/v1/voice-design", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"instruction":    "Warm, confident studio narrator with a natural tone",
    			"reference_text": "Welcome to Fish Audio.",
    			"language":       "en",
    			"n":              2,
    		},
    	}, fishaudio.RequestOptions{AdditionalHeaders: map[string]string{"model": "voice-design-1"}})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Candidates []struct {
    			Index       int    `json:"index"`
    			AudioBase64 string `json:"audio_base64"`
    		} `json:"candidates"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, candidate := range data.Candidates {
    		audio, err := base64.StdEncoding.DecodeString(candidate.AudioBase64)
    		if err != nil {
    			log.Fatal(err)
    		}
    		name := fmt.Sprintf("candidate-%d.wav", candidate.Index)
    		if err := os.WriteFile(name, audio, 0o644); err != nil {
    			log.Fatal(err)
    		}
    		fmt.Println("Wrote", name)
    	}
    }
    

200

422 Missing instruction
    
    
    {
      "candidates": [
        {
          "id": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "index": 0,
          "audio_base64": "UklGRiTgAQBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1393,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: adult (30s)\nTone: warm, resonant, deep\nEmotion: confident, welcoming\nPacing: normal pace\nLoudness: medium\nReverb: low\nDescription: A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "adult (30s)",
            "tone": "warm, resonant, deep",
            "emotion": "confident, welcoming",
            "pacing": "normal pace",
            "speed_factor": "1.0",
            "description": "A warm, confident adult male voice with a resonant and deep tone, perfect for professional studio narration.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "4e3556aa77a65394ede27173b7e47f55b90831ec87e2a4645aacde7f975c5a11",
          "signature": "v1:e3204b223…"
        },
        {
          "id": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "index": 1,
          "audio_base64": "UklGRiQQAgBXQVZFZm10IBAAAAAB…",
          "sample_rate": 44100,
          "duration_ms": 1533,
          "text": "Welcome to Fish Audio.",
          "language": "en",
          "instruct": "Gender: male\nLanguage: English\nAccent: neutral American\nAge: middle-aged (40s-50s)\nTone: resonant, mature, smooth\nEmotion: assured, professional\nPacing: deliberate\nLoudness: medium\nReverb: low\nDescription: A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
          "features": {
            "gender": "male",
            "loudness": "medium",
            "reverb": "low",
            "language": "English",
            "accent": "neutral American",
            "age": "middle-aged (40s-50s)",
            "tone": "resonant, mature, smooth",
            "emotion": "assured, professional",
            "pacing": "deliberate",
            "speed_factor": "0.9",
            "description": "A resonant and mature adult male voice with a confident studio narrator tone, delivering the greeting with deliberate composure.",
            "text": "Welcome to Fish Audio."
          },
          "audio_token_sha256": "884cbb1f149305cadc3634c41925d606d31e300cb5866ea42489fcf64f71946e",
          "signature": "v1:f13937a8c…"
        }
      ]
    }
    
    
    
    {
      "detail": [
        {
          "type": "missing",
          "loc": ["body", "instruction"],
          "msg": "Field required",
          "input": { "n": 1 }
        }
      ]
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Headers

model

string

default:voice-design-1

required

Specify which voice-design model to use.

Allowed value: `"voice-design-1"`

#### Body

application/json

Request body for synchronous voice design generation. The endpoint returns generated voice candidates with base64-encoded audio.

instruction

string

required

Voice design prompt. Must contain 1 to 2000 characters.

Required string length: `1 - 2000`

reference_text

string | null

Optional text used as reference content for the generated voice.

Maximum string length: `150`

language

string | null

Optional BCP-47 language hint, such as `en`, `zh`, or `ja`.

n

integer

default:2

Number of voice candidates to generate.

Required range: `1 <= x <= 4`

speed

number

default:1

Speaking speed multiplier for candidate generation.

Required range: `x <= 3`

num_step

integer

default:32

Number of diffusion steps used by the voice-design model.

Required range: `1 <= x <= 128`

guidance_scale

number

default:2

Classifier-free guidance scale. Higher values follow the prompt more strongly.

Required range: `x >= 0`

instruct_guidance_scale

number

default:0

Instruction guidance scale for prompt conditioning.

Required range: `x >= 0`

seed

integer | null

Optional deterministic seed for candidate generation.

#### Response

200

application/json

Request fulfilled, document follows

candidates

VoiceDesignCandidate · object[]

required

Generated voice candidates.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/openapi-v1/voice-design.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/openapi-v1/voice-design)

[Chat Completions (Realtime1-Mini)](https://docs.fish.audio/api-reference/endpoint/openapi-v1/chat-completions)[List Models](https://docs.fish.audio/api-reference/endpoint/model/list-models)
