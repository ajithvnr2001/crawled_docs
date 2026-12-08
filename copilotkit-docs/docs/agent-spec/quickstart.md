---
url: https://docs.copilotkit.ai/agent-spec/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-12-08T14:12:37.442099+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/agent-spec/quickstart/

# Quickstart

Set up Agent Spec + AG‑UI and connect a CopilotKit UI. Includes per‑adapter install steps and a minimal endpoint.

Copy MarkdownOpen

Agent Spec is a specification language that declares the structure of your agents and workflows. You can run an Agent Spec agent on LangGraph or on WayFlow (the Oracle reference framework for Agent Spec). This page connects that agent to a CopilotKit chat.

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Agent Spec agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

  * Node.js 20+
  * Python 3.10 to 3.13



## Getting startedCopy Anchor Link

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_agent_spec_quickstart_step1&utm_frontend=react&utm_backend=agent-spec). You will connect the app after you create or clone it below.

### Choose your starting pointCopy Anchor Link

You can either start fresh with our starter template or connect CopilotKit to an existing Agent Spec agent.

Start from scratch

Get started quickly with our ready-to-go Agent Spec starter.

Use an existing agent

I already have an Agent Spec setup and want to connect CopilotKit UI.

### Install the Agent Spec AG‑UI adapter (backend)Copy Anchor Link

The AG‑UI integration for Agent Spec lives in `ag-ui/integrations/agent-spec/python`. The starter uses it to set up the agent environment. Clone it:

Copy Text
    
    
    # Clone the adapter and move into the Python package
    git clone --depth 1 --filter=blob:none --sparse https://github.com/ag-ui-protocol/ag-ui.git
    cd ag-ui
    git sparse-checkout set integrations/agent-spec/python
    cd integrations/agent-spec/python

Install the extra for the framework that runs your agent:

Copy Text
    
    
    uv sync --extra langgraph                         # for LangGraph
    uv sync --extra wayflow                           # for WayFlow
    uv sync --extra langgraph --extra wayflow         # for both

### Configure your environmentCopy Anchor Link

Copy Text
    
    
    export OPENAI_API_KEY=...
    export OPENAI_MODEL=gpt-6-luna

To use another OpenAI-compatible provider, such as a local vLLM server or Together AI, also set `OPENAI_BASE_URL` to its endpoint.

See the [Agent Spec AG-UI tutorial](https://oracle.github.io/agent-spec/26.1.0/howtoguides/howto_ag_ui.html).

### Scaffold the UICopy Anchor Link

Use our starter repo template: <https://github.com/CopilotKit/with-agent-spec>. It includes an example definition of an Agent Spec agent [here](https://github.com/CopilotKit/with-agent-spec/blob/main/agent/src/agentspec_agent.py). Run the following commands

Go to your root directory

Copy Text
    
    
    # If you are in the path integrations/agent-spec/python, then run the following command to go to root
    cd ../../../../

Clone the starter template

Copy Text
    
    
    git clone https://github.com/CopilotKit/with-agent-spec.git
    cd with-agent-spec
    npx copilotkit@latest project select

`project select` writes the server-side project API key to `.env` as `CPK_INTELLIGENCE_API_KEY`.

### Install DependenciesCopy Anchor Link

Run the following commands to install your dependencies in the start repository

Copy Text
    
    
    pnpm install

### Run your projectCopy Anchor Link

Copy Text
    
    
    pnpm dev
    # or npm run dev / yarn dev / bun dev

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Navigate to `localhost:3000` and try asking it some questions:

  * Can you tell me a joke?
  * Can you help me understand AI?
  * What do you think about React?



### Troubleshooting

  * If the chat shows a connection error, make sure that the agent runs on port 8000.
  * If the connection error stays, use `127.0.0.1` or `0.0.0.0` in place of `localhost` in the agent URL.
  * If the agent does not reply, make sure that `OPENAI_API_KEY` is set in the terminal that runs the agent.
  * If the frontend cannot import `@ag-ui/client`, install the package in your frontend.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/agent-spec/inspector).

## Next stepsCopy Anchor Link

Follow per-adapter tutorials: [LangGraph integration](https://docs.copilotkit.ai/agent-spec/langgraph) and [WayFlow integration](https://docs.copilotkit.ai/agent-spec/wayflow). To bind backend tools to your agent, see "Bind backend tools" on the [LangGraph](https://docs.copilotkit.ai/agent-spec/langgraph#bind-backend-tools) or [WayFlow](https://docs.copilotkit.ai/agent-spec/wayflow#bind-backend-tools) page.

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/agent-spec/build-with-agents)
