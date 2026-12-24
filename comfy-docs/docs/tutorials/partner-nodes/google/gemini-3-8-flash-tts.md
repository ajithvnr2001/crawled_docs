---
url: https://docs.comfy.org/tutorials/partner-nodes/google/gemini-3-8-flash-tts/
title: Gemini 3.8 Flash TTS in ComfyUI: Text to Speech and Two-Speaker Dialog - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.622810+00:00
---

# Gemini 3.8 Flash TTS in ComfyUI: Text to Speech and Two-Speaker Dialog - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/google/gemini-3-8-flash-tts/

## On this page

Back to top

  * What Gemini 3.8 Flash TTS is good at
  * Google Gemini Text to Speech
  * Google Gemini Text to Dialog
  * Get started
  * Related pages



Google

# Gemini 3.8 Flash TTS in ComfyUI: Text to Speech and Two-Speaker Dialog

Copy pageCopy page

Turn scripts into audio with Gemini 3.8 Flash in ComfyUI: voices grouped by native accent, style directions, inline sound tags and a two-speaker dialog node.

Copy pageCopy page

**Gemini 3.8 Flash TTS** turns a written script into speech. Two partner nodes cover it: `Google Gemini Text to Speech` reads one script with one voice, and `Google Gemini Text to Dialog` splits a two-person script into turns and mixes both voices into a single track. Both are cloud API nodes: they need a Comfy account with credits and download no model files.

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

## What Gemini 3.8 Flash TTS is good at

  * **Voices grouped by native accent** : the `language` dropdown bundles voices by language and accent, and `voice` picks one inside it. Any voice can read other languages, it keeps its accent
  * **Delivery in its own field** : put direction in `style` (for example `warm and calm` or `whispering`); a direction written inside `text` is read aloud as part of the sentence
  * **Sound tags are performed** : `<laugh>`, `<sigh>` and `<short pause>` become audio instead of words
  * **Two models in one dropdown** : `gemini-3.8-flash-tts` for fidelity and `gemini-3.8-flash-lite-tts` for speed and lower cost, at the price of dropping the end of long Chinese or Japanese text and misreading long lists of numbers
  * **Dialog in a single pass** : the dialog node gives each speaker their own name, voice and style, then mixes the turns into one file
  * **Long scripts** : up to 5,000 characters per run



## Google Gemini Text to Speech

The template ships a short welcome script read by the `Kore (female, firm)` voice of `English (US)`. Replace the text and the audio is written to `output/audio/` by `Save Audio (Advanced)`. ![Gemini 3.8 Flash text to speech workflow in ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_speech.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Gemini 3.8 Flash: Text to Speech” in Template Library

**Writing the script** Write it the way an actor would speak it: short sentences, punctuation where the pauses go, a dash to cut a line short. Keep one idea per paragraph, since prosody resets at blank lines, and spell out numbers and abbreviations that have to be read a certain way. **What to know**

  * **Text length** : `text` is spoken word for word, up to 5,000 characters
  * **Seed** : `seed` only decides whether the node runs again, the same seed is not the same take
  * **Output format** : `Save Audio (Advanced)` writes mp3 at V0. Switch `format` to wav or flac to keep the untouched file
  * **Billing** : charged per minute of generated audio, see [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing)



## Google Gemini Text to Dialog

The template holds a two-line exchange between `Speaker 1` and `Speaker 2`, each with their own voice. Both speakers are rendered in order and mixed into one track. ![Gemini 3.8 Flash text to dialog workflow in ComfyUI](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_gemini_38_flash_text_to_dialog.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Gemini 3.8 Flash: Text to Dialog” in Template Library

**Writing the turns**

  * One line per turn, written `Name: line`, and the names must match `speaker_1_name` and `speaker_2_name`
  * `Name (whispering): line` gives that single line its own delivery, while `speaker_1_style` and `speaker_2_style` set the default for everything the speaker says
  * A line without a name continues the turn above it, so a paragraph can sit under one speaker
  * `speaker_1_language` and `speaker_2_language` are independent, so the two speakers can speak different languages in the same dialog

**What to know**

  * **Text length** : the whole script is capped at 5,000 characters
  * **Model** : the same `gemini-3.8-flash-tts` and `gemini-3.8-flash-lite-tts` choice as the speech node
  * **Output format** : mp3 at V0 by default, change `format` to wav or flac for the untouched file
  * **Billing** : both nodes bill the same per-minute rate for the same model



## Get started

  1. Update ComfyUI to 0.47.3 or later, which ships both Gemini TTS nodes
  2. Open Template Library and search for `Gemini 3.8 Flash`, or download the JSON from the cards above
  3. Pick the model, then the language and voice (or the two speaker voices on the dialog node)
  4. Write the script or the turns, then click **Queue**



## Related pages

  * [Google Gemini](https://docs.comfy.org/tutorials/partner-nodes/google/gemini) covers the text and multimodal Gemini node
  * [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) lists the per-minute rate for both Gemini TTS models
  * [Nano Banana 3](https://docs.comfy.org/tutorials/partner-nodes/google/nano-banana-3) covers the Gemini image models



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/google/gemini-3-8-flash-tts.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/google/gemini-3-8-flash-tts)

[Prompt Guide](https://docs.comfy.org/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed TTS 3.0](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-tts-3)
