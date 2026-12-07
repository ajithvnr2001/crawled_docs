---
url: https://docs.copilotkit.ai/langgraph-python/deploy-langsmith/
title: LangSmith Deployment
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:31.376090+00:00
---

# LangSmith Deployment

> Source: https://docs.copilotkit.ai/langgraph-python/deploy-langsmith/

LangChain (Python)

# LangSmith Deployment

Deploy your LangChain agent to LangSmith Deployment and connect it to CopilotKit.

Copy MarkdownOpen

[LangSmith Deployment](https://docs.langchain.com/langsmith/deployment) gives your LangGraph and Google ADK agents a managed runtime (serverless by default). It handles scaling, persistence, and the LangGraph Server API. CopilotKit gives those agents a production-ready frontend.

## How it worksCopy Anchor Link

The two connect through **CopilotKit Runtime** , a lightweight server-side layer that sits between your browser and your LangSmith deployment. It's the same runtime you'd use with any CopilotKit-powered agent. It just needs to run server-side so your `LANGSMITH_API_KEY` never reaches the browser.

Copy Text
    
    
    Browser → CopilotKit Runtime → LangSmith deployment → your agent

LangSmith hosts the agent only; there's no frontend-hosting offering. You host the CopilotKit frontend and runtime wherever you already deploy your app (Vercel, your own Node server, etc.) and point the runtime at the LangSmith deployment URL.

## What you getCopy Anchor Link

  * **Chat UI** : prebuilt chat interface, or headless hooks to build your own
  * **Shared state** : bidirectional sync between agent state and your React UI
  * **Generative UI** : render custom components from tool calls in real time
  * **Human-in-the-loop** : let users review, approve, or redirect agent actions
  * **Managed persistence** : thread history and checkpoints live in the LangSmith deployment



## QuickstartCopy Anchor Link

Prerequisites

  * A [LangSmith account](https://smith.langchain.com) on the **Plus plan or above**.
  * A LangSmith API key (`lsv2_...`).
  * The LangGraph CLI.
  * Docker, only for local container builds.
  * For **Google ADK** : **Python 3.11+** , the `deployments-wrap-sdk[google-adk]` package, and a **Google AI API key** if you use Gemini models.



Deployment models

This guide uses **LangSmith Cloud** via the CLI: serverless by default, or `--deployment-type dedicated` for a dedicated deployment. LangSmith also supports self-hosted control plane, hybrid, and standalone-server models; see the [deployment overview](https://docs.langchain.com/langsmith/deployment) to pick one. The CopilotKit wiring below is the same regardless of which model you deploy to.

Choose your starting point

Deploy a new agent to LangSmith from scratch, or connect CopilotKit to an agent you've already deployed.

Deploy a new agent

Scaffold an agent, deploy it to LangSmith, then wire up CopilotKit.

I already have a deployment

I've deployed my agent to LangSmith and have its deployment URL.

### Install the LangGraph CLICopy Anchor Link

The CLI scaffolds a deployable project and pushes it to LangSmith:

Copy Text
    
    
    uv tool install langgraph-cli

### Create your deployable appCopy Anchor Link

A LangSmith deployment is any project that exports a graph via `langgraph.json`.

LangGraphGoogle ADK

Scaffold a new project from the official template:

Copy Text
    
    
    langgraph new ./my-agent --template new-langgraph-project-python

The template ships a `langgraph.json` that already exports a graph:

langgraph.json

Copy Text
    
    
    {
      "$schema": "https://langgra.ph/schema.json",
      "dependencies": ["."],
      "graphs": {
        "agent": "./src/agent/graph.py:graph"
      },
      "env": ".env"
    }

The `graphs` key (`agent` here) is the **graph ID** you'll point CopilotKit at later.

### Add your API keyCopy Anchor Link

Add your LangSmith API key to the project's `.env`. The deploy command reads it automatically:

.env

Copy Text
    
    
    LANGSMITH_API_KEY=lsv2_...

### DeployCopy Anchor Link

Verify locally first

Before deploying, run `langgraph dev` from the project root to serve the graph locally and confirm it starts. This catches import errors, a bad graph export, or (for ADK) a missing `LangsmithSessionService` or model credentials with clearer feedback than a remote build.

From the project root:

Copy Text
    
    
    langgraph deploy --name my-agent

This creates a **serverless** deployment by default. Useful flags:

  * `--deployment-type dedicated`: provision a dedicated (non-serverless) deployment
  * `--name <name>`: set the deployment name (re-running `langgraph deploy` with the same name **updates the existing deployment in place**)



For all `langgraph deploy` commands, see the [LangGraph CLI reference](https://docs.langchain.com/langsmith/cli).

### Get your deployment URLCopy Anchor Link

Where to find the URL

In the [LangSmith UI](https://smith.langchain.com), open **Deployments** in the sidebar, select your deployment, and copy the **API URL** (your deployment URL) from the details view. It looks like `https://<deployment-id>.<region>.langgraph.app`.

### Install CopilotKitCopy Anchor Link

In your frontend app:

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install @copilotkit/react-core @copilotkit/runtime

### Set up CopilotKit RuntimeCopy Anchor Link

CopilotKit Runtime is the server-side layer that connects your frontend to the LangSmith deployment. Create an API route:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
      InMemoryAgentRunner,
    } from "@copilotkit/runtime/v2";
    import { LangGraphAgent } from "@copilotkit/runtime/langgraph";
    
    const runtime = new CopilotRuntime({
      agents: {
        my_agent: new LangGraphAgent({
          deploymentUrl: process.env.LANGGRAPH_DEPLOYMENT_URL!, // your deployment URL
          graphId: "agent", // must match a key in your langgraph.json "graphs"
          langsmithApiKey: process.env.LANGSMITH_API_KEY!,
        }),
      },
      runner: new InMemoryAgentRunner(),
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;

graphId must match langgraph.json

`graphId` is the key from the `graphs` object in your `langgraph.json`: `agent` for the LangGraph template, or whatever you named the ADK graph (e.g. `my_agent`). If it doesn't match, the runtime can't find your graph.

### Add the CopilotKit providerCopy Anchor Link

app/providers.tsx

Copy Text
    
    
    "use client";
    
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    export function Providers({ children }: { children: React.ReactNode }) {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent="my_agent" useSingleEndpoint={false}>
          {children}
        </CopilotKit>
      );
    }

Wrap your app with the provider in `app/layout.tsx`:

app/layout.tsx

Copy Text
    
    
    import { Providers } from "./providers";
    import "@copilotkit/react-core/v2/styles.css";
    
    export default function RootLayout({ children }: { children: React.ReactNode }) {
      return (
        <html lang="en">
          <body>
            <Providers>
              {children}
            </Providers>
          </body>
        </html>
      );
    }

### Run itCopy Anchor Link

Point your app at the deployment and start it. Create `.env.local`:

.env.local

Copy Text
    
    
    LANGGRAPH_DEPLOYMENT_URL=https://<deployment-id>.<region>.langgraph.app
    LANGSMITH_API_KEY=lsv2_...

Then:

Copy Text
    
    
    npm run dev

Add a `<CopilotSidebar />` to any page and open `localhost:3000`. The frontend runs wherever you host it while the agent stays on LangSmith. The `/api/copilotkit` route forwards each call to your deployment using your API key.

Send a message in the sidebar. The agent on LangSmith replies in the chat.

## TroubleshootingCopy Anchor Link

### The runtime can't find my graph / 404 on invoke

Your `graphId` must exactly match a key in the `graphs` object of your deployment's `langgraph.json`. The LangGraph template names it `agent`; an ADK app uses whatever key you set (e.g. `my_agent`). Check the deployment's config in the LangSmith UI if unsure.

### 401 / authentication errors from the deployment

  * Set `LANGSMITH_API_KEY` on the **server** where CopilotKit Runtime runs, not in the browser.
  * Use a key from the same LangSmith workspace as the deployment. The key must start with `lsv2_`.



### langgraph deploy fails or hangs

  * Make sure that your LangSmith account is on the **Plus plan or above**.
  * Make sure that `LANGSMITH_API_KEY` is in `.env`.
  * For local container builds, start Docker and its daemon. On Apple Silicon, also install Docker Buildx.



### My ADK agent won't deploy

ADK agents must be wrapped with `wrap()` from `saf_sdk.adk` and use a `LangsmithSessionService`. The wrapped object has to be exported as a module-level variable that `langgraph.json` points at (e.g. `./agent.py:agent`). See the [Deploy Google ADK agents](https://docs.langchain.com/langsmith/deploy-google-adk) guide.

## What's next?Copy Anchor Link

### [Generative UIRender custom React components directly from your agent's tool calls.](https://docs.copilotkit.ai/langgraph-python/generative-ui/tool-rendering)### [Shared StateSync structured state between your agent and your React UI bidirectionally.](https://docs.copilotkit.ai/langgraph-python/shared-state)

How is this guide?

GoodBad

[Previous PageAWS AgentCore](https://docs.copilotkit.ai/langgraph-python/deploy-agentcore)[Next PageSub-agents](https://docs.copilotkit.ai/langgraph-python/multi-agent/subagents)
