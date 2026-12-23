---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-dictionary/
title: Get Dictionary - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:46.571829+00:00
---

# Get Dictionary - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-dictionary/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    dictionary = response.json()
    print(dictionary["name"], dictionary["latest_version_id"], dictionary["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{
      name: string;
      latest_version_id: string | null;
      item_count: number;
    }>("GET", `/v1/pronunciation-dictionaries/${dictionaryId}`);
    console.log(data.name, data.latest_version_id, data.item_count);
    
    
    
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
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Name            string  `json:"name"`
    		LatestVersionID *string `json:"latest_version_id"`
    		ItemCount       int     `json:"item_count"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	latest := "none"
    	if data.LatestVersionID != nil {
    		latest = *data.LatestVersionID
    	}
    	fmt.Println(data.Name, latest, data.ItemCount)
    }
    

200

404
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "item_count": 3,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856000Z",
      "updated_at": "2026-12-17T10:22:07.536000Z"
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

Pronunciation Dictionaries

# Get Dictionary

Copy pageCopy page

Get one pronunciation dictionary

Copy pageCopy page

GET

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
    curl --fail \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    dictionary = response.json()
    print(dictionary["name"], dictionary["latest_version_id"], dictionary["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{
      name: string;
      latest_version_id: string | null;
      item_count: number;
    }>("GET", `/v1/pronunciation-dictionaries/${dictionaryId}`);
    console.log(data.name, data.latest_version_id, data.item_count);
    
    
    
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
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Name            string  `json:"name"`
    		LatestVersionID *string `json:"latest_version_id"`
    		ItemCount       int     `json:"item_count"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	latest := "none"
    	if data.LatestVersionID != nil {
    		latest = *data.LatestVersionID
    	}
    	fmt.Println(data.Name, latest, data.ItemCount)
    }
    

200

404
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "item_count": 3,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856000Z",
      "updated_at": "2026-12-17T10:22:07.536000Z"
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}",
    )
    dictionary = response.json()
    print(dictionary["name"], dictionary["latest_version_id"], dictionary["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{
      name: string;
      latest_version_id: string | null;
      item_count: number;
    }>("GET", `/v1/pronunciation-dictionaries/${dictionaryId}`);
    console.log(data.name, data.latest_version_id, data.item_count);
    
    
    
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
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Name            string  `json:"name"`
    		LatestVersionID *string `json:"latest_version_id"`
    		ItemCount       int     `json:"item_count"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	latest := "none"
    	if data.LatestVersionID != nil {
    		latest = *data.LatestVersionID
    	}
    	fmt.Println(data.Name, latest, data.ItemCount)
    }
    

200

404
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "item_count": 3,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856000Z",
      "updated_at": "2026-12-17T10:22:07.536000Z"
    }
    
    
    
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

200

application/json

Request fulfilled, document follows

A pronunciation dictionary owned by the caller's team.

id

string

required

Stable dictionary identifier.

Example:

`"9b2f5c0d4e6a4f4c8a1d3e5f7a9b0c2d"`

name

string

required

Display name for the dictionary.

Example:

`"Product names"`

description

string

required

Free-form description shown in the web app.

Example:

`"Brand and product pronunciations for support scripts."`

created_at

string<date-time>

required

Creation time (UTC).

Example:

`"2026-11-05T03:21:09Z"`

updated_at

string<date-time>

required

Last content or metadata update time (UTC).

Example:

`"2026-11-05T04:02:44Z"`

latest_version_id

string | null

Identifier of the latest published version, or null when the dictionary has never been published.

Example:

`"1c3e5a7b9d0f4a2c8e6b4d1f3a5c7e9b"`

item_count

integer

default:0

Number of rules in the latest published version.

Example:

`12`

preview_voice_id

string | null

Voice model last used by the dictionary's preview player, or null when it was never previewed.

Example:

`"b1a2c3d4e5f60718293a4b5c6d7e8f90"`

preview_model

string | null

TTS model last used by the dictionary's preview player, or null when it was never previewed.

Example:

`"s2-pro"`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/get-dictionary.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/get-dictionary)

[Create Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-dictionary)[Update Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/update-dictionary)
