---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-version/
title: Get Version - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:45.660075+00:00
---

# Get Version - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-version/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    curl --fail \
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
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    for item in response.json()["items"]:
        print(item["key"], "->", item["value"], item["type"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      items: { key: string; value: string; type: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    for (const item of data.items) {
      console.log(item.key, "->", item.value, item.type);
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Items []struct {
    			Key   string `json:"key"`
    			Value string `json:"value"`
    			Type  string `json:"type"`
    		} `json:"items"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, item := range data.Items {
    		fmt.Println(item.Key, "->", item.Value, item.Type)
    	}
    }
    

200

404
    
    
    {
      "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 2,
      "added_count": 1,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 3,
      "created_at": "2026-12-17T10:22:07.536000Z",
      "items": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
    }
    

Pronunciation Dictionaries

# Get Version

Copy pageCopy page

Get a published version and its rules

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
    curl --fail \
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
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    for item in response.json()["items"]:
        print(item["key"], "->", item["value"], item["type"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      items: { key: string; value: string; type: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    for (const item of data.items) {
      console.log(item.key, "->", item.value, item.type);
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Items []struct {
    			Key   string `json:"key"`
    			Value string `json:"value"`
    			Type  string `json:"type"`
    		} `json:"items"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, item := range data.Items {
    		fmt.Println(item.Key, "->", item.Value, item.Type)
    	}
    }
    

200

404
    
    
    {
      "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 2,
      "added_count": 1,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 3,
      "created_at": "2026-12-17T10:22:07.536000Z",
      "items": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
    }
    

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    curl --fail \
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
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}",
    )
    for item in response.json()["items"]:
        print(item["key"], "->", item["value"], item["type"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      items: { key: string; value: string; type: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}`
    );
    for (const item of data.items) {
      console.log(item.key, "->", item.value, item.type);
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
    	// YOUR_VERSION_ID: the ID of one of its versions.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID)
    	resp, err := client.Request(ctx, "GET", path, nil)
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Items []struct {
    			Key   string `json:"key"`
    			Value string `json:"value"`
    			Type  string `json:"type"`
    		} `json:"items"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	for _, item := range data.Items {
    		fmt.Println(item.Key, "->", item.Value, item.Type)
    	}
    }
    

200

404
    
    
    {
      "id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 2,
      "added_count": 1,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 3,
      "created_at": "2026-12-17T10:22:07.536000Z",
      "items": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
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

200

application/json

Request fulfilled, document follows

A version with its full ordered rule list.

id

string

required

Stable version identifier.

Example:

`"1c3e5a7b9d0f4a2c8e6b4d1f3a5c7e9b"`

dictionary_id

string

required

Dictionary this version belongs to.

Example:

`"9b2f5c0d4e6a4f4c8a1d3e5f7a9b0c2d"`

description

string

required

Version note entered when publishing.

Example:

`"Add the new product names"`

created_at

string<date-time>

required

Publish time (UTC).

Example:

`"2026-11-05T04:02:44Z"`

items

PronunciationDictionaryV1Item · object[]

required

Rules in application order.

Show child attributes

version_number

integer | null

Monotonic version number within the dictionary. Null only for versions published before version numbers existed.

Example:

`3`

added_count

integer

default:0

Rules added relative to the previous version.

Example:

`2`

removed_count

integer

default:0

Rules removed relative to the previous version.

Example:

`0`

changed_count

integer

default:0

Rules whose key, value, type or case sensitivity changed.

Example:

`1`

item_count

integer

default:0

Total number of rules in this version.

Example:

`12`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/get-version.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/get-version)

[Publish Version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-version)[Compare Versions](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/compare-versions)
