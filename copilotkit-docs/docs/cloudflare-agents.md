---
url: https://docs.copilotkit.ai/cloudflare-agents/
title: Cloudflare Agents SDK
method: scrapling+scrapegraph
fetched_at: 2026-12-10T17:57:24.551518+00:00
---

# Cloudflare Agents SDK

> Source: https://docs.copilotkit.ai/cloudflare-agents/

![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)CopilotKit + Cloudflare Agents SDK

# Bring your Cloudflare Agents SDK agentsinto any app

CopilotKit is an open-source framework that connects your app to Cloudflare Agents SDK agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, and more.

[Quickstart](https://docs.copilotkit.ai/cloudflare-agents/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-cloudflare-agents-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/cloudflare-agents/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/cloudflare-agents/agentic-chat)

## Build with Cloudflare Agents SDK

The Agents SDK gives you the agent: a class on Workers with a Durable Object for each conversation, where its state lives, and the AI SDK doing the model work. What it does not give you is the surface. Somewhere for the conversation to happen, a way to show the run while it is running, and a moment for a person to step in. Each capability below builds on something your agent already does.

### Generative UI

Your AI SDK tools run in the Worker, and their calls stream to the browser while the model writes them. CopilotKit renders each one as a React component instead of leaving the user with a spinner.

[Read the docs](https://docs.copilotkit.ai/cloudflare-agents/generative-ui/tool-rendering)

### Human-in-the-loop

Put a tool under the AI SDK's tool approval (`toolApproval`, or `needsApproval` on AI SDK v6) and the run pauses before the tool runs. CopilotKit shows the user the call, and the Durable Object makes sure an approved call runs once.

[Read the docs](https://docs.copilotkit.ai/cloudflare-agents/human-in-the-loop)

### Shared state

The agent's state is the thread's state, kept in its Durable Object. Every `this.setState()` streams to the page, and the page's edits are saved back. Your UI and your agent work on the same data.

[Read the docs](https://docs.copilotkit.ai/cloudflare-agents/shared-state)

Frontend tools, app context, state streaming, reasoning, attachments, A2UI and sub-agents work with the Agents SDK too. [And more](https://docs.copilotkit.ai/cloudflare-agents/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the Cloudflare Agents SDK agent you already run.

Copy Text
    
    
    npx copilotkit@latest init --framework cloudflare-agents

[Read the quickstart](https://docs.copilotkit.ai/cloudflare-agents/quickstart)

## Connect your agent

Your agent keeps running in its own Worker, with withAGUI from @ag-ui/cloudflare-agents on the agent class. CopilotKit reaches it over HTTP, and the Worker sends each thread to its own Durable Object.

app/api/copilotkit/route.ts

Copy Text
    
    
    import { HttpAgent } from "@ag-ui/client";
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    import type { NextRequest } from "next/server";
    
    const runtime = new CopilotRuntime({
      agents: {
        assistant: new HttpAgent({
          url: process.env.AGENT_URL ?? "http://localhost:8000/agents/assistant",
        }),
      },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
      mode: "single-route",
    });
    
    export const POST = (req: NextRequest) => handler(req);

[Read the setup guide](https://docs.copilotkit.ai/cloudflare-agents/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
