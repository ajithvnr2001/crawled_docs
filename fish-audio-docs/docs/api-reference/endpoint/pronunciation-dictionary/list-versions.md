---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-versions/
title: List Versions - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:45.451077+00:00
---

# List Versions - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-versions/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
    )
    for v in response.json()["versions"]:
        print(v["id"], v["version_number"], v["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      versions: { id: string; version_number: number; item_count: number }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`
    );
    for (const v of data.versions) {
      console.log(v.id, v.version_number, v.item_count);
    }
    
    
    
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
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions"
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Versions []struct {
    			ID            string `json:"id"`
    			VersionNumber int    `json:"version_number"`
    			ItemCount     int    `json:"item_count"`
    		} `json:"versions"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, v := range data.Versions {
    		fmt.Println(v.ID, v.VersionNumber, v.ItemCount)
    	}
    }
    

200

404
    
    
    {
      "versions": [
        {
          "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 2,
          "added_count": 1,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 3,
          "created_at": "2026-12-17T10:22:07.536000Z"
        },
        {
          "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 1,
          "added_count": 2,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 2,
          "created_at": "2026-12-17T10:22:06.123000Z"
        }
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary not found"
    }
    

Pronunciation Dictionaries

# List Versions

Copy pageCopy page

List the published versions of a pronunciation dictionary

Copy pageCopy page

GET

/

v1

/

pronunciation-dictionaries

/

{dictionary_id}

/

versions

Try it

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
    )
    for v in response.json()["versions"]:
        print(v["id"], v["version_number"], v["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      versions: { id: string; version_number: number; item_count: number }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`
    );
    for (const v of data.versions) {
      console.log(v.id, v.version_number, v.item_count);
    }
    
    
    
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
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions"
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Versions []struct {
    			ID            string `json:"id"`
    			VersionNumber int    `json:"version_number"`
    			ItemCount     int    `json:"item_count"`
    		} `json:"versions"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, v := range data.Versions {
    		fmt.Println(v.ID, v.VersionNumber, v.ItemCount)
    	}
    }
    

200

404
    
    
    {
      "versions": [
        {
          "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 2,
          "added_count": 1,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 3,
          "created_at": "2026-12-17T10:22:07.536000Z"
        },
        {
          "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 1,
          "added_count": 2,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 2,
          "created_at": "2026-12-17T10:22:06.123000Z"
        }
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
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
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
    )
    for v in response.json()["versions"]:
        print(v["id"], v["version_number"], v["item_count"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      versions: { id: string; version_number: number; item_count: number }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`
    );
    for (const v of data.versions) {
      console.log(v.id, v.version_number, v.item_count);
    }
    
    
    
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
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions"
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Versions []struct {
    			ID            string `json:"id"`
    			VersionNumber int    `json:"version_number"`
    			ItemCount     int    `json:"item_count"`
    		} `json:"versions"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, v := range data.Versions {
    		fmt.Println(v.ID, v.VersionNumber, v.ItemCount)
    	}
    }
    

200

404
    
    
    {
      "versions": [
        {
          "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 2,
          "added_count": 1,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 3,
          "created_at": "2026-12-17T10:22:07.536000Z"
        },
        {
          "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
          "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
          "description": "",
          "version_number": 1,
          "added_count": 2,
          "removed_count": 0,
          "changed_count": 0,
          "item_count": 2,
          "created_at": "2026-12-17T10:22:06.123000Z"
        }
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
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

#### Query Parameters

cursor

string | null

Opaque cursor from a previous `next_cursor`.

page

integer | null

1-based page number; mutually exclusive with cursor.

Required range: `x >= 1`

include_total

boolean

default:false

Also count the filtered set on the cursor path.

page_size

integer

default:30

Rows per page (1-100, default 30).

Required range: `1 <= x <= 100`

#### Response

200

application/json

Request fulfilled, document follows

One page of pronunciation-dictionary versions.

versions

PronunciationDictionaryV1VersionEntity · object[]

required

Versions in this page, newest published first.

Show child attributes

has_more

boolean

required

Whether another page exists after this one.

next_cursor

string | null

Opaque cursor for the next page; pass it as `cursor`. Null when there is no next page.

total

integer | null

Rows matching the filters across all pages. Always set in page mode; set on the cursor path only with `include_total=true`.

Example:

`2`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/list-versions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/list-versions)

[Delete Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-dictionary)[Publish Version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-version)
