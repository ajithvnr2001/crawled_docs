---
url: https://docs.fish.audio/cli/asr/
title: Transcribe audio - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-20T13:37:06.049120+00:00
---

# Transcribe audio - Fish Audio

> Source: https://docs.fish.audio/cli/asr/

## On this page

Back to top

  * Transcribe a file
  * Follow a live transcript



Audio

# Transcribe audio

Copy pageCopy page

Transcribe a recording, capture a microphone, and consume live transcript events without duplicating words.

Copy pageCopy page

[Sign in or set a team key](https://docs.fish.audio/cli/authentication) with `stt:write`. Each file request or live session uses API credit. Add `--use-api-key` to select the environment key explicitly.

## Transcribe a file

Use a recording such as `hello.mp3` from the [quickstart](https://docs.fish.audio/cli/quickstart). Batch transcription returns the complete result in one response.
    
    
    fa asr hello.mp3 --timestamps --language en --json
    

Read `text` for the transcript and `segments` for timings in **seconds**. Use `--diarize true` for speaker turns on supported models. Run `fa asr models` to browse recognition engines.

## Follow a live transcript

Use `fa api show GET /v1/asr/realtime --schema` to inspect the WebSocket handshake offline. Start a stream with one of these inputs.

Microphone

Recording at playback speed
    
    
    fa asr --mic --language en
    
    
    
    fa asr --live hello.mp3 --jsonl
    

For microphone input, grant your terminal access. On Linux, install `arecord` from `alsa-utils`. Press Ctrl-C once to collect the final turn. A recording ends automatically. For live `--jsonl`, parse stdout one line at a time. Replace a `draft` for the same `turn_index`. Append only `committed` text. Require `session_done` and exit code `0` before treating the transcript as complete. For example, these lines show the relevant fields after `session_started`.
    
    
    {"type":"draft","turn_index":0,"text":"Good"}
    {"type":"committed","turn_index":0,"audio_start_ms":0,"audio_end_ms":850,"text":"Good morning."}
    {"type":"session_done","stats":{"turns":1}}
    

Use `--json` instead for one final result with `text`, `turns`, and `duration_ms`. Live timings are in **milliseconds**. Reconnecting starts a new billable session.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/asr.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/asr)

[Text to speech](https://docs.fish.audio/cli/tts)[Voices](https://docs.fish.audio/cli/voices)
