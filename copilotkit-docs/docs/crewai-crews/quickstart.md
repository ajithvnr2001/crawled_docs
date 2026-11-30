---
url: https://docs.copilotkit.ai/crewai-crews/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:38.893033+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/crewai-crews/quickstart/

# Quickstart

Turn your CrewAI Flows into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your CrewAI agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you need a [CrewAI Flow](https://docs.crewai.com/guides/flows/first-flow). It can run locally or on infrastructure you manage; a CrewAI Enterprise deployment is optional. If you use the CopilotKit CLI path below, the starter creates the Flow integration for you.

The CLI starter also needs:

  * Node.js 20.9+
  * Python 3.10 to 3.13
  * [uv](https://docs.astral.sh/uv/)
  * An OpenAI API key



## Getting startedCopy Anchor Link

### Optional: Set up CopilotKit IntelligenceCopy Anchor Link

[Start cloud-hosted setup](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_crewai_flows_quickstart_step1&utm_frontend=react&utm_backend=crewai-crews) and create or select a project if you want persistent threads and the inspector.

  * The CLI's `init` flow writes the server-side project API key to `.env` as `CPK_INTELLIGENCE_API_KEY`.
  * Cloud-hosted setup does not issue `COPILOTKIT_LICENSE_TOKEN`.
  * You do not need a Copilot Cloud account to run a local CrewAI Flow with CopilotKit.



### How do you want to get started?Copy Anchor Link

Bootstrap with the new CopilotKit CLI (Beta) or code along with us to get started.

Use the CopilotKit CLI (NextJS only)

I have a Next.js application and want to get started quickly.

Code along

I want to deeply understand what's happening under the hood or don't have a Next.js application.

### Run the CLICopy Anchor Link

Run the following command in your Next.js application:

### Don't have a Next.js application?

No problem. Just use `create-next-app` to make one quickly.

Copy Text
    
    
    npx create-next-app@latest

Copy Text
    
    
    npx copilotkit@latest init --framework flows

The starter uses a regular CrewAI Flow.

### Start the appCopy Anchor Link

In the project directory, copy the example environment file:

Copy Text
    
    
    cp .env.example .env

Set `OPENAI_API_KEY` in `.env`. Then install the dependencies and start the app:

Copy Text
    
    
    npm install
    npm run dev

`npm install` also installs the Python dependencies of the Flow with `uv`. `npm run dev` starts the UI and the Flow server.

### Talk to your agentCopy Anchor Link

You've successfully integrated a CrewAI Flow agent chatbot to your application. Depending on the template you chose, you may see some different UI elements. To start, try asking a few questions to your agent.

  * Can you tell me a joke?
  * Can you help me understand AI?
  * What do you think about React?



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/crewai-crews/inspector).

* * *

## What's next?Copy Anchor Link

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/crewai-crews/human-in-the-loop)### [Utilize the Shared StateLearn how to synchronize your agent's state with your UI's state, and vice versa.](https://docs.copilotkit.ai/crewai-crews/shared-state)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/crewai-crews/generative-ui/tool-rendering)### [Setup frontend actionsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/crewai-crews/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/crewai-crews/build-with-agents)
