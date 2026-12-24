---
url: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-edit-model/
title: Meshy Edit Model: reshape a 3D mesh from one sentence and 5 reference views in ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-24T14:43:51.143929+00:00
---

# Meshy Edit Model: reshape a 3D mesh from one sentence and 5 reference views in ComfyUI - ComfyUI

> Source: https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-edit-model/

## On this page

Back to top

  * What Meshy Edit Model is good at
  * Meshy Edit Model workflow
  * What to know



Meshy

# Meshy Edit Model: reshape a 3D mesh from one sentence and 5 reference views in ComfyUI

Copy pageCopy page

Change the shape of a 3D model in ComfyUI with Meshy: Edit Model. Load a watertight untextured GLB or a Meshy task id, describe the change in one sentence, and add up to five reference views.

Copy pageCopy page

Meshy: Edit Model changes the shape of a model you already have. It takes an untextured, watertight GLB or the task id of an untextured Meshy model, up to five reference views and one sentence describing the change, then returns a new untextured high-poly GLB. It edits geometry only, so colour and materials are left to `Meshy: Texture Model`.

## What Meshy Edit Model is good at

  * **Shape edits from a sentence** : add, remove, enlarge or reshape a part, such as wings on the back of a robot. The whole model may shift, so a narrow, specific request keeps the rest closer to the original
  * **Reference views** : up to five images show what the change should look like, for example a rear view of the wings you want
  * **Two ways to point at the model** : the task id of an untextured Meshy model, or a GLB you load yourself
  * **Colour in one more step** : the node’s `meshy_task_id` output feeds `Meshy: Texture Model` unchanged, and texturing accepts the untextured result as it is
  * **Reusable task id** : the edit returns its own task id, so a later edit can start from this one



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

## Meshy Edit Model workflow

The template edits an untextured robot. It loads the robot GLB, supplies a rear-view reference of the wings to add and asks for swept wings and a compact jetpack while the helmet, torso and limbs stay as they are. The edited model is saved as a new GLB. ![Meshy Edit Model workflow: the untextured robot figurine the template edits](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_meshy_edit_model-1.webp)

## Run on Comfy Cloud

Open in Comfy Cloud

## Download Workflow

Download JSON or search “Meshy: Edit Model” in Template Library

**Input materials**

## meshy_orbit_robot.glb

Load into the `Load 3D (Advanced)` node. The untextured robot to edit

## meshy_wing_reference.png

Load into the `Load Image` node. The rear view showing the wings to add

Opening the template from Template Library loads both files for you. Importing the downloaded JSON does not, so download them and select each one in its loader.

## What to know

  * **One input at a time** : link exactly one of `model_3d` and `meshy_task_id`
  * **Untextured and watertight only** : Meshy refuses textured files and files with holes. Results from Smart Topology and low-poly models are refused as well
  * **References are optional** : connect up to five images in total. For a text-only edit, disconnect the image input and describe the change in the prompt
  * **Prompt length** : one sentence, at most 600 characters
  * **Result size** : the returned GLB is untextured and high-poly, which puts it above the rigging limit. `Meshy: Rig Model` refuses it, so remesh it first if you need a rig
  * **Billing** : editing and texturing are separate runs and are billed separately
  * **Seed** : not sent to Meshy. Change it to run the edit again with the same inputs
  * **Version** : the workflow needs ComfyUI 0.49.0 or later

To animate the edited character instead, see [Meshy: Video to Motion](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-video-to-motion). For the generation nodes and the rest of the Meshy options, see [Meshy 7.5](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7-5).

Last modified on December 24, 2026

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/tutorials/partner-nodes/meshy/meshy-edit-model.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/tutorials/partner-nodes/meshy/meshy-edit-model)

[Video to Motion](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-video-to-motion)[Meshy 7.5](https://docs.comfy.org/tutorials/partner-nodes/meshy/meshy-7-5)
