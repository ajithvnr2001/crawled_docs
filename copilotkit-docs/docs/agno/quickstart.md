---
url: https://docs.copilotkit.ai/agno/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:53.335907+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/agno/quickstart/

# Quickstart

Turn your Agno agent into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Agno agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An OpenAI API key
  * Node.js 20+
  * Python 3.12+
  * Your favorite package manager



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_agno_quickstart_step1&utm_frontend=react&utm_backend=agno). You will connect the app after you create it below.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or integrate CopilotKit into your existing Agno agent.

Start from scratch

Get started quickly with our ready-to-go starter application.

Use an existing agent

I already have an Agno agent and want to add CopilotKit.

### Run our CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest create

The CLI walks you through:

  * **Project name**
  * **CopilotKit Intelligence** : persistent threads and the Inspector. Choose **Yes** for a project that is wired to Intelligence. Choose **No** for a standard Agno setup.
  * **Framework** : pick **Agno** when prompted.



### Install dependenciesCopy Anchor Link

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install

### Configure your environmentCopy Anchor Link

Create a `.env` file in your agent directory and add your OpenAI API key:

agent/.env

Copy Text
    
    
    OPENAI_API_KEY=your_openai_api_key

What about other models?

The starter template is configured to use OpenAI's GPT-6 Luna by default, but you can modify it to use any language model supported by Agno.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This will start both the UI and agent servers concurrently.

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Navigate to `localhost:3000` and try asking it some questions:

  * Can you tell me a joke?
  * Can you help me understand AI?
  * What do you think about React?



### Troubleshooting

  * **The chat shows a connection error.** Make sure that the agent runs on port 8000. If it does, use `127.0.0.1` instead of `localhost` in the agent URL of your runtime route.
  * **The agent does not answer.** Make sure that `OPENAI_API_KEY` is set in the environment of the agent.
  * **The frontend build fails with a missing`@ag-ui/agno` module.** Run the install step again in your frontend directory.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/agno/inspector).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/agno/human-in-the-loop)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/agno/generative-ui/tool-rendering)### [Add frontend toolsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/agno/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/agno/build-with-agents)
