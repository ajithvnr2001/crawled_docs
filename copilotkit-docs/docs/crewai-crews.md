---
url: https://docs.copilotkit.ai/crewai-crews/
title: Introduction
method: scrapling+scrapegraph
fetched_at: 2026-12-08T14:11:40.503172+00:00
---

# Introduction

> Source: https://docs.copilotkit.ai/crewai-crews/

![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CopilotKit + CrewAI Flows

# Bring your CrewAI Flows agentsinto any app

CopilotKit is an open-source framework that connects your app to CrewAI Flows agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/crewai-crews/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-crewai-crews-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/crewai-crews/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/crewai-crews/agentic-chat)

CrewAI and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with CrewAI Flows

CrewAI gives you the flow: steps, state and the crew that works through them. What it does not give you is the surface. Your users need a place to talk to the flow, a view of each step while it runs, and a way to step in. Each capability below builds on something your flow already does.

### Generative UI

Your flow emits state and tool calls as each step completes. CopilotKit streams those to the browser and renders them as React components your users watch update while the flow runs.

[Read the docs](https://docs.copilotkit.ai/crewai-crews/generative-ui)

### Human-in-the-loop

A flow can stop and wait for a person. CopilotKit renders your own UI for that decision and resumes the flow with the answer.

[Read the docs](https://docs.copilotkit.ai/crewai-crews/human-in-the-loop)

### Shared state

Flow state is the one object every step reads and writes. CopilotKit mirrors it into your app and back, so a change from the user and a change from the flow go to the same state.

[Read the docs](https://docs.copilotkit.ai/crewai-crews/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with CrewAI too. [And more](https://docs.copilotkit.ai/crewai-crews/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the CrewAI Flows agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/crewai-crews/quickstart)

## Connect your agent

Your flow keeps running as its own Python service, with the AG-UI bridge from ag_ui_crewai in front of it. CopilotKit reaches that service over HTTP, so nothing inside the flow changes.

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

[Read the setup guide](https://docs.copilotkit.ai/crewai-crews/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
