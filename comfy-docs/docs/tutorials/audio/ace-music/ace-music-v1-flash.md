---
url: https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash/
title: ACE Music V1 Flash in ComfyUI: Text to Music - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-15T03:20:00.593213+00:00
---

# ACE Music V1 Flash in ComfyUI: Text to Music - ComfyUI

> Source: https://docs.comfy.org/tutorials/audio/ace-music/ace-music-v1-flash/

## On this page

Back to top

  * ACE Music V1 Flash workflow
  * Model downloads
  * Related resources



ACE Music

# ACE Music V1 Flash in ComfyUI: Text to Music

Copy pageCopy page

Generate complete songs up to 10 minutes in ComfyUI with ACE Music V1 Flash, from a caption and optional lyrics, at 48 kHz stereo in 30 languages.

Copy pageCopy page

ACE Music V1 Flash is ACE’s open-weights music model for local inference. It is built on Qwen3.5 2B, modified into a looped transformer that streams a whole song faster than it plays. You give it a description of the music and optional lyrics, and it writes the score first, then the audio. One run produces up to 10 minutes of 48 kHz stereo audio, sung in 30 languages. Leave the lyrics empty and the track comes back instrumental.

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

The model is released under the [ACE Music v1 Flash Community License](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash/blob/main/LICENSE). Commercial use is allowed. Above USD 500,000 in annual revenue, tell the licensor in writing within 30 days. Existing use may continue for 90 days from that notice, and continued use after that needs a separate written license. Running it as a music generation service for others always needs a separate license.

## ACE Music V1 Flash workflow

The template is **ACE Music V1 Flash: Text to Music**. It writes a score and a plan, generates the audio codes from your caption and lyrics, then samples the waveform. ![ACE Music V1 Flash text to music workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash-1.webp)

## Download Workflow

Download JSON or search “ACE Music V1 Flash” in Template Library

Fill in four inputs:

  * **Caption** : describe the sound, not the words. Name the language when the lyrics are not in English
  * **Lyrics** : use `[Verse]` and `[Chorus]` tags on their own lines. An empty box means instrumental
  * **Maximum duration** : a ceiling in seconds, up to 600. The real length comes back on the Generate Music node’s `seconds` output and feeds the empty latent
  * **Seed** : sets the tune and the plan. The KSampler has its own seed for the waveform

Caption and lyrics together are capped at 4096 characters. The **ACE Music Flash Generate ABC** node writes the score and a YAML plan (bpm, key, metre, language) and passes both to **ACE Music Flash Generate Music**. To run without the score, disconnect the `abc` and `plan` links into Generate Music and set its `plan_mode` to `generate`; `generate missing ABC` then decides whether it writes its own score (`true`) or runs without one (`false`, fastest). Keep `plan_mode` on `use supplied plan` while the plan link is connected. Do not bypass the ABC node with `Ctrl+B`: bypass forwards its caption input into both text outputs, so Generate Music fails to read the caption as a plan. This graph does not support reference audio or voice clone, singing in the timbre of a reference track, section repaint, prefix retake, streaming, stems, or transcription.

## Model downloads

## Checkpoint (INT8)

ace_music_v1_flash_int8_convrot.safetensors (6.92 GB) → ComfyUI/models/checkpoints/
    
    
    📂 ComfyUI/
    ├── 📂 models/
    │   ├── 📂 checkpoints/
    │   │   └── ace_music_v1_flash_int8_convrot.safetensors
    

The ComfyUI-ready checkpoint is repackaged in [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash). The original weights are in [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash).

## Related resources

  * [Project page](https://acemusic.ai/acemusic-v1-flash/)
  * [GitHub](https://github.com/ACE-Music/ACE-Music-V1-Flash)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/audio/ace-music/ace-music-v1-flash.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/audio/ace-music/ace-music-v1-flash)

[Stable Audio 3](https://docs.comfy.org/tutorials/audio/stable-audio/stable-audio-3)[ACE-Step 1.0](https://docs.comfy.org/tutorials/audio/ace-step/ace-step-v1)
