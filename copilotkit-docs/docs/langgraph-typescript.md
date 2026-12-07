---
url: https://docs.copilotkit.ai/langgraph-typescript/
title: LangChain
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:31.045856+00:00
---

# LangChain

> Source: https://docs.copilotkit.ai/langgraph-typescript/

![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)CopilotKit + LangChain

# Bring your LangChain agentsinto any app

CopilotKit is an open-source framework that connects your app to LangChain agents. Give your agents chat, generative UI, human-in-the-loop, AG-UI Streams, Automatic Learning and more.

[Quickstart](https://docs.copilotkit.ai/langgraph-typescript/quickstart)

ChatAG-UI StreamsAutomatic LearningGenerative UIDeclarative UIHuman-in-the-loopFrontend toolsShared stateHeadless UISub-agents

Chat[](https://showcase-langgraph-typescript-production.up.railway.app/demos/agentic-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/langgraph-typescript/src/app/demos/agentic-chat "View the code on GitHub")

Waking up the demo

Talk to your agent in a ready-made chat interface. [Open in the showcase](https://showcase.copilotkit.ai/react/langgraph-typescript/agentic-chat)

LangChain and CopilotKit running together, in the React frontend. Every demo below is the same integration with one capability turned on.

## Build with LangChain

LangGraph gives you the graph: nodes, edges, one state object, and interrupts that stop a run mid-node. What it does not give you is the surface. Somewhere for the conversation to happen, a way to show the run while it is running, and a moment for a person to step in. Each capability below builds on something your graph already does.

### Generative UI

Your nodes return state updates and tool calls as they run. CopilotKit streams both to the browser by default and renders them as React components your users watch update while the graph works.

[Read the docs](https://docs.copilotkit.ai/langgraph-typescript/generative-ui)

### Human-in-the-loop

A node calls interrupt() and stops mid-execution. CopilotKit catches that event, renders your own UI for the decision, and resumes the graph with the answer.

[Read the docs](https://docs.copilotkit.ai/langgraph-python/human-in-the-loop/useInterrupt)

### Shared state

Your graph carries one state object from node to node. CopilotKit mirrors it into your app and back, so a user edit and a node write land in the same place.

[Read the docs](https://docs.copilotkit.ai/langgraph-typescript/shared-state)

Chat surfaces, headless UI, frontend tools and subagent flows work with LangChain too. [And more](https://docs.copilotkit.ai/langgraph-typescript/build-with-agents)

## Start building

Scaffold a new app with the CLI, or follow the quickstart to connect the LangChain agent you already run.

Copy Text
    
    
    npx copilotkit@latest init

[Read the quickstart](https://docs.copilotkit.ai/langgraph-typescript/quickstart)

## Connect your agent

Your graph stays where it runs today: LangSmith Deployment (formerly LangGraph Platform) or your own FastAPI service. CopilotKit reaches it over AG-UI, so nothing inside the graph changes.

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

[Read the setup guide](https://docs.copilotkit.ai/langgraph-typescript/quickstart)[Bring your LangChain agents to productionAdd persistent threads, observability, and the inspector with CopilotKit Intelligence.Create a free account](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_langgraph_overview&utm_frontend=react&utm_backend=langgraph-typescript)[View on GitHub](https://github.com/CopilotKit/CopilotKit)Start building

How is this guide?

GoodBad
