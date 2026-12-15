---
url: https://docs.fish.audio/cli/authentication/
title: Authentication and teams - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:55:06.428787+00:00
---

# Authentication and teams - Fish Audio

> Source: https://docs.fish.audio/cli/authentication/

## On this page

Back to top

  * Sign in on your computer
  * Use a team API key
  * Protect your session



Get Started

# Authentication and teams

Copy pageCopy page

Check which team pays for a request and choose between browser sign-in and a scoped API key.

Copy pageCopy page

## Sign in on your computer

Run `fa auth login` and choose a team in your browser. The CLI saves an OAuth session and, if your role permits, a device key for that team. For balance checks without generation access, use `fa auth login --read-only`.
    
    
    fa auth status
    fa team current
    fa billing balance
    

Use `fa team switch` to select a different team in the browser. To inspect the device key, run `fa auth key-info --device --json`.

## Use a team API key

[Create a scoped key](https://docs.fish.audio/developer-guide/getting-started/api-key) in the intended team. Have your secret manager set `FISH_API_KEY` in the process environment. Keep the value out of prompts, shell history, and source files.
    
    
    fa auth key-info --use-api-key --json
    

Read `team_id` and `effective_scopes`. `key-info` defaults to the environment key. Most other commands prefer a saved browser session. Pass `--use-api-key` on each supported command to select the environment key explicitly, even on a shared runner.

Task| Scopes for a scoped key  
---|---  
Synthesize speech| `tts:write`  
Transcribe audio| `stt:write`  
Design a voice| `voice_design:write`  
Read or change workspace voices| `models:read` or `models:write`, respectively  
Run and poll Voice Agent tests| `agents:write` and `agents:read`  
Check API credit| `billing:read`  
  
For other endpoints, check `cli.api_key_permission` in [the offline API catalog](https://docs.fish.audio/cli/reference).

## Protect your session

On macOS and Linux, `~/.fishaudio/auth.json` stores credentials in plain text with owner-only permissions. Windows encrypts `~/.fishaudio/auth.bin` for your user account. For isolation, set `FISHAUDIO_CONFIG_DIR` to a new private directory. Never commit the directory or cache it in CI. Run `fa auth logout` to revoke the device grant and clear the saved session. It leaves `FISH_API_KEY` unchanged. Business requests include the CLI version, operating system, and CPU architecture in the `User-Agent` header. The CLI sends no separate usage events or local command history.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/authentication.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/authentication)

[Installation](https://docs.fish.audio/cli/installation)[Text to speech](https://docs.fish.audio/cli/tts)
