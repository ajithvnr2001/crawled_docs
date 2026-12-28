---
url: https://docs.fish.audio/api-reference/endpoint/model/update-model/
title: Update Model - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T18:00:09.630223+00:00
---

# Update Model - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/model/update-model/

cURL

Python

TypeScript

Go
    
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    VOICE_ID=YOUR_VOICE_ID
    curl --fail --request PATCH \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form "title=Narrator" \
      --form "description=Warm voice for audiobook narration" \
      --form tags=narration \
      --form tags=calm
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.update(
        "YOUR_VOICE_ID",
        title="Narrator",
        description="Warm voice for audiobook narration",
        tags=["narration", "calm"],
    )
    print("Updated voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.update("YOUR_VOICE_ID", {
      title: "Narrator",
      description: "Warm voice for audiobook narration",
      tags: ["narration", "calm"],
    });
    console.log("Updated voice");
    
    
    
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
    	// YOUR_VOICE_ID: the ID of one of your own voices.
    	voiceID := "YOUR_VOICE_ID"
    	err := client.Voices.Update(ctx, voiceID, &fishaudio.UpdateVoiceParams{
    		Title:       "Narrator",
    		Description: "Warm voice for audiobook narration",
    		Tags:        []string{"narration", "calm"},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Updated voice")
    }
    

204

404

422
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    
    
    
    {
      "status": 422,
      "message": "visibility: Must be one of: public, private, unlist",
      "errors": [
        {
          "field": "visibility",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: public, private, unlist"
        }
      ]
    }
    

Voice Models

# Update Model

Copy pageCopy page

Update an existing model

Copy pageCopy page

PATCH

/

model

/

{id}

Try it

cURL

Python

TypeScript

Go
    
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    VOICE_ID=YOUR_VOICE_ID
    curl --fail --request PATCH \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form "title=Narrator" \
      --form "description=Warm voice for audiobook narration" \
      --form tags=narration \
      --form tags=calm
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.update(
        "YOUR_VOICE_ID",
        title="Narrator",
        description="Warm voice for audiobook narration",
        tags=["narration", "calm"],
    )
    print("Updated voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.update("YOUR_VOICE_ID", {
      title: "Narrator",
      description: "Warm voice for audiobook narration",
      tags: ["narration", "calm"],
    });
    console.log("Updated voice");
    
    
    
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
    	// YOUR_VOICE_ID: the ID of one of your own voices.
    	voiceID := "YOUR_VOICE_ID"
    	err := client.Voices.Update(ctx, voiceID, &fishaudio.UpdateVoiceParams{
    		Title:       "Narrator",
    		Description: "Warm voice for audiobook narration",
    		Tags:        []string{"narration", "calm"},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Updated voice")
    }
    

204

404

422
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    
    
    
    {
      "status": 422,
      "message": "visibility: Must be one of: public, private, unlist",
      "errors": [
        {
          "field": "visibility",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: public, private, unlist"
        }
      ]
    }
    

A successful update returns `204 No Content` with an empty body. Fields you leave out keep their values. The request can be a form, as the SDKs send it, or JSON.

cURL

Python

TypeScript

Go
    
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    VOICE_ID=YOUR_VOICE_ID
    curl --fail --request PATCH \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --form "title=Narrator" \
      --form "description=Warm voice for audiobook narration" \
      --form tags=narration \
      --form tags=calm
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.update(
        "YOUR_VOICE_ID",
        title="Narrator",
        description="Warm voice for audiobook narration",
        tags=["narration", "calm"],
    )
    print("Updated voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.update("YOUR_VOICE_ID", {
      title: "Narrator",
      description: "Warm voice for audiobook narration",
      tags: ["narration", "calm"],
    });
    console.log("Updated voice");
    
    
    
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
    	// YOUR_VOICE_ID: the ID of one of your own voices.
    	voiceID := "YOUR_VOICE_ID"
    	err := client.Voices.Update(ctx, voiceID, &fishaudio.UpdateVoiceParams{
    		Title:       "Narrator",
    		Description: "Warm voice for audiobook narration",
    		Tags:        []string{"narration", "calm"},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Updated voice")
    }
    

204

404

422
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    
    
    
    {
      "status": 422,
      "message": "visibility: Must be one of: public, private, unlist",
      "errors": [
        {
          "field": "visibility",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: public, private, unlist"
        }
      ]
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

#### Body

application/jsonapplication/x-www-form-urlencodedmultipart/form-dataapplication/msgpackapplication/jsonapplication/x-www-form-urlencodedmultipart/form-dataapplication/msgpack

title

string | null

description

string | null

cover_image

file | null

visibility

enum<string> | null

Available options: 

`public`, 

`private`, 

`unlist`

tags

string[]stringstring[]string

Model tags. Omit to keep the current tags; send an empty list to clear them.

#### Response

204

Request fulfilled, nothing follows

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/model/update-model.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/model/update-model)

[Delete Model](https://docs.fish.audio/api-reference/endpoint/model/delete-model)[List Dictionaries](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-dictionaries)
