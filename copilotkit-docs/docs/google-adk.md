---
url: https://docs.copilotkit.ai/google-adk/
title: ADK
method: scrapling+scrapegraph
fetched_at: 2026-12-08T14:12:19.341698+00:00
---

# ADK

> Source: https://docs.copilotkit.ai/google-adk/

![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)CopilotKit + ADK

# Bring your ADK agentsinto any app

CopilotKit is an open-source framework that connects your app to ADK agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/google-adk/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-google-adk-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/google-adk/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/google-adk/agentic-chat)

ADK and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with ADK

ADK gives you the agent: tools, sessions and a runner that serves them. What it does not give you is the surface. Somewhere for the conversation to happen, a way to show the run while it is running, and a moment for a person to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent calls tools and updates session state as it runs. CopilotKit streams both to the browser and renders them as React components your users watch update while the agent works.

[Read the docs](https://docs.copilotkit.ai/google-adk/generative-ui)

### Human-in-the-loop

AGUIToolset() puts frontend tools in reach of your agent. CopilotKit renders the one that asks for a decision, waits for the user's answer, and hands it back as the tool result.

[Read the docs](https://docs.copilotkit.ai/google-adk/human-in-the-loop)

### Shared state

ADK sessions keep state between turns on the server. CopilotKit mirrors it into your app and back, so a user edit and an agent write land in the same place.

[Read the docs](https://docs.copilotkit.ai/google-adk/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with ADK too. [And more](https://docs.copilotkit.ai/google-adk/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the ADK agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/google-adk/quickstart)

## Connect your agent

Your agent keeps running as its own Python service, with the AG-UI bridge from ag_ui_adk in front of it. CopilotKit reaches that service over HTTP, so nothing inside the agent changes.

app/api/copilotkit/route.ts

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

[Read the setup guide](https://docs.copilotkit.ai/google-adk/quickstart)

## Already have Google ADK sessions?Copy Anchor Link

When you add a user-facing app to an existing ADK agent, your users may need to open and continue sessions they started elsewhere. [CopilotKit Intelligence](https://docs.copilotkit.ai/google-adk/intelligence/overview) can import persisted ADK sessions as threads, bringing that history into your CopilotKit app.

The importer supports ADK database session stores and Vertex/Agent Engine session history. In-memory sessions cannot be exported; legacy pickle stores need migration first.

Import the history once. After that, runs that go through CopilotKit sync to Intelligence. If your agent uses a durable session service with enough retention, ADK also keeps saving those runs. This is not a continuous mirror of runs made outside CopilotKit.

[Import and synchronize Google ADK sessions](https://docs.copilotkit.ai/google-adk/threads-import) for source setup, agent mapping, and thread continuity.

[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
