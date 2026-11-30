---
url: https://docs.copilotkit.ai/claude-sdk-typescript/
title: Claude Agent SDK (TypeScript)
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:51.068784+00:00
---

# Claude Agent SDK (TypeScript)

> Source: https://docs.copilotkit.ai/claude-sdk-typescript/

CopilotKit + Claude Agent SDK (TypeScript)

# Bring your Claude Agent SDK (TypeScript) agentsinto any app

CopilotKit is an open-source framework that connects your app to Claude Agent SDK (TypeScript) agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/claude-sdk-typescript/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-claude-sdk-typescript-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/claude-sdk-typescript/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/claude-sdk-typescript/agentic-chat)

The Claude Agent SDK and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with Claude Agent SDK (TypeScript)

The Claude Agent SDK gives you the agent loop: tools, context handling, and a session that keeps its history. What it does not give you is the surface. Somewhere for the conversation to happen, a way to show the run while it is running, and a moment for a person to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent calls tools and reports progress as it works. CopilotKit streams those calls to the browser and renders each one as a React component, instead of leaving the user with a spinner.

[Read the docs](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui)

### Human-in-the-loop

The agent calls an approval tool and waits for its result. CopilotKit resolves that tool from the browser once the user decides, and the same Claude run continues with the answer.

[Read the docs](https://docs.copilotkit.ai/claude-sdk-typescript/human-in-the-loop)

### Shared state

Your session carries state across turns on the server. CopilotKit mirrors it into your app and back, so a user edit and an agent write land in the same place.

[Read the docs](https://docs.copilotkit.ai/claude-sdk-typescript/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with the Claude Agent SDK too. [And more](https://docs.copilotkit.ai/claude-sdk-typescript/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the Claude Agent SDK (TypeScript) agent you already run.

Copy Text
    
    
    npx copilotkit@latest init --framework claude-sdk-typescript

[Read the quickstart](https://docs.copilotkit.ai/claude-sdk-typescript/quickstart)

## Connect your agent

Your agent keeps running as its own service, with the AG-UI adapter from @ag-ui/claude-agent-sdk in front of it. CopilotKit reaches that service over HTTP, so nothing inside the agent changes.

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

[Read the setup guide](https://docs.copilotkit.ai/claude-sdk-typescript/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
