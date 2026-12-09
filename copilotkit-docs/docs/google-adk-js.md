---
url: https://docs.copilotkit.ai/google-adk-js/
title: ADK JS
method: scrapling+scrapegraph
fetched_at: 2026-12-09T16:20:03.552432+00:00
---

# ADK JS

> Source: https://docs.copilotkit.ai/google-adk-js/

![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)CopilotKit + ADK JS

# Bring your ADK JS agentsinto any app

CopilotKit is an open-source framework that connects your app to ADK JS agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, and more.

[Quickstart](https://docs.copilotkit.ai/google-adk-js/quickstart)

AG-UI StreamsAutomatic Learning

AG-UI Streams[](https://www.loom.com/embed/79817778d29e490c97225127d2f17b3a "Open in a new tab")

Waking up the demo

Keep conversations, UI, and tool activity across sessions.

## Build with ADK JS

ADK JS gives you the agent: tools, sessions and a runner, all in TypeScript. What it does not give you is the surface. Somewhere for the conversation to happen, a way to show the run while it is running, and a moment for a person to step in. Each capability below builds on something your agent already does.

### Generative UI

Your agent calls tools and updates session state as it runs. CopilotKit streams both to the browser and renders them as React components your users watch update while the agent works.

[Read the docs](https://docs.copilotkit.ai/google-adk-js/generative-ui)

### Human-in-the-loop

requestInputTool and requireConfirmation pause the run on the server. CopilotKit renders your component, waits for the user's answer, and resumes the run with it.

[Read the docs](https://docs.copilotkit.ai/google-adk-js/human-in-the-loop)

### Shared state

ADK sessions keep state between turns on the server. CopilotKit mirrors it into your app and back, so a user edit and an agent write land in the same place.

[Read the docs](https://docs.copilotkit.ai/google-adk-js/shared-state)

Chat surfaces, headless UI, frontend tools and multi-agent flows work with ADK JS too. [And more](https://docs.copilotkit.ai/google-adk-js/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the ADK JS agent you already run.

Copy Text
    
    
    npm install @copilotkit/react-core @copilotkit/runtime @ag-ui/adk-js @google/adk

[Read the quickstart](https://docs.copilotkit.ai/google-adk-js/quickstart)

## Connect your agent

Your agent runs inside the CopilotKit runtime: ADKJSAgent from @ag-ui/adk-js wraps it in your API route, so there is no separate agent server.

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    import { ADKJSAgent } from "@ag-ui/adk-js";
    import { Agent, InMemorySessionService } from "@google/adk";
    
    const agent = new Agent({
      name: "assistant",
      model: "gemini-3.8-flash",
      instruction: "Be helpful and fun!",
    });
    
    const runtime = new CopilotRuntime({
      agents: {
        my_agent: new ADKJSAgent({
          appName: "demo_app",
          agent,
          sessionService: new InMemorySessionService(),
          userId: "demo_user",
        }),
      },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;

[Read the setup guide](https://docs.copilotkit.ai/google-adk-js/quickstart)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
