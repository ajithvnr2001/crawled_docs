---
url: https://docs.fish.audio/cli/voices/
title: Find, design, and clone voices - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:37:05.776978+00:00
---

# Find, design, and clone voices - Fish Audio

> Source: https://docs.fish.audio/cli/voices/

## On this page

Back to top

  * Find a public voice
  * Design a private voice
  * Clone from a recording
  * Choose between fa voice and fa model



Audio

# Find, design, and clone voices

Copy pageCopy page

Choose a public speaker or create a private voice from a description or recording, then use its ID with TTS.

Copy pageCopy page

For automation, add `--use-api-key` to each authenticated command. A scoped key needs `models:read` for workspace lookup, `voice_design:write` for design, `models:write` for saving or cloning, and `tts:write` for synthesis.

## Find a public voice

Public lookup works without signing in. Copy an `items[].id` from the results. If `has_more` is true, use `--page 2` for the next page.
    
    
    fa voice list --query narration --language en --page-size 5 --json
    

Repeat `--source` to match any selected source. Choose `pvc` (professional clone), `licensed`, `voice_design` (designed from text), or `normal` (other voices). Use `--sort-by created_at` to page beyond the top 200 ranked matches.
    
    
    fa voice list --source pvc --source licensed --sort-by created_at --page-size 5 --json
    

`--mine` ignores the public source filter. For your team’s voices, [sign in](https://docs.fish.audio/cli/authentication) and run `fa voice list --mine --json`. Use `--workspace ID` to select another workspace.

## Design a private voice

You need API credit and permission to create workspace voices. Run these steps in a fresh directory. Keep the JSON receipts private. The design receipt contains the prompt.

  1. Generate a local sample. This step spends credit and saves a WAV. You can listen with `fa play candidate.wav`.
         
         fa voice design "A calm adult narrator" --language en -o candidate.wav --json > design.json
         

  2. To keep the voice in your workspace, leave the original WAV in place and import its signed receipt.
         
         fa voice create --from-design design.json --title "Morning narrator" --json > voice.json
         

  3. Replace `VOICE_ID` with the `id` from **voice.json**. Synthesize a different line.
         
         fa tts "The market opens at nine." --voice VOICE_ID -o market.mp3
         


For multiple samples, add `--count 3` to design and `--candidate 2` to create to save the second candidate. The prompt becomes the description unless you override it with `--description`.

## Clone from a recording

Use a recording you have permission to clone. Supply its exact transcript or omit `--text` for automatic transcription.
    
    
    fa voice create --audio sample.wav --text "The exact words in the sample." --title "Studio voice" --json
    

Use the returned `id` with `fa tts --voice`. If creation is interrupted, check `fa voice list --mine --query "Studio voice"` before creating another voice.

## Choose between `fa voice` and `fa model`

Both commands return 32-character hex IDs that work interchangeably with `fa tts --voice`:

  * **`fa voice`** manages workspace voices (`--mine`, `--workspace ID`), imports signed Voice Design receipts (`--from-design`), and searches public voices.
  * **`fa model`** calls `/model` CRUD directly when you need training readiness polling (`--wait` and `--timeout`), link-shared visibility (`--visibility unlist`), or tag replacement (`--tag` and `--clear-tags`).


    
    
    fa model create --title "Narrator" --audio sample.wav --text "The exact words in the sample." --wait --json
    fa model update VOICE_ID --visibility unlist --tag narration --json
    

In non-interactive scripts, pass `--yes` to `fa voice delete` or `fa model delete`.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/voices.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/voices)

[Speech to text](https://docs.fish.audio/cli/asr)[Drafts and releases](https://docs.fish.audio/cli/agents)
