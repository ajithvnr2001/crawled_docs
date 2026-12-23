---
url: https://docs.fish.audio/api-reference/endpoint/model/get-model/
title: Get Model - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:48.290216+00:00
---

# Get Model - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/model/get-model/

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    VOICE_ID=933563129e564b19a115bedd57b7406a
    curl --fail https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    voice_id = "933563129e564b19a115bedd57b7406a"
    voice = client.voices.get(voice_id)
    print(voice.title, voice.state, voice.languages)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const voiceId = "933563129e564b19a115bedd57b7406a";
    const voice = await client.voices.get(voiceId);
    console.log(voice.title, voice.state, voice.languages);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	voiceID := "933563129e564b19a115bedd57b7406a"
    	voice, err := client.Voices.Get(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.Title, voice.State, voice.Languages)
    }
    

200

404
    
    
    {
      "_id": "933563129e564b19a115bedd57b7406a",
      "type": "tts",
      "title": "Sarah",
      "description": "An engaged speaker. ",
      "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
      "train_mode": "fast",
      "state": "trained",
      "tags": [
        "female",
        "young",
        "conversational",
        "narration",
        "soft",
        "breathy",
        "intimate",
        "gentle",
        "sincere"
      ],
      "samples": [
        {
          "title": "Default Sample",
          "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
          "task_id": "4e204945670c460c86fdab57512cb308",
          "audio": "https://…r2.cloudflarestorage.com/fish-platform-data/task/4e204945670c460c86fdab57512cb308.mp3?X-Amz-Expires=3600&…"
        }
      ],
      "created_at": "2025-08-09T07:42:04.474000Z",
      "updated_at": "2026-11-26T05:27:04.040000Z",
      "languages": [
        "en"
      ],
      "visibility": "public",
      "lock_visibility": true,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
      "source": "voice_design",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 9783,
      "mark_count": 2926,
      "shared_count": 3272,
      "task_count": 3033649,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
        "nickname": "Fish Official",
        "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
      }
    }
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    

Voice Models

# Get Model

Copy pageCopy page

Get details of a specific model

Copy pageCopy page

GET

/

model

/

{id}

Try it

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    VOICE_ID=933563129e564b19a115bedd57b7406a
    curl --fail https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    voice_id = "933563129e564b19a115bedd57b7406a"
    voice = client.voices.get(voice_id)
    print(voice.title, voice.state, voice.languages)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const voiceId = "933563129e564b19a115bedd57b7406a";
    const voice = await client.voices.get(voiceId);
    console.log(voice.title, voice.state, voice.languages);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	voiceID := "933563129e564b19a115bedd57b7406a"
    	voice, err := client.Voices.Get(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.Title, voice.State, voice.Languages)
    }
    

200

404
    
    
    {
      "_id": "933563129e564b19a115bedd57b7406a",
      "type": "tts",
      "title": "Sarah",
      "description": "An engaged speaker. ",
      "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
      "train_mode": "fast",
      "state": "trained",
      "tags": [
        "female",
        "young",
        "conversational",
        "narration",
        "soft",
        "breathy",
        "intimate",
        "gentle",
        "sincere"
      ],
      "samples": [
        {
          "title": "Default Sample",
          "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
          "task_id": "4e204945670c460c86fdab57512cb308",
          "audio": "https://…r2.cloudflarestorage.com/fish-platform-data/task/4e204945670c460c86fdab57512cb308.mp3?X-Amz-Expires=3600&…"
        }
      ],
      "created_at": "2025-08-09T07:42:04.474000Z",
      "updated_at": "2026-11-26T05:27:04.040000Z",
      "languages": [
        "en"
      ],
      "visibility": "public",
      "lock_visibility": true,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
      "source": "voice_design",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 9783,
      "mark_count": 2926,
      "shared_count": 3272,
      "task_count": 3033649,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
        "nickname": "Fish Official",
        "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
      }
    }
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    

cURL

Python

TypeScript

Go
    
    
    # Sarah is a public voice from the Voice Library.
    VOICE_ID=933563129e564b19a115bedd57b7406a
    curl --fail https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Sarah is a public voice from the Voice Library.
    voice_id = "933563129e564b19a115bedd57b7406a"
    voice = client.voices.get(voice_id)
    print(voice.title, voice.state, voice.languages)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Sarah is a public voice from the Voice Library.
    const voiceId = "933563129e564b19a115bedd57b7406a";
    const voice = await client.voices.get(voiceId);
    console.log(voice.title, voice.state, voice.languages);
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// Sarah is a public voice from the Voice Library.
    	voiceID := "933563129e564b19a115bedd57b7406a"
    	voice, err := client.Voices.Get(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(voice.Title, voice.State, voice.Languages)
    }
    

200

404
    
    
    {
      "_id": "933563129e564b19a115bedd57b7406a",
      "type": "tts",
      "title": "Sarah",
      "description": "An engaged speaker. ",
      "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
      "train_mode": "fast",
      "state": "trained",
      "tags": [
        "female",
        "young",
        "conversational",
        "narration",
        "soft",
        "breathy",
        "intimate",
        "gentle",
        "sincere"
      ],
      "samples": [
        {
          "title": "Default Sample",
          "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
          "task_id": "4e204945670c460c86fdab57512cb308",
          "audio": "https://…r2.cloudflarestorage.com/fish-platform-data/task/4e204945670c460c86fdab57512cb308.mp3?X-Amz-Expires=3600&…"
        }
      ],
      "created_at": "2025-08-09T07:42:04.474000Z",
      "updated_at": "2026-11-26T05:27:04.040000Z",
      "languages": [
        "en"
      ],
      "visibility": "public",
      "lock_visibility": true,
      "dmca_taken_down": false,
      "takedown_category": null,
      "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
      "source": "voice_design",
      "licensed": false,
      "pvc_release_state": null,
      "pvc_notice_period_months": null,
      "pvc_released_at": null,
      "pvc_retire_requested_at": null,
      "pvc_retire_effective_at": null,
      "quality": null,
      "like_count": 9783,
      "mark_count": 2926,
      "shared_count": 3272,
      "task_count": 3033649,
      "unliked": false,
      "liked": false,
      "marked": false,
      "author": {
        "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
        "nickname": "Fish Official",
        "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
      }
    }
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

id

string

required

#### Response

200

application/json

Request fulfilled, document follows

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/model/get-model.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/model/get-model)

[Create Model](https://docs.fish.audio/api-reference/endpoint/model/create-model)[Delete Model](https://docs.fish.audio/api-reference/endpoint/model/delete-model)
