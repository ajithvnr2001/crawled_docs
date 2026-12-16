---
url: https://docs.fish.audio/agents/telephony/do-not-call/
title: Do-Not-Call List for Voice Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T18:11:15.488472+00:00
---

# Do-Not-Call List for Voice Agents - Fish Audio

> Source: https://docs.fish.audio/agents/telephony/do-not-call/

## On this page

Back to top

  * How a number gets on the list
  * What happens to a listed number
  * Manage the list



Telephony

# Do-Not-Call List for Voice Agents

Copy pageCopy page

Numbers your workspace’s outbound calls never dial, filled in when a person asks not to be called again

Copy pageCopy page

Each workspace has a do-not-call list. No outbound call from the workspace reaches a number on it, whether a [campaign](https://docs.fish.audio/agents/telephony/campaigns) or a [single call](https://docs.fish.audio/agents/telephony/outbound-calls) places it. Calls from that number to your agents are answered as usual.

## How a number gets on the list

  * **A person asks.** When someone asks not to be called again during an outbound call, the number is added after the call ends. The session shows it as `do_not_call_requested`.
  * **You add it.** Add numbers yourself, for example the opt-outs you already hold.

The list starts empty, and a number stays on it until you remove it.

## What happens to a listed number

  * A single call to it is refused with `422 do_not_call`.
  * A campaign does not call it. Adding it as a contact is rejected with `do_not_call`, and a contact already waiting ends as `do_not_call`.



## Manage the list

  * Console

  * API




Open **Campaigns** in the sidebar and choose the **Do not call** tab. Add numbers by hand or from a CSV file, search by number, remove an entry, or export the list.
    
    
    curl --request POST https://api.fish.audio/v1/agent/do-not-call \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{ "phone_numbers": ["+14155550123", "+14155550188"] }'
    
    
    
    { "added": 2, "already_listed": 0, "invalid": [] }
    

One request takes up to 10,000 numbers. `GET /v1/agent/do-not-call` lists the entries, `POST /v1/agent/do-not-call/remove` takes numbers off the list, and `DELETE /v1/agent/do-not-call/{entry_id}` removes one entry. A team with more than one workspace names the workspace with `workspace_id`.

A removed number can be called again.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/telephony/do-not-call.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/telephony/do-not-call)

[Campaigns](https://docs.fish.audio/agents/telephony/campaigns)[Call Transfers](https://docs.fish.audio/agents/telephony/transfers)
