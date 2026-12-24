---
url: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-video-to-motion/
title: Meshy Video to Motion: a 2 to 60 second video into a reusable 3D animation in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:50.950458+00:00
---

# Meshy Video to Motion: a 2 to 60 second video into a reusable 3D animation in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-video-to-motion/

## On this page

Back to top

  * What Meshy Video to Motion is good at
  * Meshy Video to Motion workflow
  * What to know



Meshy

# Meshy Video to Motion: a 2 to 60 second video into a reusable 3D animation in ComfyUI

Copy pageCopy page

Record one person’s movement from a 2 to 60 second video as a reusable motion clip with Meshy: Video to Motion in ComfyUI, then play it on a biped-rigged 3D character.

Copy pageCopy page

Meshy: Video to Motion records the movement of one person in a video and returns a motion clip that `Meshy: Animate Model` can play on a rigged character. The clip is separate from the character, so the same motion can be reused across models, and the node also hands back the clip itself as a GLB.

## What Meshy Video to Motion is good at

  * **Motion from real footage** : film one person and reuse the movement on a character without keyframing anything
  * **A clip you keep** : the node outputs `motion_task_id` for `Meshy: Animate Model` and the recorded clip as a GLB
  * **Whole-body framing** : film one person with the whole body in frame and the camera steady, so the pose reads clearly on the character
  * **In place of the animation library** : `motion_task_id` replaces `action_id` on `Meshy: Animate Model`, so a recording covers moves the stock library does not have
  * **Any biped character** : the clip plays on any character rigged as `biped`, not only the photo the template starts from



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

## Meshy Video to Motion workflow

A photo and a dance video. The template turns the photo into a textured mesh, rigs the character as a biped and animates it with the clip recorded from the video. What it saves is the animated character, so connect the node’s `GLB` output to a save node if you want the clip on its own as well. ![Meshy Video to Motion workflow: a street dancer on the left and the animated character in a hoodie copying the pose on the right](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_video_to_motion-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Meshy: Video to Motion” in Template Library

**Input materials**

## streetwear.png

Load into the `Load Image` node. The character the motion is played on

## street_dancer.mp4

Load into the `Load Video` node. The movement to record

Opening the template from Template Library loads both files for you. Importing the downloaded JSON does not, so download them and select each one in its loader.

## What to know

  * **Video limits** : a clip needs 2 to 60 seconds of video at 300 to 4096 pixels per side, and the node rejects anything outside that range
  * **Use the clip within 3 days** : a recorded clip is valid for three days after it is created, so animate the character while it lasts
  * **Biped rigs only** : the character that plays the clip needs a `biped` rig on `Meshy: Rig Model`, whose other option is `quadruped`
  * **Billing** : the run is billed by the second, so a longer video costs more
  * **Rights** : record only videos you have the rights to use
  * **Version** : the workflow needs ComfyUI 0.49.0 or later

To change the shape of a model before animating it, see [Meshy: Edit Model](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-edit-model). For the generation nodes and the rest of the Meshy options, see [Meshy 7.5](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7-5).

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/meshy/meshy-video-to-motion.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/meshy/meshy-video-to-motion)

[Hy3D 3.0 (Legacy)](https://docs.comfy.org/tutorials/partner-nodes/hunyuan3d/hunyuan3d-3-0)[Edit Model](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-edit-model)
