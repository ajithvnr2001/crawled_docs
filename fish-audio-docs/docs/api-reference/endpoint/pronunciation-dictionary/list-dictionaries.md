---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-dictionaries/
title: List Dictionaries - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:45.820351+00:00
---

# List Dictionaries - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-dictionaries/

cURL

Python

TypeScript

Go
    
    
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries?page_size=30" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "GET",
        "/v1/pronunciation-dictionaries",
        query={"page_size": 30},
    )
    data = response.json()
    for d in data["dictionaries"]:
        print(d["id"], d["name"], d["latest_version_id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      dictionaries: {
        id: string;
        name: string;
        latest_version_id: string | null;
      }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<Result>(
      "GET",
      "/v1/pronunciation-dictionaries",
      {
        query: { page_size: 30 },
      }
    );
    for (const d of data.dictionaries) {
      console.log(d.id, d.name, d.latest_version_id);
    }
    
    
    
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
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	resp, err := client.Request(ctx, "GET", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Query: map[string]any{"page_size": 30},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Dictionaries []struct {
    			ID              string  `json:"id"`
    			Name            string  `json:"name"`
    			LatestVersionID *string `json:"latest_version_id"`
    		} `json:"dictionaries"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, d := range data.Dictionaries {
    		latest := "none"
    		if d.LatestVersionID != nil {
    			latest = *d.LatestVersionID
    		}
    		fmt.Println(d.ID, d.Name, latest)
    	}
    }
    

200

422
    
    
    {
      "dictionaries": [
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
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
    }
    
    
    
    {
      "status": 422,
      "message": "page_size: Must be at most 100",
      "errors": [
        {
          "field": "page_size",
          "in": "query",
          "code": "out_of_range",
          "message": "Must be at most 100"
        }
      ]
    }
    

Pronunciation Dictionaries

# List Dictionaries

Copy pageCopy page

List the pronunciation dictionaries of your team

Copy pageCopy page

GET

/

v1

/

pronunciation-dictionaries

Try it

cURL

Python

TypeScript

Go
    
    
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries?page_size=30" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "GET",
        "/v1/pronunciation-dictionaries",
        query={"page_size": 30},
    )
    data = response.json()
    for d in data["dictionaries"]:
        print(d["id"], d["name"], d["latest_version_id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      dictionaries: {
        id: string;
        name: string;
        latest_version_id: string | null;
      }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<Result>(
      "GET",
      "/v1/pronunciation-dictionaries",
      {
        query: { page_size: 30 },
      }
    );
    for (const d of data.dictionaries) {
      console.log(d.id, d.name, d.latest_version_id);
    }
    
    
    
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
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	resp, err := client.Request(ctx, "GET", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Query: map[string]any{"page_size": 30},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Dictionaries []struct {
    			ID              string  `json:"id"`
    			Name            string  `json:"name"`
    			LatestVersionID *string `json:"latest_version_id"`
    		} `json:"dictionaries"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, d := range data.Dictionaries {
    		latest := "none"
    		if d.LatestVersionID != nil {
    			latest = *d.LatestVersionID
    		}
    		fmt.Println(d.ID, d.Name, latest)
    	}
    }
    

200

422
    
    
    {
      "dictionaries": [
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
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
    }
    
    
    
    {
      "status": 422,
      "message": "page_size: Must be at most 100",
      "errors": [
        {
          "field": "page_size",
          "in": "query",
          "code": "out_of_range",
          "message": "Must be at most 100"
        }
      ]
    }
    

cURL

Python

TypeScript

Go
    
    
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries?page_size=30" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "GET",
        "/v1/pronunciation-dictionaries",
        query={"page_size": 30},
    )
    data = response.json()
    for d in data["dictionaries"]:
        print(d["id"], d["name"], d["latest_version_id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      dictionaries: {
        id: string;
        name: string;
        latest_version_id: string | null;
      }[];
      has_more: boolean;
      next_cursor: string | null;
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<Result>(
      "GET",
      "/v1/pronunciation-dictionaries",
      {
        query: { page_size: 30 },
      }
    );
    for (const d of data.dictionaries) {
      console.log(d.id, d.name, d.latest_version_id);
    }
    
    
    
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
    	// The SDK has no method for pronunciation dictionaries yet;
    	// client.Request sends the request with your key.
    	resp, err := client.Request(ctx, "GET", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Query: map[string]any{"page_size": 30},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Dictionaries []struct {
    			ID              string  `json:"id"`
    			Name            string  `json:"name"`
    			LatestVersionID *string `json:"latest_version_id"`
    		} `json:"dictionaries"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, d := range data.Dictionaries {
    		latest := "none"
    		if d.LatestVersionID != nil {
    			latest = *d.LatestVersionID
    		}
    		fmt.Println(d.ID, d.Name, latest)
    	}
    }
    

200

422
    
    
    {
      "dictionaries": [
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
      ],
      "has_more": false,
      "next_cursor": null,
      "total": null
    }
    
    
    
    {
      "status": 422,
      "message": "page_size: Must be at most 100",
      "errors": [
        {
          "field": "page_size",
          "in": "query",
          "code": "out_of_range",
          "message": "Must be at most 100"
        }
      ]
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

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

One page of pronunciation dictionaries.

dictionaries

PronunciationDictionaryV1Entity · object[]

required

Dictionaries in this page, newest updated first.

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

`3`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/list-dictionaries.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/list-dictionaries)

[Update Model](https://docs.fish.audio/api-reference/endpoint/model/update-model)[Create Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-dictionary)
