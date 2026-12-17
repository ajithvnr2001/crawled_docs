---
url: https://docs.comfy.org/agent-tools/in-app-agent-data-privacy/
title: Comfy Agent Data and Privacy - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-17T14:02:08.254217+00:00
---

# Comfy Agent Data and Privacy - ComfyUI

> Source: https://docs.comfy.org/agent-tools/in-app-agent-data-privacy/

## On this page

Back to top

  * The short version
  * Consent
  * What the Agent uses
  * Cloud and local data flow
  * Local Agent traces
  * Chat history and sync
  * Skills and guidance
  * Retention and deletion



Comfy Agent

# Comfy Agent Data and Privacy

Copy pageCopy page

What Comfy Agent sends to Comfy’s service, where chat history lives on local ComfyUI and Comfy Cloud, and how to request deletion.

Copy pageCopy page

## The short version

Comfy Agent uses your message, selected workflow, selected nodes, and attachments. When you work with a local ComfyUI installation, chat history is stored on that machine. Your message and the information needed to answer it are sent through Comfy’s online service. ![Comfy Agent data flow: 1 message, selected workflow, attachments, and personal-skill text, 2 Comfy's online service, 3 workflow execution on Cloud GPUs or your GPU, 4 storage, 5 local Agent traces, 6 no sync between Cloud and a local install](https://mintcdn.com/dripart/PhnRjO6sjGdGlLA6/images/agent_tools/agent_data_flow.png?fit=max&auto=format&n=PhnRjO6sjGdGlLA6&q=85&s=d5239159da84273408fd93bf1936e4f7)

  1. **What the Agent receives** : your message, the selected workflow and nodes, any attachments, and personal-skill text. Every skill’s one-line **When to use** description travels with each message; a skill’s instructions are sent when your request matches or names it.
  2. **Comfy’s online service** : writes the reply from that message and workflow information.
  3. **Where the workflow runs** : Cloud GPUs in Comfy Cloud, your GPU in Comfy Desktop. Partner nodes call their own online providers in both.
  4. **Where the data lives** : Comfy Cloud stores conversations, workflows, and assets. A local install keeps chat history, workflows, and files on your machine.
  5. **Local Agent traces** : traces of turns, model calls, and tool calls go to Comfy, with no prompt or tool text by default.
  6. **No sync** : conversations and personal skills stay where the Agent ran, and the two sides never merge.



## Consent

Comfy Agent shows a **Meet Comfy Agent** notice before first use. The Agent does not run until you accept it.

## What the Agent uses

Data| How it helps  
---|---  
Your message| Tells the Agent what you want to do.  
Selected workflow and nodes| Show which workflow and nodes you want explained or changed.  
Image attachment| Lets the Agent inspect the image and use it in a workflow.  
Video or audio attachment| Lets the Agent read media properties and extract or convert content.  
Workflow and execution errors| Help the Agent explain and fix a failed workflow.  
Personal skill| Supplies reusable instructions.  
  
The [Privacy Policy](https://www.comfy.org/privacy-policy?utm_source=docs) and [Terms of Service](https://www.comfy.org/terms-of-service?utm_source=docs) govern your use of Comfy.

## Cloud and local data flow

Where you use Comfy Agent| What happens  
---|---  
**Comfy Cloud**|  Comfy Cloud stores conversations, workflows, and assets. Your messages are processed by Comfy’s online service, and workflows run on Cloud GPUs.  
**Local ComfyUI in Desktop**|  The local installation stores chat history, workflows, and files. Your messages and relevant workflow information are processed by Comfy’s online service. Local workflow nodes run on your hardware; partner nodes use their online providers.  
  
## Local Agent traces

After you accept the notice, the local Agent sends traces of its turns, model calls, and tool calls to Comfy. This is separate from the Comfy Desktop telemetry setting. By default, these traces do not include prompt or tool text.

## Chat history and sync

Conversations with the Cloud Agent are stored with Comfy Cloud. Conversations with the local Agent are stored on the machine running ComfyUI. The two histories do not sync. This depends on whether you are using Cloud or a local installation, not which application window you open it in.

## Skills and guidance

Personal skills contain instructions you create for the Agent. In Comfy Cloud they are saved to your account. With a local Agent they are saved as files on the machine running ComfyUI. The two do not sync. The Agent uses a skill when your request matches it or you name it, and its instructions are then sent to Comfy’s service with your request. Every personal skill’s one-line **When to use** description travels with each message, whether or not that skill is used. Built-in Agent guidance and skills for external coding agents are separate from your personal Agent skills.

## Retention and deletion

For retention details, see the [Privacy Policy](https://www.comfy.org/privacy-policy?utm_source=docs) and [Data Retention](https://docs.comfy.org/support/data-retention). On Comfy Cloud, delete your account in **Settings** → **User** → **Delete account** ; see [Delete a Comfy account](https://docs.comfy.org/account/delete-account). If the delete button or dialog is unavailable, or you want only your data deleted, contact [support@comfy.org](mailto:support@comfy.org) — as do other builds.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/comfy-org/docs/edit/main/agent-tools/in-app-agent-data-privacy.mdx)[Raise issue](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agent-tools/in-app-agent-data-privacy)

[Agent skills](https://docs.comfy.org/agent-tools/in-app-agent-skills)[Skills for coding agents](https://docs.comfy.org/agent-tools/skills)
