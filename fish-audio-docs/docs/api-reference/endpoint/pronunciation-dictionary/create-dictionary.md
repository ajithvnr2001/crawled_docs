---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-dictionary/
title: Create Dictionary - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:46.720376+00:00
---

# Create Dictionary - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-dictionary/

cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "name": "Product names",
        "description": "How to say our product names"
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "POST",
        "/v1/pronunciation-dictionaries",
        body={"name": "Product names", "description": "How to say our product names"},
    )
    dictionary = response.json()
    print(dictionary["id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<{ id: string; name: string }>(
      "POST",
      "/v1/pronunciation-dictionaries",
      {
        body: {
          name: "Product names",
          description: "How to say our product names",
        },
      }
    );
    console.log(data.id);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"name":        "Product names",
    			"description": "How to say our product names",
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID string `json:"id"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID)
    }
    

201

422
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": null,
      "item_count": 0,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856946Z",
      "updated_at": "2026-12-17T10:22:02.856946Z"
    }
    
    
    
    {
      "status": 422,
      "message": "name: This field is required",
      "errors": [
        {
          "field": "name",
          "in": "body",
          "code": "required",
          "message": "This field is required"
        }
      ]
    }
    

Pronunciation Dictionaries

# Create Dictionary

Copy pageCopy page

Create an empty pronunciation dictionary

Copy pageCopy page

POST

/

v1

/

pronunciation-dictionaries

Try it

cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "name": "Product names",
        "description": "How to say our product names"
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "POST",
        "/v1/pronunciation-dictionaries",
        body={"name": "Product names", "description": "How to say our product names"},
    )
    dictionary = response.json()
    print(dictionary["id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<{ id: string; name: string }>(
      "POST",
      "/v1/pronunciation-dictionaries",
      {
        body: {
          name: "Product names",
          description: "How to say our product names",
        },
      }
    );
    console.log(data.id);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"name":        "Product names",
    			"description": "How to say our product names",
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID string `json:"id"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID)
    }
    

201

422
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": null,
      "item_count": 0,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856946Z",
      "updated_at": "2026-12-17T10:22:02.856946Z"
    }
    
    
    
    {
      "status": 422,
      "message": "name: This field is required",
      "errors": [
        {
          "field": "name",
          "in": "body",
          "code": "required",
          "message": "This field is required"
        }
      ]
    }
    

A new dictionary has no rules and no version. [Publish a version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-version) to add rules, then reference the dictionary ID and version ID in your [TTS requests](https://docs.fish.audio/developer-guide/core-features/fine-grained-control/pronunciation-dictionaries#use-a-published-dictionary).

cURL

Python

TypeScript

Go
    
    
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "name": "Product names",
        "description": "How to say our product names"
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    response = client.request(
        "POST",
        "/v1/pronunciation-dictionaries",
        body={"name": "Product names", "description": "How to say our product names"},
    )
    dictionary = response.json()
    print(dictionary["id"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    const data = await client.request<{ id: string; name: string }>(
      "POST",
      "/v1/pronunciation-dictionaries",
      {
        body: {
          name: "Product names",
          description: "How to say our product names",
        },
      }
    );
    console.log(data.id);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", "/v1/pronunciation-dictionaries", &fishaudio.RequestParams{
    		Body: map[string]any{
    			"name":        "Product names",
    			"description": "How to say our product names",
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID string `json:"id"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID)
    }
    

201

422
    
    
    {
      "id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "name": "Product names",
      "description": "How to say our product names",
      "latest_version_id": null,
      "item_count": 0,
      "preview_voice_id": null,
      "preview_model": null,
      "created_at": "2026-12-17T10:22:02.856946Z",
      "updated_at": "2026-12-17T10:22:02.856946Z"
    }
    
    
    
    {
      "status": 422,
      "message": "name: This field is required",
      "errors": [
        {
          "field": "name",
          "in": "body",
          "code": "required",
          "message": "This field is required"
        }
      ]
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Body

application/json

name

string

required

Display name for the dictionary (1-128 characters).

Required string length: `1 - 128`

Example:

`"Product names"`

description

string

default:""

Optional free-form description (up to 1024 characters).

Maximum string length: `1024`

Example:

`"Brand and product pronunciations for support scripts."`

#### Response

201

application/json

Document created, URL follows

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/create-dictionary.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/create-dictionary)

[List Dictionaries](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-dictionaries)[Get Dictionary](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-dictionary)
