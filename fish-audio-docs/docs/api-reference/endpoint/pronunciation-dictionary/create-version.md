---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-version/
title: Publish Version - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:47.123217+00:00
---

# Publish Version - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/create-version/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "expected_latest_version_id": null,
        "items": [
          {
            "key": "Kubernetes",
            "value": "K UW2 B ER0 N EH1 T IY0 Z"
          },
          {
            "key": "k8s",
            "value": "Kubernetes",
            "type": "alias"
          }
        ]
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "POST",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
        body={
            # None for the first version, else the dictionary's latest_version_id
            "expected_latest_version_id": None,
            "items": [
                {"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
                {"key": "k8s", "value": "Kubernetes", "type": "alias"},
            ],
        },
    )
    version = response.json()
    print(version["id"], version["version_number"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{ id: string; version_number: number }>(
      "POST",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`,
      {
        body: {
          // null for the first version, else the dictionary's latest_version_id
          expected_latest_version_id: null,
          items: [
            {
              key: "Kubernetes",
              value: "K UW2 B ER0 N EH1 T IY0 Z",
            },
            {
              key: "k8s",
              value: "Kubernetes",
              type: "alias",
            },
          ],
        },
      }
    );
    console.log(data.id, data.version_number);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", path, &fishaudio.RequestParams{
    		Body: map[string]any{
    			// nil for the first version, else the dictionary's latest_version_id
    			"expected_latest_version_id": nil,
    			"items": []map[string]any{
    				{"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
    				{"key": "k8s", "value": "Kubernetes", "type": "alias"},
    			},
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID            string `json:"id"`
    		VersionNumber int    `json:"version_number"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID, data.VersionNumber)
    }
    

201

409 Stale latest version

422
    
    
    {
      "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 1,
      "added_count": 2,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 2,
      "created_at": "2026-12-17T10:22:06.123005Z",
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
        }
      ]
    }
    
    
    
    {
      "status": 409,
      "message": "Latest version mismatch"
    }
    
    
    
    {
      "status": 422,
      "message": "items[0].type: Must be one of: phoneme, alias",
      "errors": [
        {
          "field": "items[0].type",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: phoneme, alias"
        }
      ]
    }
    

Pronunciation Dictionaries

# Publish Version

Copy pageCopy page

Publish a new immutable version of a pronunciation dictionary

Copy pageCopy page

POST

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
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "expected_latest_version_id": null,
        "items": [
          {
            "key": "Kubernetes",
            "value": "K UW2 B ER0 N EH1 T IY0 Z"
          },
          {
            "key": "k8s",
            "value": "Kubernetes",
            "type": "alias"
          }
        ]
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "POST",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
        body={
            # None for the first version, else the dictionary's latest_version_id
            "expected_latest_version_id": None,
            "items": [
                {"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
                {"key": "k8s", "value": "Kubernetes", "type": "alias"},
            ],
        },
    )
    version = response.json()
    print(version["id"], version["version_number"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{ id: string; version_number: number }>(
      "POST",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`,
      {
        body: {
          // null for the first version, else the dictionary's latest_version_id
          expected_latest_version_id: null,
          items: [
            {
              key: "Kubernetes",
              value: "K UW2 B ER0 N EH1 T IY0 Z",
            },
            {
              key: "k8s",
              value: "Kubernetes",
              type: "alias",
            },
          ],
        },
      }
    );
    console.log(data.id, data.version_number);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", path, &fishaudio.RequestParams{
    		Body: map[string]any{
    			// nil for the first version, else the dictionary's latest_version_id
    			"expected_latest_version_id": nil,
    			"items": []map[string]any{
    				{"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
    				{"key": "k8s", "value": "Kubernetes", "type": "alias"},
    			},
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID            string `json:"id"`
    		VersionNumber int    `json:"version_number"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID, data.VersionNumber)
    }
    

201

409 Stale latest version

422
    
    
    {
      "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 1,
      "added_count": 2,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 2,
      "created_at": "2026-12-17T10:22:06.123005Z",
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
        }
      ]
    }
    
    
    
    {
      "status": 409,
      "message": "Latest version mismatch"
    }
    
    
    
    {
      "status": 422,
      "message": "items[0].type: Must be one of: phoneme, alias",
      "errors": [
        {
          "field": "items[0].type",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: phoneme, alias"
        }
      ]
    }
    

Each version holds the complete, ordered rule list; send every rule you want in the new version, not only the changes. Published versions never change, so TTS requests pinned to an older version keep using its rules. Set `expected_latest_version_id` to the dictionary’s current `latest_version_id`, or `null` for the first version. If another version was published in the meantime, the request returns 409. Fetch the new latest version, merge its rules with your changes, and publish again with its ID; resending your original list would drop the other publisher’s changes. For the rule fields, rule types and limits, see [Write Pronunciation Rules](https://docs.fish.audio/developer-guide/core-features/fine-grained-control/pronunciation-dictionaries#write-pronunciation-rules).

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    curl --fail --request POST \
      https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "expected_latest_version_id": null,
        "items": [
          {
            "key": "Kubernetes",
            "value": "K UW2 B ER0 N EH1 T IY0 Z"
          },
          {
            "key": "k8s",
            "value": "Kubernetes",
            "type": "alias"
          }
        ]
      }'
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    dictionary_id = "YOUR_DICTIONARY_ID"
    response = client.request(
        "POST",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions",
        body={
            # None for the first version, else the dictionary's latest_version_id
            "expected_latest_version_id": None,
            "items": [
                {"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
                {"key": "k8s", "value": "Kubernetes", "type": "alias"},
            ],
        },
    )
    version = response.json()
    print(version["id"], version["version_number"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const data = await client.request<{ id: string; version_number: number }>(
      "POST",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions`,
      {
        body: {
          // null for the first version, else the dictionary's latest_version_id
          expected_latest_version_id: null,
          items: [
            {
              key: "Kubernetes",
              value: "K UW2 B ER0 N EH1 T IY0 Z",
            },
            {
              key: "k8s",
              value: "Kubernetes",
              type: "alias",
            },
          ],
        },
      }
    );
    console.log(data.id, data.version_number);
    
    
    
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
    	resp, err := client.Request(ctx, "POST", path, &fishaudio.RequestParams{
    		Body: map[string]any{
    			// nil for the first version, else the dictionary's latest_version_id
    			"expected_latest_version_id": nil,
    			"items": []map[string]any{
    				{"key": "Kubernetes", "value": "K UW2 B ER0 N EH1 T IY0 Z"},
    				{"key": "k8s", "value": "Kubernetes", "type": "alias"},
    			},
    		},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		ID            string `json:"id"`
    		VersionNumber int    `json:"version_number"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Println(data.ID, data.VersionNumber)
    }
    

201

409 Stale latest version

422
    
    
    {
      "id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "dictionary_id": "6b1f3e8a2c4d4f7e9a0b5c2d8e1f4a37",
      "description": "",
      "version_number": 1,
      "added_count": 2,
      "removed_count": 0,
      "changed_count": 0,
      "item_count": 2,
      "created_at": "2026-12-17T10:22:06.123005Z",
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
        }
      ]
    }
    
    
    
    {
      "status": 409,
      "message": "Latest version mismatch"
    }
    
    
    
    {
      "status": 422,
      "message": "items[0].type: Must be one of: phoneme, alias",
      "errors": [
        {
          "field": "items[0].type",
          "in": "body",
          "code": "invalid_choice",
          "message": "Must be one of: phoneme, alias"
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

dictionary_id

string

required

#### Body

application/json

expected_latest_version_id

string | null

Optimistic-concurrency guard: the latest version ID the caller believes is current, or null for the first publish. A mismatch returns 409.

Example:

`"1c3e5a7b9d0f4a2c8e6b4d1f3a5c7e9b"`

description

string

default:""

Optional version note (up to 1024 characters).

Maximum string length: `1024`

Example:

`"Add the new product names"`

items

PronunciationDictionaryItemPayload · object[]

Complete ordered rule list for the new version (up to 5000 rules). Keys must be unique within the version; order is the engine's application order.

Maximum array length: `5000`

Show child attributes

#### Response

201

application/json

Document created, URL follows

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

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/create-version.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/create-version)

[List Versions](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/list-versions)[Get Version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-version)
