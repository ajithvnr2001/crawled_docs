---
url: https://docs.copilotkit.ai/mastra/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-29T11:46:09.026380+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/mastra/quickstart/

# Quickstart

Turn your Mastra Agents into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Mastra agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An OpenAI API key, or an Anthropic API key if you run the agent on Claude
  * Node.js 20+
  * Your favorite package manager



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_mastra_quickstart_step1&utm_frontend=react&utm_backend=mastra). Cloud-hosted setup uses a server-side project API key and does not issue `COPILOTKIT_LICENSE_TOKEN`. You will connect the app after you create it below.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or integrate CopilotKit into your existing Mastra Agent.

Start from scratch

Get started quickly with our ready-to-go starter application.

Use an existing agent

I already have a Mastra Agent and want to add CopilotKit.

### Run our CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest create

The CLI walks you through:

  * **Project name**
  * **CopilotKit Intelligence** : persistent threads and the inspector. Choose **Yes** to scaffold a project pre-wired for the platform (the CLI walks you through sign-up, or you can [create an account](https://dashboard.operations.copilotkit.ai/?utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_cli_prompt) first), or **No** for a standard Mastra setup.
  * **Framework** : pick **Mastra** when prompted.



### Install dependenciesCopy Anchor Link

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install

### Configure your environmentCopy Anchor Link

Create a `.env` file and add your OpenAI API key:

.env

Copy Text
    
    
    OPENAI_API_KEY=your_openai_api_key

Get your [OpenAI API key](https://platform.openai.com/api-keys)

Running the agent on Anthropic instead

The starter template runs on an OpenAI model, which is why the step above sets `OPENAI_API_KEY`. The starter reads its model from `COPILOTKIT_AGENT_MODEL`. To run it on Claude, add these lines to the same `.env`:

.env

Copy Text
    
    
    ANTHROPIC_API_KEY=your_anthropic_api_key
    COPILOTKIT_AGENT_MODEL=anthropic:claude-sonnet-4-6

Get your [Anthropic API key](https://console.anthropic.com/)

For Gemini, set `COPILOTKIT_AGENT_MODEL=google:<model>` and `GOOGLE_API_KEY`.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This will start both the UI and agent servers concurrently.

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Try asking it some questions:

Copy Text
    
    
    What tools do you have access to?

Copy Text
    
    
    What do you think about React?

Copy Text
    
    
    Show me some cool things you can do!

### Troubleshooting

  * If you're having connection issues, try using `0.0.0.0` or `127.0.0.1` instead of `localhost`
  * Make sure your Mastra agent is running on port 4111, and that `MASTRA_BASE_URL` points at it
  * `curl http://127.0.0.1:4111/api/agents` should list your agent by name
  * Check that your OpenAI API key is correctly set in the `.env` file



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/mastra/inspector).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/mastra/human-in-the-loop)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/mastra/generative-ui/tool-rendering)### [Setup frontend actionsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/mastra/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/mastra/build-with-agents)
