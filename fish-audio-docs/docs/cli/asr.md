---
url: https://docs.fish.audio/cli/asr/
title: Transcribe audio - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:26.461259+00:00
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

[Sign in or set a team key](https://docs.fish.audio/cli/authentication) with `stt:write`. Each file request or live session uses API credit. Add `--use-api-key` to select the environment key explicitly. Use `fa asr models` to see file and live engines. For new work, skip engines marked `Deprecated` in the `STATUS` column. Omit `--model` to use the default for your mode. In scripts, select an entry from `items[]` with `supported_by_cli: true` and `deprecated: false`. Match `mode` to `file` for batch requests or `live` for `--live`. Pass the entry’s `id` to `--model`.
    
    
    fa asr models --json
    fa models get transcribe-stream-2
    

## Transcribe a file

Files default to `transcribe-2-pro`. If a script still specifies `--model transcribe-1`, Fish processes and bills the request as `transcribe-2-pro`. You can omit `--model` or set it to `transcribe-2-pro`. Check the [migration guide](https://docs.fish.audio/developer-guide/models-pricing/migrate-from-transcribe-1) for changes to speaker labels and timestamps. Use a recording such as `hello.mp3` from the [quickstart](https://docs.fish.audio/cli/quickstart). Batch transcription returns the complete result in one response.
    
    
    fa asr hello.mp3 --timestamps --language en --json
    

Read `text` for the transcript and `segments` for timings in **seconds**. Use `--diarize true` for speaker turns on supported models.

## Follow a live transcript

Use `fa api show GET /v1/asr/realtime --schema` to inspect the WebSocket handshake offline. Start a stream with one of these inputs.

Microphone

Recording at playback speed
    
    
    fa asr --mic --language en
    
    
    
    fa asr --live hello.mp3 --jsonl
    

The default live model, `transcribe-stream-2`, keeps filler words and false starts. Use `--verbatim false` to omit them. Add `--diarize true` for standard speaker labels.
    
    
    fa asr --live hello.mp3 --verbatim false --diarize true --jsonl
    

For [Pro speaker separation](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#diarization-mode), add `--diarization-mode pro` to the command above. This adds **USD 0.06 per session hour** , billed by the second from activation until the session ends. Omit `--verbatim` and `--diarization-mode` on `transcribe-stream-1`. For microphone input, grant your terminal access. On Linux, install `arecord` from `alsa-utils`. Press Ctrl-C once to collect the final turn. A recording ends automatically. For live `--jsonl`, parse stdout one line at a time. Replace a `draft` for the same `turn_index`. Append only `committed` text. Require `session_done` and exit code `0` before treating the transcript as complete. For example, these lines show the relevant fields after `session_started`.
    
    
    {"type":"draft","turn_index":0,"text":"Good"}
    {"type":"committed","turn_index":0,"audio_start_ms":0,"audio_end_ms":850,"text":"Good morning."}
    {"type":"session_done","stats":{"turns":1}}
    

Use `--json` instead for one final result with `text`, `turns`, and `duration_ms`. Live timings are in **milliseconds**. Reconnecting starts a new billable session.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/asr.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/asr)

[Text to speech](https://docs.fish.audio/cli/tts)[Voices](https://docs.fish.audio/cli/voices)
