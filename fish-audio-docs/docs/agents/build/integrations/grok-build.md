---
url: https://docs.fish.audio/agents/build/integrations/grok-build/
title: Grok Build Integration for Voice Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-30T15:22:52.206615+00:00
---

# Grok Build Integration for Voice Agents - Fish Audio

> Source: https://docs.fish.audio/agents/build/integrations/grok-build/

## On this page

Back to top

  * What the agent can do
  * Before you connect
  * Connect
  * If connecting fails
  * Good to know



Integrations

# Grok Build Integration for Voice Agents

Copy pageCopy page

Let an agent start Grok Build (formerly Cursor) cloud coding tasks, check their progress, and give follow-up instructions

Copy pageCopy page

Connect your Grok Build account and you can start a coding task by phone, ask later how it went, and tell it what to do next.

Cursor is now [Grok Build](https://grok.com/news/cursor-is-now-grok-build). The Fish Audio console still shows the integration as **Cursor** , so look for that name there. Its messages say Cursor too.

## What the agent can do

An “agent” in these tools is a Grok Build cloud agent: one coding task on a repository.

Tool| What it does| Access, default  
---|---|---  
**Launch agent**  
`launch_agent`| Starts a coding task on a repository. It returns at once and does not wait for the work to finish. No pull request is opened automatically.| Writes, off  
**List agents**  
`list_agents`| Lists recent cloud agents, 10 at a time.| Reads, on  
**Get agent**  
`get_agent`| Checks the status of one cloud agent and its latest run.| Reads, on  
**Get agent conversation**  
`get_agent_conversation`| Reads the last 10 messages of a cloud agent.| Reads, off  
**Add agent followup**  
`add_agent_followup`| Starts another run with a new instruction.| Writes, off  
  
These tools act as the owner of the API key: they can start work on any repository the key reaches, and the runs count against that person’s plan. Use them only on an agent that people you trust can call, never on a public one.

Tools that write wait for the caller’s yes by default. See [Choose what the agent may do](https://docs.fish.audio/agents/build/integrations#choose-what-the-agent-may-do).

## Before you connect

You need:

  * **A plan with Cloud Agents** : Premium or higher, Teams, Enterprise, or a legacy paid plan. Free and Plus do not include them. See [Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent).
  * **A connected repository.** An admin of the account connects GitHub, GitLab, Bitbucket, or Azure DevOps, and the owner of the key needs read and write access to the repository.
  * **A personal API key.** Keys that belong to a team or a service account are refused.

To create the key:

1

Open the API Keys page

Open [**API Keys**](https://grok.com/dashboard/api-keys) in the Grok dashboard, pick the **User** tab, and select **New API Key**.

2

Set what it may do

Name the key, choose when it expires, and select the permission to run agents.

3

Copy the secret

It is shown once. See [API keys and service tokens](https://docs.grok.com/build/agents-window/security/api-keys).

## Connect

In the console, open [**Integrations**](https://fish.ai/app/integrations), click **Connect** on **Cursor** , the name the console currently shows for Grok Build, and fill in:

Field| What to enter  
---|---  
**API key**|  The secret you copied.  
**Connection name**|  Optional. Defaults to the key owner’s email address.  
  
Then [give agents access](https://docs.fish.audio/agents/build/integrations#connect-an-account), turn on the tools you want on each agent, and publish.

## If connecting fails

  * **“Cursor rejected this”** : copy the key again, and check on the API Keys page that it has not expired or been deleted.
  * **“Cursor didn’t allow access with these credentials”** : check that the key is a personal one with the permission to run agents, and that your plan includes Cloud Agents.

For other messages, see [If connecting fails](https://docs.fish.audio/agents/build/integrations#if-connecting-fails) in the overview.

## Good to know

  * **Keys expire.** A new key lasts at most a year. Create the next one before then and [replace the token](https://docs.fish.audio/agents/build/integrations#update-credentials). The new key must belong to the same person. Deleting a key stops the cloud agents it launched, so let running tasks finish before you delete the old one.
  * **Repositories are given as URLs.** The agent needs the full `https://` address of a repository, which is hard to say on the phone. List the ones callers may use in the [system prompt](https://docs.fish.audio/agents/build/configuration).
  * **Tasks outlast the call.** The recommended prompt has the agent give the caller the ID of the cloud agent, so they can ask about it in a later call.



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/agents/build/integrations/grok-build.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/agents/build/integrations/grok-build)

[Twilio SMS](https://docs.fish.audio/agents/build/integrations/twilio-sms)[Dynamic Variables](https://docs.fish.audio/agents/build/dynamic-variables)
