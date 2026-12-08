---
url: https://docs.copilotkit.ai/deepagents/
title: Introduction
method: scrapling+scrapegraph
fetched_at: 2026-12-08T14:11:39.295392+00:00
---

# Introduction

> Source: https://docs.copilotkit.ai/deepagents/

CopilotKit + Deep Agents

# Bring your Deep Agents agentsinto any app

CopilotKit is an open-source framework that connects your app to Deep Agents agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/deepagents/quickstart)

AG-UI StreamsAutomatic Learning

AG-UI Streams[](https://www.loom.com/embed/79817778d29e490c97225127d2f17b3a "Open in a new tab")

Waking up the demo

Keep conversations, UI, and tool activity across sessions.

## Build with Deep Agents

Deep Agents gives you a planning agent on LangGraph: subagents, a task list and the state they share. What it does not give you is the surface. Your users need a place to talk to the agent, a view of the plan as it runs, and a way to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent updates its plan and calls tools as it works. CopilotKit streams both to the browser and renders them as React components, so the user watches the task list fill in.

[Read the docs](https://docs.copilotkit.ai/deepagents/generative-ui)

### Human-in-the-loop

A node can interrupt and wait for a person. CopilotKit renders your own UI for that decision and resumes the run with the answer.

[Read the docs](https://docs.copilotkit.ai/deepagents/human-in-the-loop)

### Shared state

The graph carries one state object between subagents. CopilotKit mirrors it into your app and back, so user changes and agent changes go to the same state.

[Read the docs](https://docs.copilotkit.ai/deepagents/shared-state)

Chat surfaces, headless UI, frontend tools and subagent flows work with Deep Agents too. [And more](https://docs.copilotkit.ai/deepagents/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the Deep Agents agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/deepagents/quickstart)

## Connect your agent

Your agent stays where it runs today, on LangSmith Deployment (formerly LangGraph Platform) or your own service. CopilotKit reaches it over AG-UI, so nothing inside the agent changes.

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { CopilotRuntime, createCopilotRuntimeHandler } from "@copilotkit/runtime/v2";
    import { LangGraphAgent } from "@copilotkit/runtime/langgraph";
    
    const runtime = new CopilotRuntime({
      agents: {
        sample_agent: new LangGraphAgent({
          deploymentUrl: process.env.LANGGRAPH_DEPLOYMENT_URL!,
          graphId: "sample_agent",
          langsmithApiKey: process.env.LANGSMITH_API_KEY!,
        }),
      },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;
    export const PATCH = handler;
    export const DELETE = handler;

[Read the setup guide](https://docs.copilotkit.ai/deepagents/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
