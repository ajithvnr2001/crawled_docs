---
url: https://docs.copilotkit.ai/intelligence/channels/
title: Channels
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:57.692399+00:00
---

# Channels

> Source: https://docs.copilotkit.ai/intelligence/channels/

Features

# Channels

Put the agent you already built into Slack or Microsoft Teams. Intelligence owns the connection; your agent stays where it runs.

Copy MarkdownOpen

## OverviewCopy Anchor Link

Channels lets the agent you already built answer in Slack or Microsoft Teams.

![A Slack channel where a person mentions the agent and asks for a chart. The agent replies in the thread with a native bar chart and a short summary.](https://docs.copilotkit.ai/images/cloud-hosted/cloud-hosted-channels-slack.png)

Someone mentions the agent in a channel, it runs with the same tools and context it has in your app, and it replies in the thread with native messages, cards, and charts.

## What Channels doesCopy Anchor Link

  * **One agent, every surface.** The agent process you run for your app also serves Slack and Teams. No second agent, no second prompt, no second set of tools.
  * **Native replies.** Text, buttons, approvals, and charts render as Slack Block Kit or Teams Adaptive Cards. In the screenshot the agent answers a question with a bar chart, not a link.
  * **Conversations that persist.** Each Slack or Teams conversation shares a stable thread id with the agent run, so Intelligence keeps its history and the run appears in Product Analytics like any other.
  * **Identity you control.** Your code maps the Slack or Teams user to your app user, so tools and permissions follow the person, and you decide when a run may use User Memory.



## How it worksCopy Anchor Link

Intelligence sits between the platform and your agent. It holds the Slack or Teams credentials, receives each message event, and delivers the turn to a long-running Channels SDK process that you run. Your process runs the agent over AG-UI and sends the rendered reply back through Intelligence to the thread.

You never hand platform credentials to your agent, and CopilotKit never runs your agent or your tools. The full message path and the split of responsibilities are on the [Channels overview](https://docs.copilotkit.ai/slack).

Slack and Microsoft Teams are generally available on cloud-hosted Intelligence.

## Pick your channel and frameworkCopy Anchor Link

Choose where the agent should answer, then the framework it already runs on. The guide you land on starts from that framework and ends with the agent replying in a channel.

Your channel

SlackTeams

Your agent backend

[CopilotKit](https://docs.copilotkit.ai/slack)[Langchain DeepAgents](https://docs.copilotkit.ai/slack/deepagents)![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)Microsoft Agent Framework[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/slack/mastra)[Claude Agent SDK (Python)](https://docs.copilotkit.ai/slack/claude-sdk-python)[Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/slack/claude-sdk-typescript)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/slack/pydantic-ai)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/slack/ms-agent-harness-dotnet)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/slack/ag2)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/slack/agno)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/slack/llamaindex)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/slack/crewai-crews)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/slack/cloudflare-agents)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/slack/google-antigravity)[OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/slack/openai-agents-python)

## Where to go nextCopy Anchor Link

You want to| Read  
---|---  
Give the agent application actions and context| [Tools and context](https://docs.copilotkit.ai/slack/tools)  
Map Slack or Teams users to your app users| [Identity and Memory](https://docs.copilotkit.ai/slack/identity-and-memory)  
Send cards, charts, and formatted messages| [Rich messages and components](https://docs.copilotkit.ai/slack/rich-messages)  
Add buttons and approval steps| [Interactive messages and approvals](https://docs.copilotkit.ai/slack/interactive)  
Handle slash commands and emoji reactions| [Commands and reactions](https://docs.copilotkit.ai/slack/commands-and-reactions)  
Accept files and images from the conversation| [Files and multimodal input](https://docs.copilotkit.ai/slack/files-and-multimodality)  
See how a channel conversation relates to AG-UI Streams| [Threads and state](https://docs.copilotkit.ai/slack/threads-and-state)  
Make workflow state survive a restart| [Persistence and scaling](https://docs.copilotkit.ai/slack/persistence-and-scaling)  
Read conversation history or keep a transcript| [History and transcripts](https://docs.copilotkit.ai/slack/history-and-transcripts)  
Run the listener in production| [Deploy and operate](https://docs.copilotkit.ai/slack/deploy-and-operate)  
  
How is this guide?

GoodBad

[Previous PageProduct Analytics](https://docs.copilotkit.ai/intelligence/analytics)[Next PageCloud-hosted](https://docs.copilotkit.ai/intelligence/managed-intelligence-platform)
