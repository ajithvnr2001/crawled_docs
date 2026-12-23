---
url: https://docs.fish.audio/api-reference/endpoint/model/create-model/
title: Create Model - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:48.488323+00:00
---

# Create Model - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/model/create-model/

cURL

Python

TypeScript

Go
    
    
    # 10–30 s of one clear speaker works best.
    curl --fail --request POST https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form type=tts \
      --form "title=My voice" \
      --form train_mode=fast \
      --form visibility=private \
      --form voices=@speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # 10–30 s of one clear speaker works best.
    voice = client.voices.create(
        title="My voice",
        train_mode="fast",
        visibility="private",
        voices=[Path("speech.mp3").read_bytes()],
    )
    print(voice.id)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { readFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // 10–30 s of one clear speaker works best.
    const audio = await readFile("speech.mp3");
    const voice = await client.voices.ivc.create({
      type: "tts",
      title: "My voice",
      train_mode: "fast",
      visibility: "private",
      voices: [new File([audio], "speech.mp3")],
    });
    console.log(voice._id);
    
    
    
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
    	// 10–30 s of one clear speaker works best.
    	audio, err := os.ReadFile("speech.mp3")
    	if err != nil {
    		log.Fatal(err)
    	}
    	params := &fishaudio.CreateVoiceParams{
    		Title:      "My voice",
    		TrainMode:  "fast",
    		Visibility: "private",
    		Voices:     [][]byte{audio},
    	}
    	voice, err := client.Voices.Create(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.ID)
    }
    

201
    
    
    {
      "_id": "b8db8869b560486dae07625b67a2faf2",
      "type": "tts",
      "title": "My voice",
      "description": "",
      "cover_image": "coverimage/b8db8869b560486dae07625b67a2faf2",
      "train_mode": "fast",
      "state": "trained",
      "tags": [],
      "samples": [],
      "created_at": "2026-12-17T08:17:21.299784Z",
      "updated_at": "2026-12-17T08:17:21.299243Z",
      "languages": [
        "en"
      ],
      "visibility": "private",
      "lock_visibility": false,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "",
      "source": "api",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 0,
      "mark_count": 0,
      "shared_count": 0,
      "task_count": 0,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "5e1c7a9f3b2d4c6e8a0f1b3d5c7e9a2b",
        "nickname": "Your Name",
        "avatar": ""
      }
    }
    

Voice Models

# Create Model

Copy pageCopy page

Create a new voice model

Copy pageCopy page

POST

/

model

Try it

cURL

Python

TypeScript

Go
    
    
    # 10–30 s of one clear speaker works best.
    curl --fail --request POST https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form type=tts \
      --form "title=My voice" \
      --form train_mode=fast \
      --form visibility=private \
      --form voices=@speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # 10–30 s of one clear speaker works best.
    voice = client.voices.create(
        title="My voice",
        train_mode="fast",
        visibility="private",
        voices=[Path("speech.mp3").read_bytes()],
    )
    print(voice.id)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { readFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // 10–30 s of one clear speaker works best.
    const audio = await readFile("speech.mp3");
    const voice = await client.voices.ivc.create({
      type: "tts",
      title: "My voice",
      train_mode: "fast",
      visibility: "private",
      voices: [new File([audio], "speech.mp3")],
    });
    console.log(voice._id);
    
    
    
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
    	// 10–30 s of one clear speaker works best.
    	audio, err := os.ReadFile("speech.mp3")
    	if err != nil {
    		log.Fatal(err)
    	}
    	params := &fishaudio.CreateVoiceParams{
    		Title:      "My voice",
    		TrainMode:  "fast",
    		Visibility: "private",
    		Voices:     [][]byte{audio},
    	}
    	voice, err := client.Voices.Create(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.ID)
    }
    

201
    
    
    {
      "_id": "b8db8869b560486dae07625b67a2faf2",
      "type": "tts",
      "title": "My voice",
      "description": "",
      "cover_image": "coverimage/b8db8869b560486dae07625b67a2faf2",
      "train_mode": "fast",
      "state": "trained",
      "tags": [],
      "samples": [],
      "created_at": "2026-12-17T08:17:21.299784Z",
      "updated_at": "2026-12-17T08:17:21.299243Z",
      "languages": [
        "en"
      ],
      "visibility": "private",
      "lock_visibility": false,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "",
      "source": "api",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 0,
      "mark_count": 0,
      "shared_count": 0,
      "task_count": 0,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "5e1c7a9f3b2d4c6e8a0f1b3d5c7e9a2b",
        "nickname": "Your Name",
        "avatar": ""
      }
    }
    

Since this endpoint uploads files, use `multipart/form-data` for regular REST requests. Let your HTTP client set the multipart `Content-Type` boundary automatically.

cURL

Python

TypeScript

Go
    
    
    # 10–30 s of one clear speaker works best.
    curl --fail --request POST https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form type=tts \
      --form "title=My voice" \
      --form train_mode=fast \
      --form visibility=private \
      --form voices=@speech.mp3
    
    
    
    from pathlib import Path
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # 10–30 s of one clear speaker works best.
    voice = client.voices.create(
        title="My voice",
        train_mode="fast",
        visibility="private",
        voices=[Path("speech.mp3").read_bytes()],
    )
    print(voice.id)
    
    
    
    import { FishAudioClient } from "fish-audio";
    import { readFile } from "node:fs/promises";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // 10–30 s of one clear speaker works best.
    const audio = await readFile("speech.mp3");
    const voice = await client.voices.ivc.create({
      type: "tts",
      title: "My voice",
      train_mode: "fast",
      visibility: "private",
      voices: [new File([audio], "speech.mp3")],
    });
    console.log(voice._id);
    
    
    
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
    	// 10–30 s of one clear speaker works best.
    	audio, err := os.ReadFile("speech.mp3")
    	if err != nil {
    		log.Fatal(err)
    	}
    	params := &fishaudio.CreateVoiceParams{
    		Title:      "My voice",
    		TrainMode:  "fast",
    		Visibility: "private",
    		Voices:     [][]byte{audio},
    	}
    	voice, err := client.Voices.Create(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.ID)
    }
    

201
    
    
    {
      "_id": "b8db8869b560486dae07625b67a2faf2",
      "type": "tts",
      "title": "My voice",
      "description": "",
      "cover_image": "coverimage/b8db8869b560486dae07625b67a2faf2",
      "train_mode": "fast",
      "state": "trained",
      "tags": [],
      "samples": [],
      "created_at": "2026-12-17T08:17:21.299784Z",
      "updated_at": "2026-12-17T08:17:21.299243Z",
      "languages": [
        "en"
      ],
      "visibility": "private",
      "lock_visibility": false,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "",
      "source": "api",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 0,
      "mark_count": 0,
      "shared_count": 0,
      "task_count": 0,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "5e1c7a9f3b2d4c6e8a0f1b3d5c7e9a2b",
        "nickname": "Your Name",
        "avatar": ""
      }
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Body

application/jsonapplication/x-www-form-urlencodedmultipart/form-dataapplication/msgpackapplication/jsonapplication/x-www-form-urlencodedmultipart/form-dataapplication/msgpack

type

string

required

Model type, tts is for text to speech

Allowed value: `"tts"`

title

string

required

Model title or name

train_mode

string

required

Model train mode, for TTS model, fast means model instantly available after creation

Allowed value: `"fast"`

voices

file[]filefile[]file

required

Upload voices files that will be used to tune the model

Required array length: `1 - 20` elements

visibility

enum<string>

default:private

Model visibility. Public requests are downgraded to private; use the web publish flow to publish publicly. Unlist allows anyone with the link to access, while private is visible only to the creator.

Available options: 

`public`, 

`unlist`, 

`private`

description

string | null

Model description

cover_image

file | null

Model cover image, this is required if the model is public

texts

string[]stringstring[]string

Texts corresponding to the voices, if unspecified, ASR will be performed on the voices

Maximum array length: `20`

voice_design_signatures

string[]stringstring[]string

Signatures from /v1/voice-design candidates, one per voice in the same order. When every uploaded voice verifies, the model is stamped source=voice_design; an invalid signature rejects the request.

tags

string[]stringstring[]string

Model tags

enhance_audio_quality

boolean

default:true

Enhance audio quality

generate_sample

boolean | null

Verified Voice Design uploads reuse the first preview unless false. Other uploads generate a new sample only when true.

#### Response

201

application/json

Document created, URL follows

_id

string

required

type

enum<string>

required

Available options: 

`svc`, 

`tts`

title

string

required

state

enum<string>

required

Available options: 

`created`, 

`training`, 

`trained`, 

`failed`

tags

string[]

required

created_at

string<date-time>

required

updated_at

string<date-time>

required

visibility

enum<string>

required

Available options: 

`public`, 

`unlist`, 

`private`

like_count

integer

required

mark_count

integer

required

shared_count

integer

required

task_count

integer

required

author

AuthorEntity · object

required

Show child attributes

description

string

default:""

cover_image

string

default:""

train_mode

enum<string>

default:full

Available options: 

`fast`, 

`full`

samples

SampleEntity · object[]

Show child attributes

languages

string[]

lock_visibility

boolean

default:false

dmca_taken_down

boolean | null

default:false

takedown_category

enum<string> | null

Available options: 

`dmca`, 

`policy`

default_text

string

default:""

source

string | null

licensed

boolean

default:false

pvc_release_state

enum<string> | null

Available options: 

`released`, 

`retiring`

pvc_notice_period_months

integer | null

pvc_released_at

string<date-time> | null

pvc_retire_requested_at

string<date-time> | null

pvc_retire_effective_at

string<date-time> | null

quality

ModelQualityEntity · object | null

Show child attributes

unliked

boolean

default:false

liked

boolean

default:false

marked

boolean

default:false

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/model/create-model.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/model/create-model)

[List Models](https://docs.fish.audio/api-reference/endpoint/model/list-models)[Get Model](https://docs.fish.audio/api-reference/endpoint/model/get-model)
