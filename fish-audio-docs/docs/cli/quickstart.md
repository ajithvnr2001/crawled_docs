---
url: https://docs.fish.audio/cli/quickstart/
title: Fish Audio CLI - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-19T13:26:31.118518+00:00
---

# Fish Audio CLI - Fish Audio

> Source: https://docs.fish.audio/cli/quickstart/

## On this page

Back to top

  * Install
  * Save your first MP3
  * Choose your next task



Get Started

# Fish Audio CLI

Copy pageCopy page

Install fa, select a team, and save your first MP3 from a terminal or a CI runner.

Copy pageCopy page

Use `fa` or `fishaudio` to generate speech, transcribe recordings, and manage Voice Agents. Both names run the same program.

## Install

Use the installer for the latest stable release. Alternatively, use [Homebrew](https://docs.fish.audio/cli/installation#homebrew) on macOS or Linux, or [APT](https://docs.fish.audio/cli/installation#apt) on Debian or Ubuntu.

macOS or Linux (script)

Homebrew

Windows x64
    
    
    curl -fsSL https://fish.audio/install.sh | sh
    export PATH="$HOME/.local/bin:$PATH"
    
    
    
    brew install fishaudio/tap/fishaudio
    
    
    
    & ([scriptblock]::Create((irm https://fish.audio/install.ps1)))
    

Open a new terminal on Windows. Run `fa --version` to check the installation. See [installation and updates](https://docs.fish.audio/cli/installation) for system requirements and upgrade instructions.

## Save your first MP3

Choose **one** path. Synthesis charges the selected team’s API credit. The CLI refuses to overwrite an existing MP3 (exit `2`).

  * Personal terminal

  * Scripts and coding agents




Sign in through your browser and confirm the team before generating speech.
    
    
    fa auth login
    fa team current
    

Once you’ve confirmed the team, generate the MP3.
    
    
    fa tts "A small wave reached the shore." --model s3-pro -o hello.mp3
    

Replay the file with `fa play hello.mp3`. Local playback is free and works offline. If you hear nothing, [check your audio output](https://docs.fish.audio/cli/troubleshooting#check-local-audio).

Inject [`FISH_API_KEY`](https://docs.fish.audio/cli/authentication) with `tts:write` through your secret manager. Check `team_id` and `effective_scopes` before spending credit.
    
    
    fa auth key-info --use-api-key --json
    

If the key belongs to the intended team and allows synthesis, run the following.
    
    
    fa tts "A small wave reached the shore." --model s3-pro --use-api-key -o hello.mp3 --json
    

Check for exit code `0`. The MP3 is in the current directory. Standard output contains the JSON receipt. To give a coding assistant the CLI workflow and automation rules, run `npx skills add https://docs.fish.audio --skill fish-audio-cli`.

## Choose your next task

  * [Choose a speaker or stream text](https://docs.fish.audio/cli/tts), [compare two recordings](https://docs.fish.audio/cli/tts#compare-two-recordings-offline), or [save a private voice](https://docs.fish.audio/cli/voices).
  * [Transcribe a file or microphone](https://docs.fish.audio/cli/asr).
  * [Edit a Voice Agent](https://docs.fish.audio/cli/agents) or [test its draft in CI](https://docs.fish.audio/cli/ci).
  * [Find a command](https://docs.fish.audio/cli/reference) or [handle a failed request](https://docs.fish.audio/cli/troubleshooting).



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/quickstart.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/quickstart)

[Installation](https://docs.fish.audio/cli/installation)
