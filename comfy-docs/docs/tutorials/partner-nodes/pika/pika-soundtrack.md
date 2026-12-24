---
url: https://docs.comfy.org/tutorials/partner-nodes/pika/pika-soundtrack/
title: Pika Soundtrack in ComfyUI: AI soundtracks for a 10-minute video - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.362537+00:00
---

# Pika Soundtrack in ComfyUI: AI soundtracks for a 10-minute video - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/pika/pika-soundtrack/

## On this page

Back to top

  * Model highlights
  * Pika: Video to Soundtrack
  * Get started
  * Other Pika audio nodes



Pika

# Pika Soundtrack in ComfyUI: AI soundtracks for a 10-minute video

Copy pageCopy page

Replace the audio of a video up to 10 minutes with a Pika soundtrack in ComfyUI: describe the ambience, sound effects and music, or leave it empty and let Pika read the picture.

Copy pageCopy page

**Pika Soundtrack** gives a silent clip a soundtrack timed to what happens on screen. The picture and its length are kept and the whole audio track is replaced, so any dialogue in the source is gone. It is a cloud API node: it needs a Comfy account with credits and downloads no model files locally.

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

## Model highlights

  * **Sound that follows the picture** : the model reads the frames, so footsteps land on steps and wingbeats land on the bird
  * **Layered in one instruction** : ask for ambience, spot effects and music in the same prompt and they arrive mixed together
  * **Works without a prompt** : leave `instruction` empty and the node derives the audio from the picture alone
  * **Clips up to 10 minutes** : one run covers a whole scene rather than a few seconds
  * **Duration is preserved** : the output is exactly as long as the input clip



## Pika: Video to Soundtrack

Give a silent paper boat scene a soundtrack of rippling water, fluttering wings and a soft chime. The template starts from a silent clip and replaces the audio track.

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Pika: Video to Soundtrack” in Template Library

**Input materials**

## paper_boat_firefly.mp4

Load into `LoadVideo`. The silent clip the soundtrack is built against

Opening the template from Template Library loads the file for you. If you import the downloaded JSON instead, download `paper_boat_firefly.mp4` and select it in `LoadVideo`. **Writing the instruction** Describe the sounds in layers: the bed that runs through the clip, the events that land on something on screen, and the music underneath. Timing hints work, so “a chime as the firefly lands” places the bell on the frame where it lands. Say what you do not want as well, for example “no voices or thunder”, because the node replaces the whole track and the model fills any gap it is not told about. For ambience alone, ask for rain and water only and leave the music out. For a different mix of the same clip, keep the seed and rewrite one layer of the instruction. **What to know**

  * **Whole track replaced** : dialogue, music and room tone in the source all go
  * **Length limit** : the clip can be up to 10 minutes
  * **Instruction length** : up to 10,000 characters
  * **Seed** : the template fixes it at 42. Change it to audition another take of the same instruction
  * **Output** : the saved video keeps the picture and its duration, with the new audio muxed in



## Get started

  1. Update ComfyUI to 0.45.0 or later, which ships the Pika Soundtrack node
  2. Go to Template Library and search for `Pika`
  3. Load your clip, describe the sound in layers, then click **Queue**



## Other Pika audio nodes

**Pika SFX** generates one sound effect from a description, 1 to 20 seconds long, and **Pika Music** writes a song from a style prompt and optional lyrics, 10 to 360 seconds, or covers a source song at its own length. For those two, see [Pika Music and Pika SFX](https://docs.comfy.org/tutorials/partner-nodes/pika/pika-audio). For Pika’s video models, including the flex node that generates picture and sound together, see [Pika H3 Flex](https://docs.comfy.org/tutorials/partner-nodes/pika/pika-h3-flex). All Pika audio nodes run on the same API and are billed by the second of generated audio. See [Partner node pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for the current rate.

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/pika/pika-soundtrack.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/pika/pika-soundtrack)

[Moonvalley Marey](https://docs.comfy.org/tutorials/partner-nodes/moonvalley/moonvalley-video-generation)[Pika H3 Flex](https://docs.comfy.org/tutorials/partner-nodes/pika/pika-h3-flex)
