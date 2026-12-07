---
url: https://docs.copilotkit.ai/pydantic-ai/
title: Introduction
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:27.567410+00:00
---

# Introduction

> Source: https://docs.copilotkit.ai/pydantic-ai/

![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)CopilotKit + Pydantic AI

# Bring your Pydantic AI agentsinto any app

CopilotKit is an open-source framework that connects your app to Pydantic AI agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/pydantic-ai/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-pydantic-ai-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/pydantic-ai/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/pydantic-ai/agentic-chat)

Pydantic AI and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with Pydantic AI

Pydantic AI gives you the agent and the types around it: validated tools, typed results and the dependencies you hand in. What it does not give you is the surface. Your users need a place to talk to the agent, a view of the run while it works, and a way to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent calls typed tools as it runs. CopilotKit streams those calls to the browser and renders each one as a React component, instead of leaving the user with a spinner.

[Read the docs](https://docs.copilotkit.ai/pydantic-ai/generative-ui)

### Human-in-the-loop

A frontend tool registered with useHumanInTheLoop renders your own UI, waits for the user's answer, and hands it back to the agent as the tool result.

[Read the docs](https://docs.copilotkit.ai/pydantic-ai/human-in-the-loop)

### Shared state

Your agent carries state between turns. CopilotKit mirrors it into your app and back, so a change from the user and a change from the agent go to the same state.

[Read the docs](https://docs.copilotkit.ai/pydantic-ai/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with Pydantic AI too. [And more](https://docs.copilotkit.ai/pydantic-ai/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the Pydantic AI agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/pydantic-ai/quickstart)

## Connect your agent

Your agent keeps running as its own Python service, with the AGUIAdapter from pydantic_ai.ui.ag_ui in front of it. CopilotKit reaches that service over HTTP, so nothing inside the agent changes.

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    import { HttpAgent } from "@ag-ui/client";
    
    const runtime = new CopilotRuntime({
      agents: {
        my_agent: new HttpAgent({ url: process.env.AGENT_URL! }),
      },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;

[Read the setup guide](https://docs.copilotkit.ai/pydantic-ai/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
