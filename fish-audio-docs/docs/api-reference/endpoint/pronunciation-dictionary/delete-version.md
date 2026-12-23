---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-version/
title: Delete Version - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:46.427063+00:00
---

# Delete Version - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-version/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    print("Deleted version")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    console.log("Deleted version");
    
    
    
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted version")
    }
    

204

409 Latest version

409 Already archived
    
    
    No content.
    
    
    
    {
      "status": 409,
      "message": "Cannot archive latest version"
    }
    
    
    
    {
      "status": 409,
      "message": "Pronunciation dictionary version is archived"
    }
    

Pronunciation Dictionaries

# Delete Version

Copy pageCopy page

Delete a published version of a pronunciation dictionary

Copy pageCopy page

DELETE

/

v1

/

pronunciation-dictionaries

/

{dictionary_id}

/

versions

/

{version_id}

Try it

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    print("Deleted version")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    console.log("Deleted version");
    
    
    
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted version")
    }
    

204

409 Latest version

409 Already archived
    
    
    No content.
    
    
    
    {
      "status": 409,
      "message": "Cannot archive latest version"
    }
    
    
    
    {
      "status": 409,
      "message": "Pronunciation dictionary version is archived"
    }
    

A successful delete returns `204 No Content`. The version is archived: Get Version returns 404 for it. The latest version cannot be deleted; this returns 409. Publish a new version first if you need to retire it. Deleting a version that is already archived also returns 409.

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    curl --fail --request DELETE \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    response = client.request(
        "DELETE",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    print("Deleted version")
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    await client.request(
      "DELETE",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    console.log("Deleted version");
    
    
    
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	_, err := client.Request(ctx, "DELETE", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println("Deleted version")
    }
    

204

409 Latest version

409 Already archived
    
    
    No content.
    
    
    
    {
      "status": 409,
      "message": "Cannot archive latest version"
    }
    
    
    
    {
      "status": 409,
      "message": "Pronunciation dictionary version is archived"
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

version_id

string

required

#### Response

204

Request fulfilled, nothing follows

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/delete-version.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/delete-version)

[Compare Versions](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/compare-versions)[Get Current API Key](https://docs.fish.audio/api-reference/endpoint/apikey/get-self-api-key)
