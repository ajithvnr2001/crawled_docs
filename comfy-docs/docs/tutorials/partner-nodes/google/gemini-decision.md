---
url: https://docs.comfy.org/tutorials/partner-nodes/google/gemini-decision/
title: Gemini Decision: Gate, Score, Classify and Pick in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.445255+00:00
---

# Gemini Decision: Gate, Score, Classify and Pick in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/google/gemini-decision/

## On this page

Back to top

  * What Gemini Decision is good at
  * Gemini Decision workflow
    * The four cases
    * What the nodes return
    * Settings that change the answer
  * Related pages



Google

# Gemini Decision: Gate, Score, Classify and Pick in ComfyUI

Copy pageCopy page

Ask a yes/no question, score two candidates, classify into your own options, or pick the best image from a batch with the Gemini Decision nodes in ComfyUI.

Copy pageCopy page

**Gemini Decision** is a set of four Google Gemini partner nodes that answer a question about text, images, audio or video and hand the answer back as a value your workflow can branch on. One model is exposed four ways: a yes/no gate, a 1 to 10 score, a choice from a list you write, and a pick from a batch of images. The nodes bill per input token through Comfy Credits. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for rates.

## What Gemini Decision is good at

  * **One model, four question shapes** : a yes/no verdict with the probability behind it, a 1 to 10 score, a choice from your own list, or a pick from a batch of images
  * **A cheap gate in front of an expensive step** : put the question before generation or upscaling and route the rejected branch away, so it never runs
  * **Best of two** : score two candidates against the same question and let a math rule and a switch keep the better one
  * **Your own taxonomy** : `options` takes a list you write, from camera angle to product category to moderation label
  * **Multimodal context** : the question can look at up to 16 images, one audio clip and one video clip, plus text
  * **Two models** : `gemini-decision-2` and `gemini-decision-1` are both listed in the `model` dropdown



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

## Gemini Decision workflow

The template wires all four cases in one graph. Copy the case you need, change the question, and run it. ![Gemini Decision template with four decision cases laid out in one workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_decision-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Gemini Decision 2” in Template Library

**Input materials**

## cyclist_in_rain_night_street.png

Demo image for the yes/no gate

## ramen_bowl_top_view.png

Demo image for the scoring and pick cases

## girl_red_umbrella_station.png

Demo image for the scoring, choice and pick cases

Opening the template from Template Library loads the images for you. When you import the downloaded JSON, download the files above and select them in the matching `Load Image` nodes.

### The four cases

Case| What it does  
---|---  
**One image, one verdict**|  A yes/no question and the probability behind it. `result` turns true once `probability` clears `threshold`. Useful as a publish gate: subject facing the camera, clean background, watermark or logo check  
**Two candidates, one winner**|  Each image gets its own 1 to 10 score against the same question, a math rule compares the two numbers, and an `If/Else Switch` passes the winner downstream. Both calls are billed  
**Classify into your own options**| `options` takes one option per line, 2 to 255 lines of up to 128 characters. Add a catch-all such as `other` so an input that fits nothing still lands somewhere  
**Pick the winner from a batch**|  The Pick Image node sees the whole batch and `index` names the winner from 0. Wire it into `Get Image from Batch` with `length` 1 to keep one image. Add the prompt to `text` to pick the image that matches it, or leave `text` empty to ask which is best  
  
### What the nodes return

Node| Outputs  
---|---  
`Google Gemini Decision (Yes/No)`| `result` (BOOLEAN), `answer` (“yes” or “no”), `probability` (0 to 1)  
`Google Gemini Decision (Score)`| `result` (BOOLEAN), `score` (1 to 10). `result` is true when the score reaches `threshold`  
`Google Gemini Decision (Choice)`| `choice` (STRING), `option_index` (INT, from 0), `confidence` (0 to 1)  
`Google Gemini Decision (Pick Image)`| `index` (INT, from 0), `confidence` (0 to 1)  
  
### Settings that change the answer

Setting| What it does  
---|---  
`model`| `gemini-decision-2` or `gemini-decision-1`. Clear yes answers score about 0.97 to 0.99 on decision-2 and about 0.85 to 0.92 on decision-1  
`question`| Up to 5,000 characters. Phrase it so that yes is the case you act on. With several inputs, name them as `image_1`, `image_2`, `audio_1` or `video_1`  
`threshold`| On Yes/No: 0.01 to 0.99, 0.5 by default. On Score: 1 to 10, 6 by default. Raise it when a false positive is expensive  
`options`| Choice only, one option per line  
`text`| Optional text the question is about, such as a prompt or an LLM reply, up to 20,000 characters  
`images`, `audio`, `video`| Optional context for the question: up to 16 images, one audio clip, one video clip  
  
## Related pages

  * [Google Gemini](https://docs.comfy.org/tutorials/partner-nodes/google/gemini): the chat node for the same model family
  * [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing): per-token rates for the Decision nodes



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/google/gemini-decision.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/google/gemini-decision)

[Claude](https://docs.comfy.org/tutorials/partner-nodes/anthropic/claude)[Gemini](https://docs.comfy.org/tutorials/partner-nodes/google/gemini)
