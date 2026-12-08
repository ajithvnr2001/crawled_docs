---
url: https://docs.comfy.org/built-in-nodes/FishAudioSpeechToText/
title: Fish Audio Speech to Text - ComfyUI Built-in Node Documentation - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:10.829648+00:00
---

# Fish Audio Speech to Text - ComfyUI Built-in Node Documentation - ComfyUI

> Source: https://docs.comfy.org/built-in-nodes/FishAudioSpeechToText/

Fish Audio

# Fish Audio Speech to Text - ComfyUI Built-in Node Documentation

Copy pageCopy page

This node transcribes audio into text using the Fish Audio speech-to-text service.

Copy pageCopy page

This node transcribes audio into text using the Fish Audio speech-to-text service. It automatically detects the language of the audio and can optionally return word-level timestamped segments as JSON.

## Inputs

Parameter| Description| Data Type| Required| Range  
---|---|---|---|---  
`audio`| Audio to transcribe.| AUDIO| Yes| —  
`language`| ISO 639-1 language hint (e.g. ‘en’, ‘zh’). The language is auto-detected regardless. Default: "" (empty string).| STRING| No| Any ISO 639-1 language code, e.g. `en`, `zh`; empty string for auto-detection  
`precise_timestamps`| Return word-level timestamped segments. Default: false.| BOOLEAN| No| true or false  
`model`| Model to use for speech-to-text. (default: “transcribe-2-pro”)| COMBO| No| `"transcribe-2-pro"`  
`"transcribe-1-pro"`  
  
Note: The `language` parameter is only a hint — the language is always auto-detected from the audio. When `precise_timestamps` is false (the default), word-level timestamps are not returned; when true, the output segments include word-level timestamps. The `model` widget defaults to `"transcribe-2-pro"`; an API prompt that omits `model` falls back to `"transcribe-1-pro"`.

## Outputs

Output Name| Description| Data Type  
---|---|---  
`text`| The transcribed text.| STRING  
`language_code`| The ISO 639-1 language code detected for the audio.| STRING  
`segments_json`| JSON string containing the transcription segments. Includes word-level timestamps when `precise_timestamps` is enabled.| STRING  
  
> This documentation was AI-generated. If you find any errors or have suggestions for improvement, please feel free to contribute! [Edit on GitHub](https://github.com/Comfy-Org/embedded-docs/blob/main/comfyui_embedded_docs/docs/FishAudioSpeechToText/en.md)

* * *

**Source fingerprint (SHA-256):** `669372ff29eff2f1a5237c8d9d77aa68fc46bd8abb81ca74c5d83ae42d6da52d`

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/built-in-nodes/FishAudioSpeechToText.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/built-in-nodes/FishAudioSpeechToText)

[Fish Audio Instant Voice Clone](https://docs.comfy.org/built-in-nodes/FishAudioInstantVoiceClone)[Fish Audio Text to Speech](https://docs.comfy.org/built-in-nodes/FishAudioTextToSpeech)
