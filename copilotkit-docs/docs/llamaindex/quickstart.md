---
url: https://docs.copilotkit.ai/llamaindex/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-29T11:46:10.909440+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/llamaindex/quickstart/

# Quickstart

Turn your LlamaIndex Agents into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your LlamaIndex agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An OpenAI API key
  * Node.js 20+
  * Python 3.10+
  * Your favorite package manager



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_llamaindex_quickstart_step1&utm_frontend=react&utm_backend=llamaindex). You will connect the app after you create it below.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or integrate CopilotKit into your existing LlamaIndex agent.

Start from scratch

Get started quickly with our ready-to-go starter application.

Use an existing agent

I already have a LlamaIndex agent and want to add CopilotKit.

### Run our CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest create

The CLI walks you through:

  * **Project name**
  * **CopilotKit Intelligence** : persistent threads and the Inspector. Choose **Yes** for a project that is wired to Intelligence. Choose **No** for a standard LlamaIndex setup. If you choose **Yes** , the CLI walks you through sign-up.
  * **Framework** : pick **LlamaIndex** when prompted.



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

The starter template uses OpenAI's `gpt-6-luna` by default, but you can modify it to use any language model supported by LlamaIndex.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This will start both the UI and agent servers concurrently.

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Navigate to `localhost:3000` and start prompting it:

Copy Text
    
    
    What tools do you have access to?

Copy Text
    
    
    What do you think about React?

Copy Text
    
    
    Show me some cool things you can do!

### Troubleshooting

  * If the chat cannot connect to the agent, use `0.0.0.0` or `127.0.0.1` instead of `localhost`.
  * If the chat shows a connection error, make sure that the `agent` lines in the `npm run dev` output show `Uvicorn running on http://127.0.0.1:9000`.
  * If the `agent` lines show an OpenAI `AuthenticationError`, make sure that `OPENAI_API_KEY` in `agent/.env` holds a valid key.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/llamaindex/inspector).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/llamaindex/human-in-the-loop)### [Utilize the Shared StateLearn how to synchronize your agent's state with your UI's state, and vice versa.](https://docs.copilotkit.ai/llamaindex/shared-state)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/llamaindex/generative-ui/tool-rendering)### [Add frontend toolsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/llamaindex/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/llamaindex/build-with-agents)
