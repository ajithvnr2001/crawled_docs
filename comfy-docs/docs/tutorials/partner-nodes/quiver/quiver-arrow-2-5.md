---
url: https://docs.comfy.org/tutorials/partner-nodes/quiver/quiver-arrow-2-5/
title: Quiver Arrow 2.5: editable SVG from text or image, plus 9-icon sets, in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.957946+00:00
---

# Quiver Arrow 2.5: editable SVG from text or image, plus 9-icon sets, in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/quiver/quiver-arrow-2-5/

## On this page

Back to top

  * What Arrow 2.5 is good at
  * Arrow 2.5: Image to SVG
  * Arrow 2.5: Text to SVG
  * Arrow 2.5: Icon Set
  * Controls shared by the three templates



Quiver

# Quiver Arrow 2.5: editable SVG from text or image, plus 9-icon sets, in ComfyUI

Copy pageCopy page

Generate and vectorize SVG artwork with Quiver Arrow 2.5 in ComfyUI: text to SVG, image to SVG, and coordinated icon sets of up to nine icons from one style brief.

Copy pageCopy page

Quiver Arrow 2.5 is the Arrow generation model available through the Quiver partner nodes in ComfyUI. Three templates ship for it: text to SVG, image to SVG, and an icon set that draws up to nine icons from one shared style brief. All three return SVG documents rather than bitmaps, so the artwork opens in a vector editor with its paths intact. Each template leaves `model` on `arrow-2.5`. For the templates that run the same nodes on `arrow-2`, and for the rest of the Quiver options, see [Quiver SVG](https://docs.comfy.org/tutorials/partner-nodes/quiver/quiver-svg).

## What Arrow 2.5 is good at

  * **Text to SVG** : describe a graphic in words and get an editable SVG document back, for logos, badges, diagrams and illustrations
  * **Image to SVG** : flat shapes are redrawn as native vector paths, while photographs and soft gradients stay as embedded bitmaps so they survive the conversion
  * **Icon sets** : list up to nine subjects, describe the look once, and get one SVG per subject in the order you listed them
  * **A style you can lock in** : reference images, a style prompt, exact hex colours, stroke width, line caps and fill style set the look, and `save_style` returns a style id that a later run reuses through `style_ref`
  * **Reasoning effort** : `low`, `medium`, `high` (default) and `xhigh` trade tokens for denser detail. `arrow-2.5-telos` reasons more about structure and holds detail better on complex icons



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

## Arrow 2.5: Image to SVG

Vectorize a raster image with Arrow 2.5. The template converts a flat illustration of a red panda, and the finished SVG lands in `ComfyUI/output/svg`. ![Arrow 2.5 image to SVG output: a flat red panda illustration perched on a leafy branch, redrawn as vector paths](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/output/api_quiver_arrow25_image_to_svg.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Arrow 2.5: Image to SVG” in Template Library

**Input material**

## red_panda_flat_illustration.png

Load into the `Load Image` node. The artwork to vectorize

Opening the template from Template Library loads the image for you. Importing the downloaded JSON does not, so download `red_panda_flat_illustration.png` and select it in the `Load Image` node.

  * `auto_crop` trims the result to the dominant subject
  * `target_size` is a square resize applied before vectorizing, from 128 to 4096 pixels. `0` keeps the source size, which vectorizes more cleanly than forcing a resize, and it does not set the output canvas
  * `width` and `height` set the SVG viewBox. Set both to control the output size and aspect ratio, or leave them at `0` and let the model choose, which usually gives a square canvas



## Arrow 2.5: Text to SVG

Generate an SVG from a prompt, with no input file. The template describes a circular heraldic badge with a lighthouse, waves, a small sailboat and a crescent moon in two flat colours, and the node returns the vector artwork as a document. ![Arrow 2.5 text to SVG output: a navy and gold circular badge with a lighthouse casting beams over a night sea](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/thumbnail/api_quiver_arrow25_text_to_svg.png)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Arrow 2.5: Text to SVG” in Template Library

`prompt` describes the artwork. `instructions` adds style or formatting guidance from the advanced inputs, and up to 14 reference images can guide the drawing.

## Arrow 2.5: Icon Set

Draw a matched set of icons from one brief. The template lists nine garden subjects, one per line, and describes a bold two-tone flat style in `style_prompt`, so every icon in the run shares the same shapes, corners and colours. The node returns one SVG per subject in the order the subjects were listed. ![Arrow 2.5 icon set workflow preview: a coordinated set of flat vector icons drawn from one shared style brief](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_quiver_icon_set-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Arrow 2.5: Icon Set” in Template Library

  * `subjects` takes one icon per line, up to nine, and each line is limited to 256 characters. Blank lines are ignored and the subjects must differ from each other
  * Up to 14 style reference images can carry the look instead of a style prompt
  * `colors` takes comma-separated hex values, `stroke_width` sets the outline weight in user units with `0` letting the model choose, `fill_style` picks `outline` or `solid`, and `line_cap` covers `butt`, `round` and `square`
  * `style_ref` takes a saved style id from an earlier run and takes precedence over the prompt, the images and the style widgets, which is how you add icons to an existing set later
  * A subject Quiver cannot draw is skipped with a warning in the console, and the rest of the set still comes back. If no icon comes back at all, the node stops with an error



## Controls shared by the three templates

Control| Values| Effect  
---|---|---  
`model`| `arrow-2.5`, `arrow-2.5-telos`, plus `arrow-2` and `arrow-2-telos` on the two single-artwork nodes| Which Arrow model draws the SVG. Telos reasons more about structure on complex artwork  
`reasoning_effort`| `low`, `medium`, `high`, `xhigh`| How much the model reasons before drawing. Higher levels add detail and cost more tokens  
`temperature`, `top_p`, `presence_penalty`| defaults `1`, `1`, `0`| Sampling controls, available on the `arrow-2.5` options and not on the `telos` ones  
`width`, `height`| 0 to 8192| The SVG viewBox. Set both for a fixed size and ratio, or leave either at 0 to let the model choose  
`seed`| default 42| Decides whether the node re-runs. Results are not deterministic  
`style_ref`, `save_style`| icon set only| Reuse a saved style, or ask Quiver to save this run’s style and return its id  
  
The SVG nodes are cloud API nodes: they need a Comfy account with credits and download no model files locally. The three templates need ComfyUI 0.49.3 or later.

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/quiver/quiver-arrow-2-5.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/quiver/quiver-arrow-2-5)

[Quiver AI](https://docs.comfy.org/tutorials/partner-nodes/quiver/overview)[Quiver SVG](https://docs.comfy.org/tutorials/partner-nodes/quiver/quiver-svg)
