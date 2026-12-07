---
url: https://docs.copilotkit.ai/ms-agent-python/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:27.798685+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/ms-agent-python/quickstart/

# Quickstart

Turn your Microsoft Agent Framework agent into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Microsoft Agent Framework agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An [OpenAI API key](https://platform.openai.com/api-keys) for the .NET starter
  * .NET 9.0 SDK or later, for a .NET agent
  * Python 3.12 or later and [uv](https://docs.astral.sh/uv/), for a Python agent
  * Node.js 20+
  * Your favorite package manager (npm, pnpm, yarn, or bun)



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_microsoft_agent_framework_quickstart_step1&utm_frontend=react&utm_backend=ms-agent-python). You will connect the app after you create it below.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or integrate CopilotKit into your existing Microsoft Agent Framework agent.

Start from scratch

Get started quickly with our ready-to-go starter application.

Use an existing agent

I already have a Microsoft Agent Framework agent and want to add CopilotKit.

### Run our CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest create

The CLI walks you through:

  * **Project name**
  * **CopilotKit Intelligence** : persistent threads and the Inspector. Choose **Yes** for a project that is wired to Intelligence. Choose **No** for a standard Microsoft Agent Framework setup.
  * **Framework** : pick **Microsoft Agent Framework (.NET)** or **Microsoft Agent Framework (Python)**.



### Install dependenciesCopy Anchor Link

The starter includes a `postinstall` script that automatically installs both your npm and agent dependencies.

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install

Manual setup

.NETPython

If you have issues with automatic Python setup, you can manually install the agent dependencies:

Copy Text
    
    
    npm run install:agent
    # or manually:
    cd agent
    uv sync

### Configure your environmentCopy Anchor Link

.NETPython

Create a `.env` file inside the `agent` folder with one of the following configurations:

agent/.env (OpenAI)

Copy Text
    
    
    OPENAI_API_KEY=sk-...your-openai-key-here...
    OPENAI_CHAT_MODEL_ID=gpt-6-luna

agent/.env (Azure OpenAI)

Copy Text
    
    
    AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
    AZURE_OPENAI_CHAT_DEPLOYMENT_NAME=gpt-6-luna
    # Optional when az login is unavailable:
    # AZURE_OPENAI_API_KEY=...

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This will start both the Next.js UI (port 3000) and agent server (port 8000) concurrently.

### Start chattingCopy Anchor Link

Open <http://localhost:3000> and open the sidebar. Send one of these messages, and the agent replies in the sidebar:

  * Can you tell me a joke?
  * Can you help me understand AI?
  * What do you think about .NET?



### Troubleshooting

**Agent Connection Issues**

  * If you see "I'm having trouble connecting to my tools", make sure: 
    * The agent is running on port 8000
    * Your OpenAI API key is set: in .NET user secrets for a .NET agent, or in the `.env` file of a Python agent
    * Both servers started successfully (check terminal output)



**OpenAI API Key Issues**

  * If the .NET agent fails with "OPENAI_API_KEY not found": 

Copy Text
        
        cd agent
        dotnet user-secrets set OPENAI_API_KEY "<your-openai-api-key>"




**.NET SDK Issues**

  * Verify .NET SDK is installed: 

Copy Text
        
        dotnet --version  # Should be 9.0.x or higher

  * Restore packages manually if needed: 

Copy Text
        
        cd agent
        dotnet restore
        dotnet run




**Port Conflicts**

  * If port 8000 is already in use, you can change it in: 
    * .NET agent: `agent/Properties/launchSettings.json` \- Update `applicationUrl`
    * Python agent: `agent/.env` \- Set `AGENT_PORT`
    * Frontend: `.env` \- Set `AGENT_URL` to the new agent URL (read in `src/agent.ts`)



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/ms-agent-python/inspector).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/ms-agent-python/human-in-the-loop)### [Utilize Shared StateLearn how to synchronize your agent's state with your UI's state, and vice versa.](https://docs.copilotkit.ai/ms-agent-python/shared-state)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/ms-agent-python/generative-ui/tool-rendering)### [Add frontend toolsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/ms-agent-python/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/ms-agent-python/build-with-agents)
