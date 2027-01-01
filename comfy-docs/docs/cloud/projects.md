---
url: https://docs.comfy.org/cloud/projects/
title: Comfy Cloud Projects: Switch and Manage Projects in the Editor - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2027-01-01T15:40:26.644405+00:00
---

# Comfy Cloud Projects: Switch and Manage Projects in the Editor - ComfyUI

> Source: https://docs.comfy.org/cloud/projects/

## On this page

Back to top

  * What a project is
  * Switch project
  * Create a project
  * Manage a project
  * What happens inside a project
  * FAQ



Cloud Exclusive

# Comfy Cloud Projects: Switch and Manage Projects in the Editor

Copy pageCopy page

Switch, create, and manage projects in Comfy Cloud: which workflows, runs, and assets each project holds, member roles, limits, and what a project cannot do.

Copy pageCopy page

This is a **Comfy Cloud** feature and is only available in the cloud version. To learn more about Comfy Cloud, see [Comfy Cloud](https://docs.comfy.org/get_started/cloud).

**Preview.** Projects requires a Team or Enterprise plan with Projects turned on for the workspace. Behaviour can change before general availability.

## What a project is

A project groups the work you do in a workspace. Its workflows, jobs, outputs, and uploaded files stay together, and a run only sees assets from the project it runs in. Every workspace has a default project, shown as **Project** with a **Default** badge. Work you did before Projects existed stays there. To pick a project from the SDKs or the CLI instead of the editor, see [Projects](https://docs.comfy.org/development/api-development/projects).

## Switch project

The project switcher sits left of the workflow tabs. Click the project name, then pick a project or type to search. ![The project switcher open, listing the default project and a second project](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/project-switcher.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=319f41ba09d7badd99aad1206d97f5a5) When open workflows have unsaved changes, Comfy Cloud asks before switching: **Save and switch** keeps them, **Switch without saving** discards them. Open tabs stay with each project, so going back to a project restores the tabs you left open there. ![The save before switching dialog with Save and switch and Switch without saving](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/switch-unsaved-workflows.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=0822eb25d979c68bf62089b4cc11af1c)

## Create a project

Start from **Create project** at the bottom of the switcher. The dialog sets:

  * **Name** and **Description**. Leave the name empty to get **Untitled 1** , **Untitled 2** , and so on.
  * **Members** : pick workspace members and give each one **Project admin** , **Editor** , or **Viewer**. Everyone with access to the project can see media uploaded or generated in it, and workspace owners can see project assets.
  * **Run on** : **Comfy cloud** uses shared Cloud infrastructure, while **Own machines only** keeps the project’s runs on your own machines.



## Manage a project

Hover a project in the switcher and click the arrow that appears to open it on the Comfy platform. Project details, members, and roles are managed there.

## What happens inside a project

  * Publishing is unavailable in a project. Switch to the default project before publishing ([Publish a workflow](https://docs.comfy.org/cloud/publish-workflow)).
  * To copy a workflow into another project, use **Copy to project…** in the Workflows panel. The original stays where it is.
  * Deleting a workflow in a project can be undone: contact support within 30 days to restore it.
  * A project is read-only when it is frozen, and when the workspace plan no longer includes projects. You can open the work but not edit or run it.

![The delete workflow dialog in a project, with the 30 day restore notice](https://mintcdn.com/dripart/vC-eTCUC23Sr0OEV/images/cloud/projects/delete-workflow.png?fit=max&auto=format&n=vC-eTCUC23Sr0OEV&q=85&s=b81bd4792b3fa99ed933f9ee98b5909b)

## FAQ

Why is there no project switcher?

Projects needs a Team or Enterprise plan, and it has to be turned on for the workspace. On other plans the editor shows no switcher and every run goes to the workspace’s default project.

Does switching projects delete anything?

No. Each project keeps its own workflows, jobs, and assets. Switching only changes which project you see.

Can I move a workflow to another project?

Yes, with **Copy to project…** in the Workflows panel. The workflow is copied, so the original stays in its project.

Why can I not create a project?

The plan sets how many projects the workspace can keep active. At the limit, the dialog offers an upgrade. A workspace whose plan does not include projects cannot create any.

Last modified on January 1, 2027

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/cloud/projects.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/cloud/projects)

[Workspaces](https://docs.comfy.org/cloud/workspace)[API Keys & Secrets](https://docs.comfy.org/cloud/api-keys-and-secrets)
