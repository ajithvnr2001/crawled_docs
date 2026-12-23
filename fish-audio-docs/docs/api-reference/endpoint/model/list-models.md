---
url: https://docs.fish.audio/api-reference/endpoint/model/list-models/
title: List Models - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-23T15:01:49.161949+00:00
---

# List Models - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/model/list-models/

cURL

Python

TypeScript

Go
    
    
    # Add --data self=true for your workspace's voices only.
    curl --fail --get https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --data language=en \
      --data sort_by=score \
      --data page_size=10
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Add self_only=True for your workspace's voices only.
    page = client.voices.list(
        language="en", sort_by="score", page_size=10
    )
    for voice in page.items:
        print(voice.id, voice.title)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Add self: true for your workspace's voices only.
    const page = await client.voices.search({
      language: "en",
      sort_by: "score",
      page_size: 10,
    });
    for (const voice of page.items) {
      console.log(voice._id, voice.title);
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
    	// SelfOnly: true lists only your workspace's voices.
    	params := &fishaudio.ListVoicesParams{
    		Language: []string{"en"},
    		SortBy:   "score",
    		PageSize: 10,
    	}
    	page, err := client.Voices.List(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	for _, voice := range page.Items {
    		fmt.Println(voice.ID, voice.Title)
    	}
    }
    

200
    
    
    {
      "max_offset": 1000,
      "accessible_upper_bound": 200,
      "window_limited": false,
      "total_is_exact": true,
      "total": 200,
      "items": [
        {
          "_id": "933563129e564b19a115bedd57b7406a",
          "type": "tts",
          "title": "Sarah",
          "description": "An engaged speaker. ",
          "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
          "train_mode": "fast",
          "state": "trained",
          "tags": [
            "female",
            "young",
            "conversational",
            "narration",
            "soft",
            "breathy",
            "intimate",
            "gentle",
            "sincere"
          ],
          "samples": [
            {
              "title": "Default Sample",
              "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
              "task_id": "4e204945670c460c86fdab57512cb308",
              "audio": "https://platform.r2.fish.audio/task/4e204945670c460c86fdab57512cb308.mp3"
            }
          ],
          "created_at": "2025-08-09T07:42:04.474000Z",
          "updated_at": "2026-11-26T05:27:04.040000Z",
          "languages": [
            "en"
          ],
          "visibility": "public",
          "lock_visibility": true,
          "dmca_taken_down": false,
          "takedown_category": null,
          "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
          "source": "voice_design",
          "licensed": false,
          "pvc_release_state": null,
          "pvc_notice_period_months": null,
          "pvc_released_at": null,
          "pvc_retire_requested_at": null,
          "pvc_retire_effective_at": null,
          "quality": null,
          "like_count": 9783,
          "mark_count": 2926,
          "shared_count": 3272,
          "task_count": 3033678,
          "unliked": false,
          "liked": false,
          "marked": false,
          "author": {
            "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
            "nickname": "Fish Official",
            "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
          }
        }
      ],
      "has_more": true
    }
    

Voice Models

# List Models

Copy pageCopy page

Get a list of all models

Copy pageCopy page

GET

/

model

Try it

cURL

Python

TypeScript

Go
    
    
    # Add --data self=true for your workspace's voices only.
    curl --fail --get https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --data language=en \
      --data sort_by=score \
      --data page_size=10
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Add self_only=True for your workspace's voices only.
    page = client.voices.list(
        language="en", sort_by="score", page_size=10
    )
    for voice in page.items:
        print(voice.id, voice.title)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Add self: true for your workspace's voices only.
    const page = await client.voices.search({
      language: "en",
      sort_by: "score",
      page_size: 10,
    });
    for (const voice of page.items) {
      console.log(voice._id, voice.title);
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
    	// SelfOnly: true lists only your workspace's voices.
    	params := &fishaudio.ListVoicesParams{
    		Language: []string{"en"},
    		SortBy:   "score",
    		PageSize: 10,
    	}
    	page, err := client.Voices.List(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	for _, voice := range page.Items {
    		fmt.Println(voice.ID, voice.Title)
    	}
    }
    

200
    
    
    {
      "max_offset": 1000,
      "accessible_upper_bound": 200,
      "window_limited": false,
      "total_is_exact": true,
      "total": 200,
      "items": [
        {
          "_id": "933563129e564b19a115bedd57b7406a",
          "type": "tts",
          "title": "Sarah",
          "description": "An engaged speaker. ",
          "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
          "train_mode": "fast",
          "state": "trained",
          "tags": [
            "female",
            "young",
            "conversational",
            "narration",
            "soft",
            "breathy",
            "intimate",
            "gentle",
            "sincere"
          ],
          "samples": [
            {
              "title": "Default Sample",
              "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
              "task_id": "4e204945670c460c86fdab57512cb308",
              "audio": "https://platform.r2.fish.audio/task/4e204945670c460c86fdab57512cb308.mp3"
            }
          ],
          "created_at": "2025-08-09T07:42:04.474000Z",
          "updated_at": "2026-11-26T05:27:04.040000Z",
          "languages": [
            "en"
          ],
          "visibility": "public",
          "lock_visibility": true,
          "dmca_taken_down": false,
          "takedown_category": null,
          "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
          "source": "voice_design",
          "licensed": false,
          "pvc_release_state": null,
          "pvc_notice_period_months": null,
          "pvc_released_at": null,
          "pvc_retire_requested_at": null,
          "pvc_retire_effective_at": null,
          "quality": null,
          "like_count": 9783,
          "mark_count": 2926,
          "shared_count": 3272,
          "task_count": 3033678,
          "unliked": false,
          "liked": false,
          "marked": false,
          "author": {
            "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
            "nickname": "Fish Official",
            "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
          }
        }
      ],
      "has_more": true
    }
    

cURL

Python

TypeScript

Go
    
    
    # Add --data self=true for your workspace's voices only.
    curl --fail --get https://api.fish.audio/model \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --data language=en \
      --data sort_by=score \
      --data page_size=10
    
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    # Add self_only=True for your workspace's voices only.
    page = client.voices.list(
        language="en", sort_by="score", page_size=10
    )
    for voice in page.items:
        print(voice.id, voice.title)
    
    
    
    import { FishAudioClient } from "fish-audio";
    
    // Reads FISH_API_KEY from the environment.
    const client = new FishAudioClient();
    
    // Add self: true for your workspace's voices only.
    const page = await client.voices.search({
      language: "en",
      sort_by: "score",
      page_size: 10,
    });
    for (const voice of page.items) {
      console.log(voice._id, voice.title);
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
    	// SelfOnly: true lists only your workspace's voices.
    	params := &fishaudio.ListVoicesParams{
    		Language: []string{"en"},
    		SortBy:   "score",
    		PageSize: 10,
    	}
    	page, err := client.Voices.List(ctx, params)
    	if err != nil {
    		log.Fatal(err)
    	}
    	for _, voice := range page.Items {
    		fmt.Println(voice.ID, voice.Title)
    	}
    }
    

200
    
    
    {
      "max_offset": 1000,
      "accessible_upper_bound": 200,
      "window_limited": false,
      "total_is_exact": true,
      "total": 200,
      "items": [
        {
          "_id": "933563129e564b19a115bedd57b7406a",
          "type": "tts",
          "title": "Sarah",
          "description": "An engaged speaker. ",
          "cover_image": "coverimage/933563129e564b19a115bedd57b7406a/5b985e15f0",
          "train_mode": "fast",
          "state": "trained",
          "tags": [
            "female",
            "young",
            "conversational",
            "narration",
            "soft",
            "breathy",
            "intimate",
            "gentle",
            "sincere"
          ],
          "samples": [
            {
              "title": "Default Sample",
              "text": "When you're creating something new, there's this beautiful mix of wonder and fear. And it's overwhelming sometimes, and scary, but also incredibly magical. And even though the process isn't perfect, those moments of uncertainty make the whole journey more meaningful and real.",
              "task_id": "4e204945670c460c86fdab57512cb308",
              "audio": "https://platform.r2.fish.audio/task/4e204945670c460c86fdab57512cb308.mp3"
            }
          ],
          "created_at": "2025-08-09T07:42:04.474000Z",
          "updated_at": "2026-11-26T05:27:04.040000Z",
          "languages": [
            "en"
          ],
          "visibility": "public",
          "lock_visibility": true,
          "dmca_taken_down": false,
          "takedown_category": null,
          "default_text": "When you're creating something new, there's this beautiful mix of wonder and fear. It's overwhelming sometimes, and scary… [emphasis] but that's exactly where the magic happens.",
          "source": "voice_design",
          "licensed": false,
          "pvc_release_state": null,
          "pvc_notice_period_months": null,
          "pvc_released_at": null,
          "pvc_retire_requested_at": null,
          "pvc_retire_effective_at": null,
          "quality": null,
          "like_count": 9783,
          "mark_count": 2926,
          "shared_count": 3272,
          "task_count": 3033678,
          "unliked": false,
          "liked": false,
          "marked": false,
          "author": {
            "_id": "d8b0991f96b44e489422ca2ddf0bd31d",
            "nickname": "Fish Official",
            "avatar": "avatars/d8b0991f96b44e489422ca2ddf0bd31d"
          }
        }
      ],
      "has_more": true
    }
    

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form `Bearer <token>`, where `<token>` is your auth token.

#### Query Parameters

page_size

integer

default:10

Page size

Required range: `1 <= x <= 100`

page_number

integer

default:1

Page number

Required range: `x >= 1`

title

string | null

Search term. Matches the voice title, description and tags; with self, the title only.

tag

string[]stringstring[]string

Tag to filter models

self

boolean

default:false

If True, return models owned by the active workspace

author_id

string | null

Author ID to filter public models; ignored if self is True

language

string[]stringstring[]string

Language to filter models. Repeatable; a voice in any of the given languages is returned.

title_language

string[]stringstring[]string

Title language to filter models

visibility

enum<string> | null

Visibility to filter workspace models; ignored unless self is True

Available options: 

`public`, 

`private`, 

`unlist`

licensed

boolean

default:false

If True, only voices licensed by Fish Audio (rights secured from the voice owner) are returned; ignored if self is True

source

enum<string>[]enum<string>enum<string>[]enum<string>

Filter by how a voice was made: pvc (professional voice clone), licensed, voice_design (AI-designed from a text description), or normal (everything else). Repeatable; a voice matching any value is returned. Combines with the other filters; ignored if self is True. With the default sort_by=score and no title, the results are the 200 top-ranked matches; sort by created_at or task_count to page past them.

Available options: 

`pvc`, 

`licensed`, 

`voice_design`, 

`normal`

sort_by

enum<string>

default:score

Available options: 

`score`, 

`task_count`, 

`created_at`

#### Response

200 - application/json

Request fulfilled, document follows

total

integer

required

Number of items in this result when `total_is_exact` is `true` (a search may keep only its best matches). Otherwise only a paging hint that can be capped, a minimum or a placeholder; do not show it as a count.

items

ModelEntity · object[]

required

Show child attributes

max_offset

integer | null

A page must start at a zero-based item offset below this value. A page that starts at or past it comes back with no items. `null` when the list sets no such limit.

accessible_upper_bound

integer | null

The most items you can reach by paging with this page size. The last allowed page can end past `max_offset`. `null` when the list sets no such limit.

window_limited

boolean

default:false

`true` when the requested page starts at or past `max_offset`, or when the list found more items past the last page you can reach. A list that does not count every item may report this only on its last reachable page. To reach the rest, narrow the query with a filter or search where the list offers one.

total_is_exact

boolean

default:true

`true` when `total` is the exact number of items in this result. When `false`, `total` is only a paging hint: use `has_more` to decide whether to request another page, and do not show `total` as a count.

has_more

boolean | null

Whether you can request the next page. `false` on the last page paging can reach, even when more items exist (see `window_limited`). `null` when the list does not report it.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/model/list-models.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/model/list-models)

[Voice Design](https://docs.fish.audio/api-reference/endpoint/openapi-v1/voice-design)[Create Model](https://docs.fish.audio/api-reference/endpoint/model/create-model)
