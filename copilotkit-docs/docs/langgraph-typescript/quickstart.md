---
url: https://docs.copilotkit.ai/langgraph-typescript/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:29.830100+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/langgraph-typescript/quickstart/

# Quickstart

Turn your LangChain agent into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your LangChain agent (built on LangGraph) to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An OpenAI API key
  * Node.js 20+
  * Your favorite package manager
  * (Optional) A LangSmith API key - only required if using an existing LangChain agent



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_langgraph_quickstart_step1&utm_frontend=react&utm_backend=langgraph-typescript). Cloud-hosted setup uses a server-side project API key and does not issue `COPILOTKIT_LICENSE_TOKEN`. You will connect the app after you create it below.

Run Intelligence locally instead

You can also run Intelligence in Docker on your own machine. The CopilotKit CLI sets up the local stack and connects your app to it. Read [Evaluate Intelligence locally](https://docs.copilotkit.ai/langgraph-typescript/intelligence/self-hosting-local) for the steps and the supported preview scope.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or integrate CopilotKit into your existing LangChain agent.

Start from scratch

Get started quickly with our ready-to-go starter application.

Use an existing agent

I already have a LangChain agent and want to add CopilotKit.

### Run our CLICopy Anchor Link

Copy Text
    
    
    npx copilotkit@latest create

The CLI walks you through:

  * **Project name**
  * **CopilotKit Intelligence** : persistent threads and the inspector. Choose **Yes** to scaffold a project pre-wired for the platform (the CLI walks you through sign-up, or you can [create an account](https://dashboard.operations.copilotkit.ai/?utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_cli_prompt) first), or **No** for a standard LangGraph setup.
  * **Framework** : pick **LangChain (Python)** or **LangChain (JavaScript)**.



### Install dependenciesCopy Anchor Link

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install

### Configure your environmentCopy Anchor Link

Copy the example file in the project root. The agent reads this file too, because its `langgraph.json` points at `../.env`.

Copy Text
    
    
    cp .env.example .env

Then add your OpenAI API key to `.env`:

.env

Copy Text
    
    
    OPENAI_API_KEY=your_openai_api_key

Get your [OpenAI API key](https://platform.openai.com/api-keys)

Using Anthropic or Google instead

Both starters (Python and JavaScript) read the model from `COPILOTKIT_AGENT_MODEL` as `<provider>:<model>`. The provider is `openai`, `anthropic` or `google`. The starters already install the Anthropic and Google model packages, so you do not change any code. To use Claude, set these two values in `.env`:

.env

Copy Text
    
    
    ANTHROPIC_API_KEY=your_anthropic_api_key
    COPILOTKIT_AGENT_MODEL=anthropic:claude-sonnet-4-6

Get your [Anthropic API key](https://console.anthropic.com/)

For Google, set `GOOGLE_API_KEY` and use `google:<model>`. `COPILOTKIT_AGENT_MODEL` applies to every model call in the agent.

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

This will start both the UI and agent servers concurrently.

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Try asking it some questions:

Copy Text
    
    
    Can you tell me a joke?

Copy Text
    
    
    Can you help me understand AI?

Copy Text
    
    
    What do you think about React?

### Troubleshooting

**Connection refused from the runtime**

  * Check the port. Without `--port`, the LangGraph CLI listens on `2024`. This guide pins `8123` with `--port 8123`. The `LANGGRAPH_DEPLOYMENT_URL` of the runtime (or its fallback) must name the port that the agent uses.

  * Keep `localhost` in the URL. Do not use a literal IP. The loopback address that reaches the agent depends on the CLI. `0.0.0.0` is a bind-all address for a server, never a valid target in a client URL.

PythonTypeScript

`npx @langchain/langgraph-cli dev` defaults to `--host localhost`. On a dual-stack machine, Node resolves `localhost` to IPv6 and binds `::1` **only**. So `http://localhost:8123` and `http://[::1]:8123` reach it, and the server refuses `http://127.0.0.1:8123`. If you need IPv4, add `--host 127.0.0.1` to the start command.




**"graph is nullish" (TypeScript agents)**

The LangGraph CLI fails to load your graph.

  * Run `npx @langchain/langgraph-cli dev` from the folder that holds `langgraph.json`.
  * Make sure that the export name in `langgraph.json` matches your code. For example, `"sample_agent": "./src/agent.ts:graph"` needs `export const graph = ...` in `src/agent.ts`.
  * Run `npm install` in your agent directory.



**The agent does not answer**

  * Make sure that the `env` field in `langgraph.json` points to your `.env` file.
  * Make sure that `OPENAI_API_KEY` is set in the `.env` file.
  * If you use an existing agent, set your LangSmith API key too.
  * Make sure that the runtime endpoint path matches the `runtimeUrl` in your CopilotKit provider.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/langgraph-typescript/inspector).

## Deploying to AWS?Copy Anchor Link

If you're planning to deploy your LangChain agent to AWS Bedrock AgentCore, see the [AgentCore deploy guide](https://docs.copilotkit.ai/langgraph-typescript/deploy/agentcore).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/langgraph-typescript/human-in-the-loop)### [Utilize Shared StateLearn how to synchronize your agent's state with your UI's state, and vice versa.](https://docs.copilotkit.ai/langgraph-typescript/shared-state)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/tool-rendering)### [Setup frontend actionsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/langgraph-typescript/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/langgraph-typescript/build-with-agents)
