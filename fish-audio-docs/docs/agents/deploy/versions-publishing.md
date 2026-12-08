---
url: https://docs.fish.audio/agents/deploy/versions-publishing/
title: Voice Agent Versions & Publishing - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:40:05.028152+00:00
---

# Voice Agent Versions & Publishing - Fish Audio

> Source: https://docs.fish.audio/agents/deploy/versions-publishing/

## On this page

Back to top

  * Draft vs. published
  * Publish the draft
  * Version history
  * Edit a version title and description
  * Roll back the live version
    * Switch only if nobody else has
    * When the target version needs something that is gone
    * Publishing after a rollback
    * Example: switch back, then forward again
  * Deployment history
  * Clone an agent
  * Going further



Deploy

# Voice Agent Versions & Publishing

Copy pageCopy page

Edit safely in a draft, then publish an immutable version that live sessions run

Copy pageCopy page

Every agent has one **draft** and a linear history of **published versions**. Edits in the Builder or via the API always land in the draft. Production sessions never see them until you publish. Publishing snapshots the draft into an immutable, numbered version and makes it the **live** version, the one new sessions run. A rollback can later make an earlier version live again.

## Edit the draft

Prompt, voice, and conversation settings, all autosaved.

## Test before publishing

Preview calls talk to the draft, not the live version.

## Automate via API

Manage drafts, publishing, and version history programmatically.

## Draft vs. published

| Draft| Published version  
---|---|---  
Mutability| Editable: Builder and `PATCH .../config` write here| Immutable snapshot  
Used by| [Preview calls](https://docs.fish.audio/agents/test/preview-calls) and [agent tests](https://docs.fish.audio/agents/test/agent-tests)| Production sessions: web, SDK, and phone  
History| One per agent, always current| `version_number` increments with each publish  
  
An agent that has never been published cannot take production sessions: session creation returns `409` until the first publish.

Phone number settings are not part of the agent, so they are not versioned. Which agent a number is bound to, its [transfer caller ID](https://docs.fish.audio/agents/telephony/transfers#caller-id-on-transfers), and an [imported number’s SIP configuration](https://docs.fish.audio/agents/telephony/byo-sip#update-the-configuration) live on the number. Changes to them apply from the next call without publishing, and publishing or rolling back the agent never changes them.

## Publish the draft

  * Console

  * API




1

Edit: changes autosave

Every change is written to the draft automatically; the **Saving… / Draft saved** indicator in the top bar shows the current state.

2

Watch the unpublished-changes indicator

When the draft differs from the live version, the **Publish** button becomes active with an unpublished-changes hint next to it. When there is nothing new to publish, the button is disabled. An agent that has never been published always counts as having changes.

3

Publish

Click **Publish**. Any pending edits are saved first, then the draft is snapshotted as the next version. A confirmation shows the new version number, and the agent shows as **Live** in your agents list.

Configuration edits (`PATCH`) go to the draft; a separate `publish` call rolls them out. A `version_title` and `version_description` are optional and make the version history easier to audit:

Update the draft
    
    
    curl --request PATCH "https://api.fish.audio/v1/agent/agents/$AGENT_ID/config" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "prompt": { "system_prompt": "You are a concise support agent for Acme." }
      }'
    

Publish
    
    
    curl --request POST "https://api.fish.audio/v1/agent/agents/$AGENT_ID/publish" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{ "version_title": "Tighten support tone" }'
    

The publish response includes the new `version_number`. If the draft is identical to the live version, no version is created and the response has `created: false`. Each publish that creates a version is recorded in the deployment history.

New sessions use the newly published version from that point on. To hear a change before it goes live, run a [preview call](https://docs.fish.audio/agents/test/preview-calls). Previews always use the draft.

## Version history

List published versions, or fetch the complete configuration snapshot of any one of them, including the version currently serving production:

List versions
    
    
    curl "https://api.fish.audio/v1/agent/agents/$AGENT_ID/versions" \
      --header "Authorization: Bearer $FISH_API_KEY"
    

Get one version's snapshot
    
    
    curl "https://api.fish.audio/v1/agent/agents/$AGENT_ID/versions/3" \
      --header "Authorization: Bearer $FISH_API_KEY"
    

Each version record includes:

Field| Description  
---|---  
`version_number`| Auto-incrementing, unique per agent  
`version_title`| Optional label sent when publishing  
`version_description`| Optional description sent when publishing  
`config_hash`| Fingerprint of the configuration snapshot  
`published_at`| When the version was published  
`is_live`| `true` for the version new sessions run. Exactly one version of an agent is live at a time  
  
The live version is not always the highest `version_number`: after a rollback an older version is live. Check `is_live` to see which version is serving production. Fetching a single version returns the full configuration as it was published. Because `GET .../config` always shows the draft, the snapshot endpoint is how you read back what is actually running in production.

Version snapshots never echo credential secrets. Write-only fields (such as webhook secrets and tool authorization headers) return a `has_secret: true` marker instead of the value, and the custom LLM [`api_key` and `headers`](https://docs.fish.audio/agents/build/custom-llm) read back as `null`, in every version including historical ones.

## Edit a version title and description

The title and description of a published version can be changed at any time, including on the version that is live. Only the labels change: the frozen configuration and its `config_hash` stay as they were.

Change a version's labels
    
    
    curl --request PATCH "https://api.fish.audio/v1/agent/agents/$AGENT_ID/versions/3" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{ "version_title": "Tighter greeting", "version_description": null }'
    

Each field behaves the same way:

  * A string sets the label.
  * An explicit `null` clears it.
  * An omitted field keeps its current value, so `{}` changes nothing.

The response is the updated version record, without the configuration snapshot.

## Roll back the live version

A rollback switches the live version to any published version, older or newer than the current one. It changes only which version is live: no version is created, and your draft keeps its current content, including edits you have not published. New sessions and incoming calls use the target version at once; sessions already in progress keep the version they started on.

Switch the live version to version 1
    
    
    curl --request POST "https://api.fish.audio/v1/agent/agents/$AGENT_ID/versions/1/rollback" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "expected_live_version": 2,
        "reason": "New booking tool returns 404 until the backend ships"
      }'
    

The request body is optional. Every field in it is optional too:

Field| Description  
---|---  
`expected_live_version`| Switch only while this is the live version number; see Switch only if nobody else has  
`reason`| Why the live version is moving (up to 500 characters). It is kept on the deployment record  
  
The response describes the switch:

Field| Description  
---|---  
`version`| The version that is live now, with `is_live: true`. It has no configuration snapshot  
`previous_version_number`| The version that was live before the call  
`changed`| `true` when the live version moved, `false` when the target was already live  
  
Response
    
    
    {
      "version": {
        "version_number": 1,
        "version_title": "Initial release",
        "version_description": null,
        "config_hash": "sha256:4e7a1c9d…",
        "published_at": "2026-11-10T08:15:42.120000Z",
        "is_live": true
      },
      "previous_version_number": 2,
      "changed": true
    }
    

To read the configuration that is now running, fetch it with `GET .../versions/{version_number}`. When the target is already the live version, the call changes nothing and returns `changed: false`. No deployment record is written either. The draft is not touched, so it can differ from the version that is now live. Compare the `config_hash` from [Get Draft Config](https://docs.fish.audio/api-reference/endpoint/agent/get-draft-config) with the live version’s to see whether it does. If the draft still carries the change that caused the problem, fix it before you publish again.

### Switch only if nobody else has

Read the live version from the version list and pass its number as `expected_live_version`. If someone has published or rolled back in the meantime, the call fails with `409` and `reason: "live_changed"`, returns the version that is live now, and writes nothing.

409 live_changed
    
    
    {
      "status": 409,
      "reason": "live_changed",
      "message": "Live version does not match expected_live_version; read the versions again before rolling back",
      "live_version_number": 3
    }
    

### When the target version needs something that is gone

A version is a frozen snapshot, so a rollback runs it exactly as it was published. If that snapshot points at a resource it can no longer use, the call fails with `409` and `reason: "missing_references"`, and the live version stays as it is. `missing` lists what could not be found:

`type`| What is missing  
---|---  
`integration_connection`| An integration connection that was deleted  
`knowledge_source`| A knowledge source that can no longer be found at all  
`knowledge_source_revision`| The pinned revision of a knowledge source that still exists  
  
409 missing_references
    
    
    {
      "status": 409,
      "reason": "missing_references",
      "message": "The version references resources that are no longer available; restore or detach them first",
      "missing": [{ "type": "integration_connection", "id": "<connection id>" }]
    }
    

Restore the resource, or choose another version. Tools do not block a rollback. A version freezes its webhook tools as they were when it was published, so a tool you deleted from the tool library afterwards still runs in that version exactly as published. Only the resources in the table above, the ones the version can no longer use at runtime, make a rollback return `409`. Deleting a knowledge source does not block a rollback either. [Deleting it](https://docs.fish.audio/agents/build/knowledge-base#delete-a-source) only archives it, and a version that pinned it keeps searching the revision it pinned. Only a pinned revision that is gone blocks the rollback. Rolling back from the console’s version history works the same way: it moves the live version without creating a version or changing the draft.

### Publishing after a rollback

Publishing always starts from the draft. After a rollback the draft usually differs from the live version, so the next publish creates a new version with the next number and makes it live. Edit the draft first if it still contains the change you rolled back from. If the draft happens to match the live version, nothing is created and the response has `created: false`.

### Example: switch back, then forward again

Version 2 added a booking tool, but your backend is not ready for it and the tool returns `404` on live calls. Version 1 is fine.

1

Find the live version

List the versions and look for `is_live`. Here it is version 2.

2

Switch back to version 1

Call the rollback endpoint with `expected_live_version: 2` and a `reason` as above. The response has `changed: true`. New calls use version 1. Your draft still has the booking tool, so you can keep working on it.

3

Fix the problem

Fix the backend, or change the configuration in the draft and test it with a [preview call](https://docs.fish.audio/agents/test/preview-calls).

4

Go forward again

If the fix was in the backend, switch to version 2 with the same call, now against version 2. No new version is created.

Switch the live version back to version 2
    
    
    curl --request POST "https://api.fish.audio/v1/agent/agents/$AGENT_ID/versions/2/rollback" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{
        "expected_live_version": 1,
        "reason": "Backend is fixed"
      }'
    

If you fixed it by changing the configuration instead, publish the draft: that creates version 3 and makes it live.

To bring back only part of an old version into the draft, read its snapshot with `GET .../versions/{version_number}` and `PATCH` just those sections into the draft config. That updates the draft without publishing: [preview](https://docs.fish.audio/agents/test/preview-calls) it, then publish. Because snapshots never echo secrets, credential fields keep their current draft values unless you set them again.

## Deployment history

Every change of the live version is recorded: each publish that creates a version, and each rollback that moves the live version. A publish that finds nothing new and a rollback to the version that is already live are not recorded. Read the history to see what was live when, and who or what moved it:

List deployments
    
    
    curl "https://api.fish.audio/v1/agent/agents/$AGENT_ID/deployments?page_size=10" \
      --header "Authorization: Bearer $FISH_API_KEY"
    

Response
    
    
    {
      "deployments": [
        {
          "deployment_id": "5b0c9e2f7a1d4e8b9c3f6a0d2e7b4c19",
          "action": "rollback",
          "version_number": 1,
          "previous_version_number": 2,
          "source": "api",
          "reason": "New booking tool returns 404 until the backend ships",
          "created_at": "2026-11-23T08:12:40.118000Z"
        },
        {
          "deployment_id": "a3d71e0c5b2f4986b1e7c4d90f6a2b53",
          "action": "publish",
          "version_number": 2,
          "previous_version_number": 1,
          "source": "console",
          "reason": null,
          "created_at": "2026-11-22T14:03:11.402000Z"
        }
      ],
      "has_more": true,
      "next_cursor": "<cursor>",
      "total": null
    }
    

The newest change comes first. Each record has:

Field| Description  
---|---  
`deployment_id`| Identifier of this record  
`action`| `publish` when a published draft became a new version and went live, `rollback` when the live version moved to an existing version  
`version_number`| The version that went live  
`previous_version_number`| The version that was live before, or `null` for the agent’s first publish  
`source`| Where the change was made: `console`, `api`, or `unknown` for changes from before deployments were recorded  
`reason`| The `reason` sent with a rollback, or `null`  
`created_at`| When the live version changed  
  
Page through the list with `page_size` (1 to 100, default 30) and either `cursor` (the `next_cursor` of the previous page) or `page` (starting at 1). The two are mutually exclusive and sending both returns `400`. The response also has `has_more`; `total` is included in `page` mode, or when you send `include_total=true`.

## Clone an agent

Cloning creates a new agent from an existing one’s **draft** configuration. In the console, open the agents list and choose **Clone** from the agent’s row menu. Over the API, send a `POST`. The body is optional; send `name` to name the copy:

Clone an agent
    
    
    curl --request POST "https://api.fish.audio/v1/agent/agents/$AGENT_ID/clone" \
      --header "Authorization: Bearer $FISH_API_KEY" \
      --header "Content-Type: application/json" \
      --data '{"name": "Aria (Spanish)"}'
    

The response is the new agent, with status `201`. It keeps the source’s description; only the name differs.

Field| Required| Description  
---|---|---  
`name`| No| The copy’s name, 1 to 120 characters, the same range as when you create an agent  
  
Without a `name`, or with no body or `{}`, the copy is named `<source name> copy`. If the source name is too long to fit, it is cut first so the copy’s name stays within 120 characters and still ends in ` copy`. If that would give exactly the source’s own name (a 120-character name that already ends in ` copy`), the copy ends in ` copy 2` instead, so a copy never has the same name as its source. Any field other than `name`, or a `name` outside 1 to 120 characters, returns `422` and creates nothing. Rename the copy later with [Update Agent](https://docs.fish.audio/api-reference/endpoint/agent/update-agent).

Copied| Not copied  
---|---  
The draft configuration, including credentials such as webhook secrets and the custom LLM key| Published versions and deployment history  
Attached tools and integration connections| Agent-private knowledge sources  
Workspace knowledge sources| Phone numbers bound to the source agent  
The data retention setting| Agent tests  
| Public access, allowed origins, and session overrides (they start at their defaults)  
  
The clone is created in the same workspace as the source, so the workspace-level tools, knowledge sources, and connections it references stay valid. An archived agent cannot be cloned and returns `404`. The new agent is unpublished: its `publication_state` is `draft`, and it cannot take production sessions until you publish it. Use clones to template a base configuration across many agents, or to experiment without risking an agent that is already live.

## Going further

## Agent configuration

Everything that lives in the draft: prompt, voice, conversation settings.

## Preview calls

Talk to the draft before it ships.

## Agent tests

Run regression tests against the draft, then publish with confidence.

## Integration overview

Connect published agents to your product via SDK and API.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/deploy/versions-publishing.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/deploy/versions-publishing)

[Overview](https://docs.fish.audio/agents/deploy/overview)[Public Agents](https://docs.fish.audio/agents/deploy/public-agents)
