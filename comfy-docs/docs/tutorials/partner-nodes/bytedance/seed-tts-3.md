---
url: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-tts-3/
title: ByteDance Seed TTS 3.0 in ComfyUI: Text to Speech - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-12T00:16:23.483986+00:00
---

# ByteDance Seed TTS 3.0 in ComfyUI: Text to Speech - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-tts-3/

## On this page

Back to top

  * Text to speech
  * What to know



ByteDance

# ByteDance Seed TTS 3.0 in ComfyUI: Text to Speech

Copy pageCopy page

Turn a script into finished voice with Seed TTS 3.0 in ComfyUI: 538 voices, 119 languages, inline audio tags, and SRT subtitles from one node.

Copy pageCopy page

Seed TTS 3.0 turns a script into finished voice. Every one of its 538 voices can speak any of the 119 supported languages and dialects: `language` sets the accent, it does not translate the text. Audio tags direct the delivery: an emotion or delivery tag such as `[excited]` or `[whispering]` shapes the words that follow it, while a vocal tag such as `[laughs]` or `[sighs]` inserts the sound where it stands. Anything in square brackets is never spoken, and tags stay in English whatever language the script is in.

To use the Partner Nodes, you need to ensure that you are logged in properly and using a permitted network environment. Please refer to the [Partner Nodes Overview](https://docs.comfy.org/tutorials/partner-nodes/overview) section of the documentation to understand the specific requirements for using the Partner Nodes.

  * Local users

  * Cloud users




Make sure your ComfyUI is updated.

  * [Download ComfyUI](https://www.comfy.org/download)
  * [Update Guide](https://docs.comfy.org/installation/update_comfyui)

Workflows in this guide can be found in the [Workflow Templates](https://docs.comfy.org/interface/features/template). If you can’t find them in the template, your ComfyUI may be outdated.If nodes are missing when loading a workflow, possible reasons:

  1. You are not using the latest ComfyUI version (Nightly version)
  2. Some nodes failed to import at startup



  * [Cloud](https://cloud.comfy.org) will update after ComfyUI stable release.

So, if you find any core node missing in this document, it might be because the new core nodes have not yet been released in the latest stable version. Please wait for the next stable release.

## Text to speech

Write the script into **ByteDance Seed TTS 3.0** and run the workflow. The run saves the MP3 and the subtitles; the template writes the SRT through `SaveText` into a `.txt` file, so rename it to `.srt` before a player or editor will treat it as subtitles. ![Seed TTS 3.0 text to speech workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed TTS 3.0: Text to Speech” in Template Library

## What to know

  * Up to 10,000 characters per run. Split longer scripts into parts.
  * `markdown_filter` is on by default, so `#` and `**` are stripped instead of read out loud.
  * `subtitles` stays empty for languages without timing support. A long text also comes back without subtitles when the untimed tail runs past five seconds.
  * The full list of 82 tags is in [ByteDance’s Seed TTS 3.0 guide](https://docs.byteplus.com/en/docs/byteplusvoice/seed-tts-3).



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bytedance/seed-tts-3.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bytedance/seed-tts-3)

[Prompt Guide](https://docs.comfy.org/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1.5](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-audio-1-5)
