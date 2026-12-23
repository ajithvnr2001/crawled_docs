---
url: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/compare-versions/
title: Compare Versions - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:46.929377+00:00
---

# Compare Versions - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/compare-versions/

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    BASE_VERSION_ID=YOUR_BASE_VERSION_ID
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID/compare?base_version_id=$BASE_VERSION_ID" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    base_version_id = "YOUR_BASE_VERSION_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}/compare",
        query={"base_version_id": base_version_id},
    )
    diff = response.json()
    print(f"{diff['added']} added, {diff['removed']} removed, {diff['changed']} changed")
    for row in diff["rows"]:
        print(row["status"], row["key"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      added: number;
      removed: number;
      changed: number;
      rows: { status: string; key: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    // YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const baseVersionId = "YOUR_BASE_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}/compare`,
      {
        query: { base_version_id: baseVersionId },
      }
    );
    console.log(
      `${data.added} added, ${data.removed} removed, ${data.changed} changed`
    );
    for (const row of data.rows) {
      console.log(row.status, row.key);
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
    	// YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	baseVersionID := "YOUR_BASE_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID) + "/compare"
    	resp, err := client.Request(ctx, "GET", path, &fishaudio.RequestParams{
    		Query: map[string]any{"base_version_id": baseVersionID},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Added   int `json:"added"`
    		Removed int `json:"removed"`
    		Changed int `json:"changed"`
    		Rows    []struct {
    			Status string `json:"status"`
    			Key    string `json:"key"`
    		} `json:"rows"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%d added, %d removed, %d changed\n", data.Added, data.Removed, data.Changed)
    	for _, row := range data.Rows {
    		fmt.Println(row.Status, row.Key)
    	}
    }
    

200

404

422
    
    
    {
      "version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "base_version_id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "added": 1,
      "removed": 0,
      "changed": 0,
      "rows": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false,
          "order": 0,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false,
          "order": 1,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true,
          "order": 2,
          "status": "added",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
    }
    
    
    
    {
      "status": 422,
      "message": "base_version_id: This field is required",
      "errors": [
        {
          "field": "base_version_id",
          "in": "query",
          "code": "required",
          "message": "This field is required"
        }
      ]
    }
    

Pronunciation Dictionaries

# Compare Versions

Copy pageCopy page

Compare the rules of two versions of a pronunciation dictionary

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

/

compare

Try it

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    BASE_VERSION_ID=YOUR_BASE_VERSION_ID
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID/compare?base_version_id=$BASE_VERSION_ID" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    base_version_id = "YOUR_BASE_VERSION_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}/compare",
        query={"base_version_id": base_version_id},
    )
    diff = response.json()
    print(f"{diff['added']} added, {diff['removed']} removed, {diff['changed']} changed")
    for row in diff["rows"]:
        print(row["status"], row["key"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      added: number;
      removed: number;
      changed: number;
      rows: { status: string; key: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    // YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const baseVersionId = "YOUR_BASE_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}/compare`,
      {
        query: { base_version_id: baseVersionId },
      }
    );
    console.log(
      `${data.added} added, ${data.removed} removed, ${data.changed} changed`
    );
    for (const row of data.rows) {
      console.log(row.status, row.key);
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
    	// YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	baseVersionID := "YOUR_BASE_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID) + "/compare"
    	resp, err := client.Request(ctx, "GET", path, &fishaudio.RequestParams{
    		Query: map[string]any{"base_version_id": baseVersionID},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Added   int `json:"added"`
    		Removed int `json:"removed"`
    		Changed int `json:"changed"`
    		Rows    []struct {
    			Status string `json:"status"`
    			Key    string `json:"key"`
    		} `json:"rows"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%d added, %d removed, %d changed\n", data.Added, data.Removed, data.Changed)
    	for _, row := range data.Rows {
    		fmt.Println(row.Status, row.Key)
    	}
    }
    

200

404

422
    
    
    {
      "version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "base_version_id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "added": 1,
      "removed": 0,
      "changed": 0,
      "rows": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false,
          "order": 0,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false,
          "order": 1,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true,
          "order": 2,
          "status": "added",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
    }
    
    
    
    {
      "status": 422,
      "message": "base_version_id: This field is required",
      "errors": [
        {
          "field": "base_version_id",
          "in": "query",
          "code": "required",
          "message": "This field is required"
        }
      ]
    }
    

`version_id` is the version you are looking at and `base_version_id` is the version it is compared with.

cURL

Python

TypeScript

Go
    
    
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    DICTIONARY_ID=YOUR_DICTIONARY_ID
    VERSION_ID=YOUR_VERSION_ID
    BASE_VERSION_ID=YOUR_BASE_VERSION_ID
    curl --fail \
      "https://api.fish.audio/v1/pronunciation-dictionaries/$DICTIONARY_ID/versions/$VERSION_ID/compare?base_version_id=$BASE_VERSION_ID" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # The SDK has no method for pronunciation dictionaries yet;
    # client.request() sends the request with your key.
    # YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    # YOUR_VERSION_ID: the ID of one of its versions.
    # YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    dictionary_id = "YOUR_DICTIONARY_ID"
    version_id = "YOUR_VERSION_ID"
    base_version_id = "YOUR_BASE_VERSION_ID"
    response = client.request(
        "GET",
        f"/v1/pronunciation-dictionaries/{dictionary_id}/versions/{version_id}/compare",
        query={"base_version_id": base_version_id},
    )
    diff = response.json()
    print(f"{diff['added']} added, {diff['removed']} removed, {diff['changed']} changed")
    for row in diff["rows"]:
        print(row["status"], row["key"])
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    type Result = {
      added: number;
      removed: number;
      changed: number;
      rows: { status: string; key: string }[];
    };
    
    // The SDK has no method for pronunciation dictionaries yet;
    // client.request() sends the request with your key.
    // YOUR_DICTIONARY_ID: the ID of one of your dictionaries.
    // YOUR_VERSION_ID: the ID of one of its versions.
    // YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    const dictionaryId = "YOUR_DICTIONARY_ID";
    const versionId = "YOUR_VERSION_ID";
    const baseVersionId = "YOUR_BASE_VERSION_ID";
    const data = await client.request<Result>(
      "GET",
      `/v1/pronunciation-dictionaries/${dictionaryId}/versions/${versionId}/compare`,
      {
        query: { base_version_id: baseVersionId },
      }
    );
    console.log(
      `${data.added} added, ${data.removed} removed, ${data.changed} changed`
    );
    for (const row of data.rows) {
      console.log(row.status, row.key);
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
    	// YOUR_BASE_VERSION_ID: the ID of the version to compare it with.
    	dictionaryID := "YOUR_DICTIONARY_ID"
    	versionID := "YOUR_VERSION_ID"
    	baseVersionID := "YOUR_BASE_VERSION_ID"
    	path := "/v1/pronunciation-dictionaries/" + url.PathEscape(dictionaryID) +
    		"/versions/" + url.PathEscape(versionID) + "/compare"
    	resp, err := client.Request(ctx, "GET", path, &fishaudio.RequestParams{
    		Query: map[string]any{"base_version_id": baseVersionID},
    	})
    	if err != nil {
    		log.Fatal(err)
    	}
    	var data struct {
    		Added   int `json:"added"`
    		Removed int `json:"removed"`
    		Changed int `json:"changed"`
    		Rows    []struct {
    			Status string `json:"status"`
    			Key    string `json:"key"`
    		} `json:"rows"`
    	}
    	if err := resp.JSON(&data); err != nil {
    		log.Fatal(err)
    	}
    	fmt.Printf("%d added, %d removed, %d changed\n", data.Added, data.Removed, data.Changed)
    	for _, row := range data.Rows {
    		fmt.Println(row.Status, row.Key)
    	}
    }
    

200

404

422
    
    
    {
      "version_id": "4a7d9e2b6c1f4b8a8e3d5c7f9a1b2e60",
      "base_version_id": "c8e2a4f6b1d34e5a9c7f0b2d4e6a8c13",
      "added": 1,
      "removed": 0,
      "changed": 0,
      "rows": [
        {
          "key": "Kubernetes",
          "value": "K UW2 B ER0 N EH1 T IY0 Z",
          "type": "phoneme",
          "case_sensitive": false,
          "order": 0,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "k8s",
          "value": "Kubernetes",
          "type": "alias",
          "case_sensitive": false,
          "order": 1,
          "status": "unchanged",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        },
        {
          "key": "SQL",
          "value": "EH1 S K Y UW1 EH1 L",
          "type": "phoneme",
          "case_sensitive": true,
          "order": 2,
          "status": "added",
          "base_key": null,
          "base_value": null,
          "base_type": null,
          "base_case_sensitive": null,
          "base_order": null
        }
      ]
    }
    
    
    
    {
      "status": 404,
      "message": "Pronunciation dictionary version not found"
    }
    
    
    
    {
      "status": 422,
      "message": "base_version_id: This field is required",
      "errors": [
        {
          "field": "base_version_id",
          "in": "query",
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

#### Path Parameters

dictionary_id

string

required

version_id

string

required

#### Query Parameters

base_version_id

string

required

Version to compare the target version against.

Example:

`"9b8c7d6e5f4a3b2c1d0e9f8a7b6c5d4e"`

#### Response

200

application/json

Request fulfilled, document follows

Row-level diff between two versions of one dictionary.

version_id

string

required

Target (viewed) version.

Example:

`"1c3e5a7b9d0f4a2c8e6b4d1f3a5c7e9b"`

base_version_id

string

required

Base version the target is compared against.

Example:

`"1c3e5a7b9d0f4a2c8e6b4d1f3a5c7e9b"`

added

integer

required

Number of added rows.

Example:

`1`

removed

integer

required

Number of removed rows.

Example:

`0`

changed

integer

required

Number of changed rows.

Example:

`2`

rows

PronunciationDictionaryV1CompareRow · object[]

required

Per-rule diff rows in target order, with removed rows last.

Show child attributes

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/pronunciation-dictionary/compare-versions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/pronunciation-dictionary/compare-versions)

[Get Version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/get-version)[Delete Version](https://docs.fish.audio/api-reference/endpoint/pronunciation-dictionary/delete-version)
