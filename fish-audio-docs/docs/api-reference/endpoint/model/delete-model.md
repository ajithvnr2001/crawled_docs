---
url: https://docs.fish.audio/api-reference/endpoint/model/delete-model/
title: Delete Model - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:56.415381+00:00
---

# Delete Model - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/model/delete-model/

cURL

Python

TypeScript

Go
    
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    VOICE_ID=YOUR_VOICE_ID
    curl --fail --request DELETE \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.delete("YOUR_VOICE_ID")
    print("Deleted voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.delete("YOUR_VOICE_ID");
    console.log("Deleted voice");
    
    
    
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
    	err := client.Voices.Delete(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted voice")
    }
    

204

404
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    

Voice Models

# Delete Model

Copy pageCopy page

Delete an existing model

Copy pageCopy page

DELETE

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
    curl --fail --request DELETE \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.delete("YOUR_VOICE_ID")
    print("Deleted voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.delete("YOUR_VOICE_ID");
    console.log("Deleted voice");
    
    
    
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
    	err := client.Voices.Delete(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted voice")
    }
    

204

404
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Model not found"
    }
    

A successful delete returns `204 No Content` with an empty body. Deleting a voice is permanent: you cannot restore it. A deleted voice no longer counts toward the voices in your account.

cURL

Python

TypeScript

Go
    
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    VOICE_ID=YOUR_VOICE_ID
    curl --fail --request DELETE \
      https://api.fish.audio/model/$VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # YOUR_VOICE_ID: the ID of one of your own voices.
    client.voices.delete("YOUR_VOICE_ID")
    print("Deleted voice")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // YOUR_VOICE_ID: the ID of one of your own voices.
    await client.voices.delete("YOUR_VOICE_ID");
    console.log("Deleted voice");
    
    
    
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
    	err := client.Voices.Delete(ctx, voiceID)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted voice")
    }
    

204

404
    
    
    No content.
    
    
    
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

204

Request fulfilled, nothing follows

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/model/delete-model.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/model/delete-model)

[Get Model](https://docs.fish.audio/api-reference/endpoint/model/get-model)[Update Model](https://docs.fish.audio/api-reference/endpoint/model/update-model)
