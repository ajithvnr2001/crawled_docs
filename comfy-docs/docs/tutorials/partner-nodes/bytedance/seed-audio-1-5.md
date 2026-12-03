---
url: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-audio-1-5/
title: ByteDance Seed Audio 1.5 in ComfyUI: Speech, Dubbing, and Stems - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:46.251866+00:00
---

# ByteDance Seed Audio 1.5 in ComfyUI: Speech, Dubbing, and Stems - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-audio-1-5/

## On this page

Back to top

  * Prompt format
  * Text to Audio
  * Text + Audio to Audio
  * Video Dubbing
  * Video Translation
  * Stem Separation
  * What to know



ByteDance

# ByteDance Seed Audio 1.5 in ComfyUI: Speech, Dubbing, and Stems

Copy pageCopy page

Generate scenes with speech, music and effects, clone voices, dub or translate video, and split a mix into stems with Seed Audio 1.5 in ComfyUI.

Copy pageCopy page

Seed Audio 1.5 turns a written scene into finished audio: speech, ambience, effects and music in one pass. The same model also clones voices, replaces or translates the dialogue in a video, and splits a mix into vocals, effects and music. A run lasts up to 360 seconds, prompts hold up to 10,000 characters, and speech covers 33 languages.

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

## Prompt format

Every line that should be spoken goes inside double quotes. Text outside the quotes is direction, not speech. Name the voice and the delivery outside the quotes, and describe the bed by what is audible, for example `[Music: sparse upright piano, low dynamic, fades at the end]`.

## Text to Audio

Write the scene and the node returns the mix on the audio output plus an SRT on `subtitles`. The template uses a preset voice; switch `reference_mode` to `voice clips` to clone up to six clips, or to `character image` to let a portrait choose the voice. ![Seed Audio 1.5: Text to Audio workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed Audio 1.5: Text to Audio” in Template Library

## Text + Audio to Audio

Clone voices from short clips and perform a new scene with them. Bind each voice once by socket (`@Audio1 says`, `@Audio2 replies`); the first 30 seconds of each clip are used, up to six clips. ![Seed Audio 1.5: Text + Audio to Audio workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed Audio 1.5: Text + Audio to Audio” in Template Library

**Input materials**

## seed_audio_1_5_voice_ref_woman.mp3

Load into the `@Audio1` voice input

## seed_audio_1_5_voice_ref_man.mp3

Load into the `@Audio2` voice input

## Video Dubbing

Replace what is said in a clip while its ambience, effects and music stay in place. Clips run from 4 seconds to 6 minutes; anything above 1920x1080 is scaled down. The mouth is not re-animated, so this is a soundtrack replacement, not lip sync. `pitch_rate` shifts the finished voice in semitones. ![Seed Audio 1.5: Video Dubbing workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed Audio 1.5: Video Dubbing” in Template Library

**Input material**

## seed_audio_1_5_dubbing_input.mp4

Load into the `LoadVideo` node. A 5-second talking-head clip

## Video Translation

Translate the speech in a clip into another language and re-perform it in the speaker’s own voice, while the music, effects and timing stay untouched. `target_language` picks one of 30 languages. `translation` set to `auto` translates for you, `glossary` pins names, and `custom subtitles` takes your own SRT. The mouth still follows the source language, so add a lip-sync node when the face has to match. ![Seed Audio 1.5: Video Translation workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed Audio 1.5: Video Translation” in Template Library

**Input material**

## seed_audio_1_5_dubbing_input.mp4

Load into the `LoadVideo` node. Five seconds of English speech over a music bed

## Stem Separation

Split a finished mix into `vocals`, `effects` and `music`, each on its own output. A stem that is not present in the mix comes back empty. Feeding a video’s audio in here is the usual way to recover clean dialogue. ![Seed Audio 1.5: Stem Separation workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Seed Audio 1.5: Stem Separation” in Template Library

**Input material**

## seed_audio_1_5_stem_input.mp3

Load into the `LoadAudio` node. A 15-second cafe scene

## What to know

  * **Seed** : controls whether the node re-runs. Results are non-deterministic, so the same seed does not reproduce the same audio.
  * **Subtitles** : the text-to-audio and dubbing nodes return an SRT on `subtitles`, which the templates save next to the audio.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/bytedance/seed-audio-1-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/bytedance/seed-audio-1-5)

[Prompt Guide](https://docs.comfy.org/tutorials/partner-nodes/fishaudio/prompt-guide)[Seed Audio 1 0](https://docs.comfy.org/tutorials/partner-nodes/bytedance/seed-audio-1-0)
