---
url: https://docs.fish.audio/cli/agents/
title: Manage Voice Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-16T03:02:50.351198+00:00
---

# Manage Voice Agents - Fish Audio

> Source: https://docs.fish.audio/cli/agents/

## On this page

Back to top

  * Select an agent
  * Review and push the draft
  * Test and publish
  * Roll back a live agent
  * Calls and recordings



Voice Agents

# Manage Voice Agents

Copy pageCopy page

Pull a draft into Git, review changes, run attached tests, and publish or roll back an agent.

Copy pageCopy page

[Sign in](https://docs.fish.audio/cli/authentication) to the agent’s team. The examples use Bash and `jq`. For automation, add `--use-api-key` to each `fa agent` command. You can [create an agent in the console](https://docs.fish.audio/agents/quickstart) or pipe a JSON body into the CLI.

## Select an agent

Run `fa agent list --json` and choose an `agents[].agent_id`. Set `agent_id` to that value, or create a new draft in a fresh directory.

Existing agent

New draft
    
    
    agent_id="REPLACE_WITH_AGENT_ID"
    fa agent get "$agent_id" --json
    
    
    
    echo '{"name":"Receptionist"}' | fa agent create --body - --json > created.json &&
      agent_id=$(jq -er '.agent_id' created.json)
    

## Review and push the draft
    
    
    fa agent pull "$agent_id" --dir receptionist
    

Edit `config.prompt.first_message` in `receptionist/agent.json`. The file also includes tools and tests. Review sensitive content before committing it. For a write-only secret, use `{"$env":"WEBHOOK_SECRET"}` and inject `WEBHOOK_SECRET` into the environment of `fa agent push` through your secret manager. `agent.json` uses a strict eight-key top-level structure (`agent_id`, `team_id`, `revision`, `config`, `tools`, `tests`, `test_ids`, `references`):
    
    
    {
      "agent_id": "...",
      "team_id": "...",
      "revision": "...",
      "config": {},
      "tools": {},
      "tests": {},
      "test_ids": [],
      "references": {}
    }
    

  * Keep existing object keys intact; clear fields with `null`, `""`, `{}`, or `[]` instead of deleting keys, and add no unknown top-level properties.
  * Declare a new inline tool or test under `tools` or `tests` with a `"new:ALIAS"` key and reference `"new:ALIAS"` in `config.tools.tool_ids` or `test_ids`.
  * Pass `--force` to `fa agent pull` to overwrite local edits you have not pushed, and `--exit-code` to `fa agent diff` in scripts (`0` when clean, `1` when different).
  * To delete an agent non-interactively, pass `--confirm-name "EXACT_NAME"` to `fa agent delete`.


    
    
    fa agent diff --dir receptionist
    

Check which agents share the changed tools or tests. Only pass `--update-shared` if you intend to change every listed agent. If the remote draft changed, pull into a second directory and reconcile the edits.
    
    
    fa agent push --dir receptionist
    

Push refreshes the local file. The live version stays unchanged until you publish. Shared resource edits can affect other agents.

## Test and publish

[Attach at least one test](https://docs.fish.audio/agents/test/agent-tests) to your draft. After a successful push, run the tests. The report may contain conversations, so save it in a private directory.
    
    
    report_dir=$(mktemp -d) &&
      fa agent check "$agent_id" --json > "$report_dir/report.json"
    

Inspect `batch.runs` in `$report_dir/report.json`. **Publishing changes the live agent.** After a successful check, run this in the same shell to publish the tested configuration.
    
    
    jq -e --arg id "$agent_id" '
      select(.passed == true and .batch.agent_id == $id)
      | .publish_body
      | select(.expected_config_hash | strings | length > 0)
    ' \
      "${report_dir:?Run the check first}/report.json" > "$report_dir/publish.json" &&
      fa agent publish "$agent_id" --body "$report_dir/publish.json" --json
    

If the server returns HTTP 409, review the new draft and test it again. For automated checks, see [CI](https://docs.fish.audio/cli/ci).

## Roll back a live agent

Inspect `fa agent list-agent-versions "$agent_id" --json`. Find the row where `is_live` is true. If version 3 is live and you want to restore version 2, run the following after confirming both numbers.
    
    
    echo '{"expected_live_version":3}' | fa agent rollback "$agent_id" 2 --body - --json
    

## Calls and recordings

Use `fa agent phone search --country-code US` to check inventory and `fa agent phone list` to see your numbers. Buying a number starts a recurring rental. To call a consenting recipient, use a published agent and an owned number. Check `fa agent call start --help` before dialing. Without a terminal, pass `--yes` to `phone buy`, `phone release`, `call start`, or `call end`.
    
    
    fa agent call list --agent-id "$agent_id"
    fa agent call recording SESSION_ID --track agent -o agent.ogg
    

Replace `SESSION_ID` with the session ID. Download only a ready track and keep recordings private.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/agents.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/agents)

[Voices](https://docs.fish.audio/cli/voices)[CI and automation](https://docs.fish.audio/cli/ci)
