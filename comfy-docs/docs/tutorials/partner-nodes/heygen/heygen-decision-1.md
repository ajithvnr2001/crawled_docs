---
url: https://docs.comfy.org/tutorials/partner-nodes/heygen/heygen-decision-1/
title: HeyGen Decision 1: Yes/No Gate and Scoring in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.781625+00:00
---

# HeyGen Decision 1: Yes/No Gate and Scoring in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/heygen/heygen-decision-1/

## On this page

Back to top

  * What HeyGen Decision 1 is good at
  * HeyGen Decision 1 workflow
    * The two cases
    * What the nodes return
    * Settings that change the answer
  * Related pages



HeyGen

# HeyGen Decision 1: Yes/No Gate and Scoring in ComfyUI

Copy pageCopy page

Ask HeyGen Decision 1 a yes/no or scored question about text, images, audio or video, then route the ComfyUI workflow on the answer.

Copy pageCopy page

**HeyGen Decision 1** is a partner model you ask a question, in exchange for an answer a workflow can branch on. It reads text, images, audio or video and answers a yes/no question with a probability, a 1 to 10 score, or a pick from a list of options. In ComfyUI the same model comes as three nodes: **HeyGen Decision (Yes/No)** , **HeyGen Decision (Score)** and **HeyGen Decision (Choice)**. The template uses the first two to gate and rank images. The nodes bill per input token through Comfy Credits. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for rates.

## What HeyGen Decision 1 is good at

  * **A cheap gate in front of an expensive step** : ask first, and let the rejected branch never run
  * **Best of two** : score both candidates against the same question and let a math rule keep the better one
  * **Four input types** : text, up to 4 images, one audio clip of up to 30 minutes, or one video of up to 60 seconds
  * **A threshold you set** : tune how strict the yes verdict is without editing the question
  * **Two models** : `heygen-decision-1` and `heygen-decision-1-turbo` share the same inputs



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

## HeyGen Decision 1 workflow

The template runs two cases in one graph. Copy the case you need, change the question, and run it. ![HeyGen Decision template with a yes/no gate and a scored comparison in one workflow](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_heygen_decision_1-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “HeyGen Decision 1” in Template Library

**Input materials**

## cartoon_kid_inventor.png

Demo image for the yes/no gate and the first score

## tiefling_sorcerer.png

Demo image for the second score

Opening the template from Template Library loads the images for you. When you import the downloaded JSON, download the files above and select them in the matching `Load Image` nodes.

### The two cases

  * **One image, one verdict** : a yes/no question and the probability behind it. `result` turns true once `probability` clears `threshold`. Ask the question so that yes is the case you act on
  * **Two images, scored and compared** : each image gets its own 1 to 10 score against the same question, a math rule compares the two numbers, and an `If/Else Switch` passes the winner downstream. Both calls are billed



### What the nodes return

Node| Outputs  
---|---  
`HeyGen Decision (Yes/No)`| `result` (BOOLEAN), `answer` (“yes” or “no”), `probability` (0 to 1)  
`HeyGen Decision (Score)`| `result` (BOOLEAN), `score` (1 to 10). `result` is true when the score reaches `threshold`  
`HeyGen Decision (Choice)`| `choice` (STRING), `option_index` (INT, from 0), `confidence` (0 to 1)  
  
### Settings that change the answer

Setting| What it does  
---|---  
`model`| `heygen-decision-1` or `heygen-decision-1-turbo`  
`question`| Up to 5,000 characters. With several inputs, name them as `image_1`, `image_2`, `audio_1` or `video_1`  
`threshold`| On Yes/No: 0.01 to 0.99, 0.5 by default. On Score: 1 to 10, 6 by default  
`options`| Choice only, one option per line, 2 to 255 options of up to 128 characters  
`text`| Optional text the question is about, up to 20,000 characters  
  
## Related pages

  * [HeyGen Voice 1.0](https://docs.comfy.org/tutorials/partner-nodes/heygen/heygen-voice-1) and [HeyGen Avatar 6](https://docs.comfy.org/tutorials/partner-nodes/heygen/heygen-avatar-6): the other HeyGen partner models
  * [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing): per-token rates for the Decision nodes



Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/heygen/heygen-decision-1.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/heygen/heygen-decision-1)

[Gemini](https://docs.comfy.org/tutorials/partner-nodes/google/gemini)[TypeSafe Jev](https://docs.comfy.org/tutorials/partner-nodes/typesafe/typesafe-jev)
