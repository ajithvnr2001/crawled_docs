---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-dictionary/
title: Delete Dictionary - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:45.950190+00:00
---

# Delete Dictionary - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-dictionary/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    print("Deleted dictionary")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}`
    );
    console.log("Deleted dictionary");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"net/url"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	// YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted dictionary")
    }
    

204

404
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

Pronunciation Dictionaries

# Delete Dictionary

Copy pageCopy page

Delete a pronunciation dictionary

Copy pageCopy page

DELETE

/

v1

/

pronunciation-dictionaries

/

{dictionary_id}

Try it

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    print("Deleted dictionary")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}`
    );
    console.log("Deleted dictionary");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"net/url"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	// YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted dictionary")
    }
    

204

404
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

A successful delete returns `204 No Content`. The dictionary is archived: List Dictionaries and Get Dictionary no longer return it, it can’t be changed, and its versions stay stored. Deleting it again also returns 204.

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    print("Deleted dictionary")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}`
    );
    console.log("Deleted dictionary");
    
    
    
    package main
    
    import (
    	"context"
    	"fmt"
    	"log"
    	"net/url"
    
    	fishaudio "github.com/fishaudio/fish-audio-go"
    )
    
    func main() {
    	client := fishaudio.NewClient() // reads FISH_API_KEY
    	ctx := context.Background()
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	// YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted dictionary")
    }
    

204

404
    
    
    No content.
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Path Parameters

dictionary_id

string

required

#### Response

204

Request fulfilled, nothing follows

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/delete-dictionary.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/delete-dictionary)

[Update Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/update-dictionary)[List Versions](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-versions)
