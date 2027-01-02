---
url: https://docs.comfy.org/development/deploy/overview/
title: Deploying ComfyUI - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-02T14:19:23.186964+00:00
---

# Deploying ComfyUI - ComfyUI

> Source: https://docs.comfy.org/development/deploy/overview/

## On this page

Back to top

  * Deploy from the ComfyUI app
  * Run a deployment from the Cloud editor
    * Set the default deployment for a workspace
  * Run Workflows from your application



Deploying ComfyUI

# Deploying ComfyUI

Copy pageCopy page

Compare Comfy Cloud, managed Comfy API deployments, and self-hosting to choose how to run ComfyUI.

Copy pageCopy page

You can run your ComfyUI Workflows on Comfy Cloud, on your own Comfy API deployment, or on a server you manage. Comfy Cloud and Comfy API run on Comfy GPUs, so they don’t need a GPU on your computer. Pick the option that fits your Workflow, and start from its card.

## Deploy on Comfy Cloud

Run Workflows from your code on Comfy Cloud’s standard build, or on a custom Build.

## Custom Builds on Comfy Cloud

Run Workflows that need your own Custom Nodes and models in the Comfy Cloud editor, with a Build you create in your browser.

## Manage Deployments

Release Build versions, change GPUs and workers, and call a deployment from your application.

## Self-hosting

Run ComfyUI on a machine you manage, and serve it on your network with `--listen`.

To call any of these from your own code, send the Workflow in [API format](https://docs.comfy.org/development/api-development/workflow-api-format).

## Deploy from the ComfyUI app

In ComfyUI on your computer or in Comfy Desktop, the **Deploy to Comfy API** card starts a Build from the open Workflow.

Publishing a version is free. When its build finishes, the **Serverless build** row shows a **Deploy** button. Deploying costs storage from the moment you deploy, plus GPU time while a worker is up. The deploy dialog shows the estimated cost before you confirm.

1

Open the Workflow actions menu

In the **Top bar** , right-click the Workflow’s tab. You can also click the **Workflow actions** button at the top left of the **Canvas**.![Workflow actions menu open from a Workflow tab, with Deploy to Comfy API and its NEW badge below Export \(API\)](https://mintcdn.com/dripart/oPsov_e3HUhk_xUX/images/development/deploy/deploy-to-comfy-api.png?fit=max&auto=format&n=oPsov_e3HUhk_xUX&q=85&s=8ad6bb82f3d9d29016e1cb51addbfdf3)

2

Select Deploy to Comfy API

Select **Deploy to Comfy API**. The entry is marked **NEW**. The **Deploy to Comfy API** card opens and counts the Node packs, models, and Node classes the Workflow uses.![Deploy to Comfy API card with a product video, the Node pack, model, and Node class counts, and the Deploy on Platform button](https://mintcdn.com/dripart/oPsov_e3HUhk_xUX/images/development/deploy/deploy-api-ui.png?fit=max&auto=format&n=oPsov_e3HUhk_xUX&q=85&s=ec4345b0864c7777b8b8c11afb17ae75)

3

Continue on the Developer Platform

Click **Deploy on Platform**. The Developer Platform at [platform.comfy.org](https://platform.comfy.org) opens in a new tab.

On the Developer Platform, you create a build from the Workflow, publish a version, and deploy it. [Start a Build](https://docs.comfy.org/development/serverless/overview#start-a-build-from-comfy-desktop-a-workflow-file-or-comfyui) covers starting a Build from a Workflow file, and [Deploy on Comfy Cloud](https://docs.comfy.org/development/deploy/cloud#run-a-workflow-on-a-custom-build) covers calling the deployment from your code.

## Run a deployment from the Cloud editor

To create a deployment from the Comfy Cloud editor, run your Workflows on it, and stop or delete it, see [Adding Custom Builds to Comfy Cloud](https://docs.comfy.org/development/deploy/cloud-custom-builds). The Comfy Cloud editor can run one of your workspace deployments, so you build against the same ComfyUI version, custom nodes, and models the endpoint runs. This switcher exists only in Comfy Cloud; the local and Desktop apps do not have it. The switcher is the button in the [Run bar](https://docs.comfy.org/interface/overview#run-bar), to the left of **Run**. It shows a status icon and the name of what this browser runs: **Comfy Cloud** , or the deployment you picked, with the Build name and Release version next to it when the deployment has a name of its own and a Build. On narrow windows the name is hidden and only the icon shows. Its tooltip reads **Running on Comfy Cloud** , or **Running on** followed by the deployment. Select it to open the **Run on** menu.

  * **Comfy Cloud** uses Comfy’s own node set and is where the editor starts unless the workspace has a default deployment.
  * Each other row is a deployment in the current workspace. The row starts with the deployment name, or the Build name when the deployment has no name of its own, followed by the Build name or a short deployment ID. On the right it shows **Stopped** or **Starting** while the deployment is not ready, or the Release version when it is ready. When the open workflow runs on only some rows, the list splits into **Compatible builds** and **Incompatible builds** sections.
  * **Workspace default** appears for workspace owners in the default project: on a Team plan when the workspace has deployments or a deleted default, and on other plans only when a default is set or was deleted. Its submenu sets what members without their own pick start on: **Comfy Cloud** or a deployment; other plans only offer **Comfy Cloud**. Changing it reloads this browser when the browser follows the workspace default.
  * **Manage builds** appears when the workspace has deployments and opens the Builds page on the Developer Platform.
  * **Create a custom build** sets up a deployment with your own custom nodes and models. It opens the build editor inside the Comfy Cloud editor when that view is available, and otherwise the **Create a Custom Build** dialog, which leads to the Developer Platform.

A stopped deployment runs no jobs until it is started on the Developer Platform, and a starting deployment runs none until it is ready. The button’s tooltip says so. Picking a deployment reloads the editor, because the node catalog and the custom nodes’ JavaScript are fixed when the editor starts. Your open tabs come back after the reload, and when a workflow has unsaved changes the editor asks whether to save before it switches. Workflows you queue afterwards run on that deployment. A deployment keeps its address while its owner moves it to newer Releases, and the switcher then offers **Reload** so the editor picks up the new nodes. If a pick no longer exists, the switcher falls back to Comfy Cloud. To open the editor on a deployment from a link, use `https://cloud.comfy.org/?workspace=<workspace id>&deployment=<deployment id>`. The link switches to that workspace first when needed, then loads the editor on the deployment. A link is refused when the workspace is not one you can open, or when the deployment is gone or belongs to another workspace, and the editor keeps running what it ran before. The button appears once your workspace’s deployment list loads, and Comfy Cloud offers it only when you are signed in with your account rather than an API key. Without it, the editor runs on Comfy Cloud and deployment links are refused. A workspace with no deployments shows **This workspace has no deployments yet.** in the menu.

### Set the default deployment for a workspace

On a Team plan, workspace owners choose where members start under **Run on → Workspace default** :

  * Select an available deployment to make it the starting point for every member who has not picked one.
  * Select **Comfy Cloud** to clear the default and start those members on Comfy Cloud.

On other plans the submenu only offers **Comfy Cloud** , to clear a default that is already set.

## Run Workflows from your application

When a deployment is **Ready** , see [Running Workflows](https://docs.comfy.org/development/run-workflows/overview) to call it from your application. The [Comfy SDKs](https://docs.comfy.org/development/api-development/sdks) work with Comfy Cloud and with your deployments. A self-hosted ComfyUI needs the [API Proxy](https://docs.comfy.org/development/comfyui-server/api-proxy) to serve Comfy API v2.

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/development/deploy/overview.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/development/deploy/overview)

[Examples](https://docs.comfy.org/development/examples)[Deploy on Comfy Cloud](https://docs.comfy.org/development/deploy/cloud)
