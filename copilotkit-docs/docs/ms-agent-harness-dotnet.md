---
url: https://docs.copilotkit.ai/ms-agent-harness-dotnet/
title: Introduction
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:28.144004+00:00
---

# Introduction

> Source: https://docs.copilotkit.ai/ms-agent-harness-dotnet/

![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)CopilotKit + Microsoft Agent Framework

# Bring your Microsoft Agent Framework agentsinto any app

CopilotKit is an open-source framework that connects your app to Microsoft Agent Framework agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/ms-agent-harness-dotnet/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-ms-agent-harness-dotnet-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/ms-agent-harness-dotnet/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/ms-agent-harness-dotnet/agentic-chat)

The Microsoft Agent Framework and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with Microsoft Agent Framework

The Microsoft Agent Framework gives you the agent: tools, threads and the host that runs them, in Python or .NET. What it does not give you is the surface. Your users need a place to talk to the agent, a view of the run while it works, and a way to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent calls tools and updates state as it runs. CopilotKit streams both to the browser and renders them as React components your users watch update while the agent works.

[Read the docs](https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui)

### Human-in-the-loop

Your agent can pause for a decision, or call a tool that lives in the browser. CopilotKit renders your own UI for either and resumes the run with the user's answer.

[Read the docs](https://docs.copilotkit.ai/ms-agent-harness-dotnet/human-in-the-loop)

### Shared state

Threads carry state between turns on the server. CopilotKit mirrors it into your app and back. Changes from the user and from the agent go to the same state.

[Read the docs](https://docs.copilotkit.ai/ms-agent-harness-dotnet/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with the Microsoft Agent Framework too. [And more](https://docs.copilotkit.ai/ms-agent-harness-dotnet/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the Microsoft Agent Framework agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/ms-agent-harness-dotnet/quickstart)

## Connect your agent

Your agent keeps running as its own service, with the AG-UI bridge from agent_framework_ag_ui in front of it. CopilotKit reaches that service over HTTP, so nothing inside the agent changes.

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

[Read the setup guide](https://docs.copilotkit.ai/ms-agent-harness-dotnet/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
