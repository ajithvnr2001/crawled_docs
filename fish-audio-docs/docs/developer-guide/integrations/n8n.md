---
url: https://docs.fish.audio/developer-guide/integrations/n8n/
title: n8n - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:57:23.238614+00:00
---

# n8n - Fish Audio

> Source: https://docs.fish.audio/developer-guide/integrations/n8n/

## On this page

Back to top

  * Installation
  * Configuration
  * Text to speech
  * Speech to text
  * Workflow templates
  * When a request fails
  * Versions
  * Resources



Integrations

# n8n

Copy pageCopy page

Add text to speech, speech to text and voice cloning to your n8n workflows with the Fish Audio community node.

Copy pageCopy page

The Fish Audio community node adds text to speech to your [n8n](https://n8n.io/) workflows. It also transcribes recordings and manages your voices.

Resource| Operation| What it does  
---|---|---  
**Speech**|  Generate| Turns text into an audio file  
**Speech**|  Transcribe| Turns an audio file into text  
**Voice Model**|  List, Get, Create, Delete| Finds voices, and clones one from a recording  
**Account**|  Get Credits| Shows your API credit balance  
  
n8n’s AI Agent can use the node as a tool.

## Installation

On self-hosted n8n, install from n8n community nodes:

  1. Go to **Settings** > **Community Nodes**
  2. Select **Install**
  3. Enter `@fishaudio/n8n-nodes-fishaudio`
  4. Accept the risks and install

See the [n8n community nodes guide](https://docs.n8n.io/integrations/community-nodes/installation/) for details. On n8n Cloud, an instance owner or admin opens the nodes panel, searches for **Fish Audio** , and installs the node from there. n8n Cloud offers only the community nodes and versions that n8n has verified, so the node there can be an earlier version, published under the previous name `n8n-nodes-fishaudio`.

The package was previously published as `n8n-nodes-fishaudio`. Workflows that use it keep working. To switch a workflow to `@fishaudio/n8n-nodes-fishaudio`, see [Move from n8n-nodes-fishaudio](https://github.com/fishaudio/fish-audio-n8n#move-from-n8n-nodes-fishaudio).

## Configuration

  1. Go to **Credentials** > **Add Credential**
  2. Search for “Fish Audio API”
  3. Enter your API key from [fish.audio/app/api-keys](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=n8n)

n8n checks the key when you save. Paid models use API credit: add it on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=n8n-setup).

## Text to speech

1

Add the node

In a workflow, open the nodes panel, search for **Fish Audio** and select **Generate speech from text**.

2

Enter the text and choose a voice

**Voice** lists your own voices first, then the public library. For any other voice, switch to **By ID** and paste its 32-character ID from the [voice library](https://fish.audio/discovery/?utm_source=docs&utm_medium=content&utm_content=n8n). Leave it empty for the default voice.

3

Run it

The audio is an MP3 file in the output field `data`. Connect the next node, such as an email, a chat message or a file upload.

To direct the delivery, write [cues in square brackets](https://docs.fish.audio/developer-guide/core-features/emotions) in the text, such as `[excited]` or `[whispering]`.

Setting| Choices  
---|---  
**Model**| `s3-pro` (default), `s3-pro-free`, `drama-3`, `s2.1-pro` and older models  
**Output Format**|  MP3, WAV, PCM or Opus  
**Additional Options** > **Language**| [How numbers, dates and units are read](https://docs.fish.audio/features/text-to-speech#supported-normalization-languages) while **Normalize Text** is on, such as `es-MX`  
  
## Speech to text

Select **Transcribe audio to text** , and name the input field that holds the audio, `data` by default. New nodes use `transcribe-2-pro`. The output has the text and, unless you turn off **Include Timestamps** , the time of each segment. `transcribe-2-pro` and `transcribe-1-pro` also mark who speaks: `<|speaker:0|>` in `text`, and `speaker_turns` when timestamps are on.

## Workflow templates

Download a file from the node’s repository and [import it](https://github.com/fishaudio/fish-audio-n8n#workflow-templates) into a new workflow:

  * [Text to speech API](https://github.com/fishaudio/fish-audio-n8n/blob/main/templates/text-to-speech-api.json): a webhook that takes text and returns an MP3 file
  * [Transcribe an uploaded audio file](https://github.com/fishaudio/fish-audio-n8n/blob/main/templates/transcribe-audio-form.json): a form that shows the transcript
  * [Re-voice a recording](https://github.com/fishaudio/fish-audio-n8n/blob/main/templates/revoice-recording-form.json): a form that returns the same words in another voice

They need `@fishaudio/n8n-nodes-fishaudio` 0.5.0 or later.

## When a request fails

The error’s description gives the API’s reason, the Fish Audio trace ID and the error code, if the API returned them. Include them when you contact support. With **Continue On Fail** , all of it is in the `error` field of the output item. Text that is empty or only spaces fails that item, with “Text is empty”. If the text is an expression, check that the field it reads has a value. A `402` means that you have no API credit for the model, or that the key reached its spend limit. Add API credit on [API Billing](https://fish.audio/app/developers/billing/?utm_source=docs&utm_medium=content&utm_content=n8n-402), or raise the key’s limit on [API Keys](https://fish.audio/app/api-keys?utm_source=docs&utm_medium=content&utm_content=n8n-402). Older n8n versions that drop the API response from the error do not show these details.

## Versions

Update the node in **Settings** > **Community Nodes** to get these. From 0.5.1, versions are published only as `@fishaudio/n8n-nodes-fishaudio`: to go past 0.5.0 from `n8n-nodes-fishaudio`, [move to the new package](https://github.com/fishaudio/fish-audio-n8n#move-from-n8n-nodes-fishaudio).

From version| You get  
---|---  
0.7.2| Your own voices first in the list, the failed item’s full `error`, and an error for empty text  
0.7.0| The **Low** latency mode, and `transcribe-2-pro` as the default  
0.6.0| `s3-pro` as the default, `s3-pro-free` and `transcribe-2-pro`  
0.5.0| `drama-3`, `s2.1-pro`, **Language** , timestamps in transcripts, and the trace ID in errors  
  
When you update the package, a node already in a workflow keeps the model you chose. If you never chose one, it uses the default for the version that added it:

Node added on| Generate| Transcribe  
---|---|---  
0.7.0 or later| `s3-pro`| `transcribe-2-pro`  
0.6.0| `s3-pro`| `transcribe-1-pro`  
0.5.x| `s2.1-pro`| `transcribe-1-pro`  
0.4.0 or earlier| `s2-pro`| `transcribe-1`  
  
`s1` and `transcribe-1` were retired on December 31, 2026. A node that still sends one of them is served and billed as `s3-pro` or `transcribe-2-pro`. See [Model Deprecations](https://docs.fish.audio/developer-guide/models-pricing/deprecations). Two things change when you update a node from an early version:

  * **From 0.3.1 or earlier:** Generate with no model chosen switches from `s1` to `s2-pro`.
  * **From 0.4.0 or earlier:** Transcribe starts to return timestamps. To keep the old output, turn **Include Timestamps** off.

A node you add again, as when you move to the new package, starts with the newest defaults. Select the model the old node used.

## Resources

  * [npm package](https://www.npmjs.com/package/@fishaudio/n8n-nodes-fishaudio)
  * [GitHub](https://github.com/fishaudio/fish-audio-n8n)
  * [n8n Community Nodes](https://docs.n8n.io/integrations/community-nodes/)



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/developer-guide/integrations/n8n.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/developer-guide/integrations/n8n)

[Pipecat](https://docs.fish.audio/developer-guide/integrations/pipecat)[Anam](https://docs.fish.audio/developer-guide/integrations/anam)
