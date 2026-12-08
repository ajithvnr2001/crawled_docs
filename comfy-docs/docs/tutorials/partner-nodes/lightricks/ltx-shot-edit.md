---
url: https://docs.comfy.org/tutorials/partner-nodes/lightricks/ltx-shot-edit/
title: LTX Video Shot Edit in ComfyUI: Edit a Shot From Painted Frames - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-08T19:24:04.888913+00:00
---

# LTX Video Shot Edit in ComfyUI: Edit a Shot From Painted Frames - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/lightricks/ltx-shot-edit/

## On this page

Back to top

  * Shot Edit workflow
  * What to know
  * Get started



Lightricks

# LTX Video Shot Edit in ComfyUI: Edit a Shot From Painted Frames

Copy pageCopy page

Edit a finished clip with the LTX Video Shot Edit partner node: repaint the change on one frame or two and LTX carries it through the whole shot.

Copy pageCopy page

**LTX Video Shot Edit** takes a finished clip plus one or more edited stills and carries the change shown in those stills through the whole shot: recolor, remove, replace, add, relight or restyle. The result keeps the source size, frame rate, frame count and audio, so it drops straight back into your timeline. This is a cloud API node from Lightricks. It needs a Comfy account with credits and downloads no model. See [Partner Nodes pricing](https://docs.comfy.org/tutorials/partner-nodes/pricing) for the per-second rate.

## Shot Edit workflow

The template loads a finished clip, pulls one frame out of it, sends that frame to an image node for repainting, then hands the edited frame back to LTX Video Shot Edit on the same frame number. ![LTX Video Shot Edit workflow preview](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_ltx_video_shot_edit-1.webp)

## Download Workflow

Download JSON or search “Shot Edit: LTX VFX” in Template Library

Example output from the template: the mask in the sample clip is removed from every frame. **Input materials**

## masked_woman_desert_golden_hour.mp4

Load into the `Load Video` node. The shot the template edits

## What to know

  * **Stills** : 1 to 10. One still on frame 0 covers a continuous take; add one right after each cut, and one where a pan reveals new content or the subject changes size.
  * **Frame numbers** count from 0 and match `batch_index` from the frame-extraction node, so a still and its frame always line up.
  * **Edit strength** : 0.5 to 1.5, default 1.0. Below about 0.85 the edit fades back toward the source; use 1.3 to 1.4 to remove an object or change wardrobe.
  * **Prompt** : required, up to 5,000 characters. Describe the result in one short sentence, such as `The jacket is bright green.` Long “keep everything else” instructions pull the edit back toward the source.
  * **Source limits** : 20 to 30 fps, up to 241 frames, at most 1920x1080 in either orientation. A still whose aspect ratio differs from the clip is rescaled to the clip’s frame size.



## Get started

  1. Update ComfyUI to the latest version.
  2. Open the Template Library, search `Shot Edit: LTX VFX`, and open the workflow.
  3. Set the timestamp of the frame you want to change, repaint that frame, then run the whole workflow.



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

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/lightricks/ltx-shot-edit.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/lightricks/ltx-shot-edit)

[Kling Motion Control](https://docs.comfy.org/tutorials/partner-nodes/kling/kling-motion-control)[Ltx 2 5](https://docs.comfy.org/tutorials/partner-nodes/lightricks/ltx-2-5)
