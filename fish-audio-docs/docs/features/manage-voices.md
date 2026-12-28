---
url: https://docs.fish.audio/features/manage-voices/
title: Manage Voices - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:55.578450+00:00
---

# Manage Voices - Fish Audio

> Source: https://docs.fish.audio/features/manage-voices/

## On this page

Back to top

  * When to use it
  * List your voices
  * Get, update, and delete
  * Implementation details
    * Filtering and pagination
    * Visibility
  * Going further



Voices

# Manage Voices

Copy pageCopy page

List, inspect, update, and delete your voice models

Copy pageCopy page

Every voice you [clone](https://docs.fish.audio/features/voice-cloning) becomes a model you own. List your library, look up a model’s details, rename or re-share it, and delete what you no longer need, all from the API directly, the Python library, or JavaScript.

## Use it in the web app

No code: manage voices in the browser.

## API reference

Every endpoint for voice models.

## Cookbooks

Search and reuse Library voices.

## When to use it

## Browse your library

List the voices you’ve created or saved.

## Find a voice id

Look up the `reference_id` to use in [Text to Speech](https://docs.fish.audio/features/text-to-speech).

## Update metadata

Rename, re-tag, or change a model’s visibility.

## Clean up

Delete models you no longer use.

## List your voices

Page through your library. The response carries the `total` count and the `items` for the current page. Install the SDK first: `pip install fish-audio-sdk` or `npm install fish-audio`.

Python

API (curl)

JavaScript
    
    
    from fishaudio import FishAudio
    
    client = FishAudio()  # reads FISH_API_KEY
    
    page = client.voices.list(self_only=True, page_size=20)
    
    print(f"{page.total} voices")
    for v in page.items:
        print(v.id, v.title, v.state, v.visibility)
    
    
    
    curl "https://api.fish.audio/model?self=true&page_size=20" \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    # Response: { "total": 42, "items": [ ... ], "has_more": true }
    
    
    
    // Save as voices.mjs: top-level await needs an ES module
    import { FishAudioClient } from "fish-audio";
    
    const client = new FishAudioClient({ apiKey: process.env.FISH_API_KEY });
    
    const page = await client.voices.search({ self: true, page_size: 20 });
    
    console.log(`${page.total} voices`);
    for (const v of page.items) {
      console.log(v._id ?? v.id, v.title, v.state, v.visibility);
    }
    

## Get, update, and delete

Use a voice **id** to inspect a single model, change its metadata, or remove it.

Python

API (curl)
    
    
    # Inspect one model
    voice = client.voices.get("YOUR_VOICE_ID")
    print(voice.title, voice.state)
    
    # Update metadata (only the fields you pass change)
    client.voices.update(
        "YOUR_VOICE_ID",
        title="Updated title",
        visibility="unlist",
    )
    
    
    
    # Inspect one model
    curl https://api.fish.audio/model/YOUR_VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    
    # Update metadata
    curl --request PATCH https://api.fish.audio/model/YOUR_VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{ "title": "Updated title", "visibility": "unlist" }'
    

Deleting a voice is permanent: you cannot restore it. A deleted voice no longer counts toward the voices in your account.

Python

API (curl)
    
    
    client.voices.delete("YOUR_VOICE_ID")
    
    
    
    curl --request DELETE https://api.fish.audio/model/YOUR_VOICE_ID \
      --header "Authorization: Bearer $FISH_API_KEY"
    

## Implementation details

### Filtering and pagination

Narrow the list with `title`, `tags`, or `language`, and page with `page_size` and `page_number`. Omit `self_only` (API: `self`) to search the public [Voice Library](https://docs.fish.audio/overview/platform) instead of just your own models. In the public Voice Library, a page must start within the first 1,000 voices but can end past them: with `page_size=30` the last page you can request is page 34, which ends at voice 1,020, and later pages come back empty. When `total_is_exact` is `false`, `total` only shows how far paging reaches (`1020` here), not how many voices match, so do not show it as a count. A title search in the default order (without `author_id` or `licensed`) returns at most its 200 best matches, and `total` counts only those. To reach other voices, narrow the search, for example with `title`.

Python

API (curl)
    
    
    page = client.voices.list(
        self_only=True,
        title="narration",
        page_size=50,
        page_number=2,
    )
    
    
    
    curl "https://api.fish.audio/model?self=true&title=narration&page_size=50&page_number=2" \
      --header "Authorization: Bearer $FISH_API_KEY"
    

To read every voice you can reach, request the next page while `has_more` is `true`: it is `false` on the last page paging can reach, even when more voices match. The SDKs return `has_more` and `total_is_exact` on each page, with the API’s other paging fields (in Go, `HasMore` and `TotalIsExact`, nil when the response leaves them out).

Python

JavaScript

Go
    
    
    page_number = 1
    while True:
        page = client.voices.list(
            title="narration",
            page_size=50,
            page_number=page_number,
        )
        for v in page.items:
            print(v.id, v.title)
        if not page.has_more:
            break
        page_number += 1
    
    if page.total_is_exact:
        print(f"{page.total} voices")
    
    
    
    let page;
    let pageNumber = 1;
    do {
      page = await client.voices.search({
        title: "narration",
        page_size: 50,
        page_number: pageNumber++,
      });
      for (const v of page.items) {
        console.log(v._id, v.title);
      }
    } while (page.has_more);
    
    if (page.total_is_exact) {
      console.log(`${page.total} voices`);
    }
    
    
    
    for pageNumber := 1; ; pageNumber++ {
    	page, err := client.Voices.List(ctx, &fishaudio.ListVoicesParams{
    		Title:      "narration",
    		PageSize:   50,
    		PageNumber: pageNumber,
    	})
    	if err != nil {
    		return err
    	}
    	for _, v := range page.Items {
    		fmt.Println(v.ID, v.Title)
    	}
    	if page.HasMore == nil || !*page.HasMore {
    		break
    	}
    }
    

### Visibility

Switch a model between `private` and `unlist` (shareable link) with `update`. A model created through the API cannot be made `public`: the request returns `400`. To list a voice in the Voice Library, create and publish it in the [Fish Audio web app](https://fish.audio/app/voice-cloning?utm_source=docs&utm_medium=content&utm_content=manage-voices). A published voice can be used by anyone as a `reference_id`.

## Going further

## Clone a voice

Create a new model from audio samples.

## Speak with a voice

Use any voice id as `reference_id`.

## Voice Models API

Every endpoint for listing and managing models.

## Python reference

The full `voices` resource surface.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/manage-voices.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/manage-voices)

[Voice Cloning](https://docs.fish.audio/features/voice-cloning)[Record a Voice Sample](https://docs.fish.audio/features/voice-cloning/record-a-sample)
