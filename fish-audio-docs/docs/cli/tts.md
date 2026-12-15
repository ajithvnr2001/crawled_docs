---
url: https://docs.fish.audio/cli/tts/
title: Generate and play speech - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:55:06.842177+00:00
---

# Generate and play speech - Fish Audio

> Source: https://docs.fish.audio/cli/tts/

## On this page

Back to top

  * Choose a model and a voice
  * Choose the output
  * Stream text as it becomes available



Audio

# Generate and play speech

Copy pageCopy page

Pick a voice, save audio or subtitles, and stream text to Fish Audio over WebSocket.

Copy pageCopy page

[Sign in or set a team key](https://docs.fish.audio/cli/authentication) with `tts:write`. Each synthesis uses API credit. Add `--use-api-key` to select the environment key explicitly.

## Choose a model and a voice

`--model` selects the synthesis engine (default `s3-pro`). `--voice` selects the speaker. Omit it to use the service default.
    
    
    fa tts models
    fa voice list --language en --page-size 5 --json
    

Pick a speaker ID from `items[].id` and replace `VOICE_ID` below. With no output path the CLI plays the audio as it arrives and keeps no file.
    
    
    fa tts "The next train leaves at noon." --model s3-pro --voice VOICE_ID
    

## Choose the output

Goal| Option  
---|---  
Save without a speaker| `-o announcement.mp3`  
Play and save with one request| `--play -o announcement.mp3`  
Send audio bytes to another process| `-o -` without `--json`  
Write a receipt to stdout| `-o announcement.mp3 --json`  
  
The CLI refuses to overwrite existing audio or subtitle files. To generate an MP3 and matching subtitles, put your text in a UTF-8 file named `script.txt`.
    
    
    fa tts --file script.txt -o narration.mp3 --srt narration.srt --json
    

For word timings use `--timestamps --json` and read `timing.segments` in seconds. Run `fa play narration.mp3` to listen again offline.

## Stream text as it becomes available

Use `--websocket` when you have only part of the text. In a terminal, press Return after each phrase. Finish with Ctrl-D on macOS or Linux, or Ctrl-Z then Return on Windows.
    
    
    fa tts --websocket --stdin --play -o live.mp3
    

For a headless pipeline, omit `--play` and send a newline after each phrase. For word timings with streamed input, use `--live`. The JSON receipt contains `timing.segments` in seconds.
    
    
    printf 'First phrase.\nSecond phrase.\n' | fa tts --live --stdin -o timed.mp3 --json
    

For two-way audio, see [Duplex](https://docs.fish.audio/features/duplex-api) and `fa duplex converse --help`.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/cli/tts.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cli/tts)

[Authentication and teams](https://docs.fish.audio/cli/authentication)[Speech to text](https://docs.fish.audio/cli/asr)
