---
url: https://docs.copilotkit.ai/frontend-tools/
title: Frontend Tools
method: scrapling+scrapegraph
fetched_at: 2026-12-23T09:48:00.505192+00:00
---

# Frontend Tools

> Source: https://docs.copilotkit.ai/frontend-tools/

# Frontend Tools

Let your agent interact with and update your application's UI.

Copy MarkdownOpen

Frontend Tools: In-app Actions

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/frontend-tools "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/frontend-tools "View the code on GitHub")

Waking up the demo

See this in Inspector

Open Inspector on localhost. Go to **Inspect** , then **Frontend Tools**. Your tool and its schema are listed.

More detail: [Inspector](https://docs.copilotkit.ai/inspector).

## What is this?Copy Anchor Link

A frontend tool is a function that you register in the browser. Your agent can call it, and the function runs in the user's browser. Because the handler runs in the browser, it has direct access to component state, browser APIs, and any third-party UI library the page already uses. That's how an agent can "reach into" the app: update React state, trigger animations, read `localStorage`, pop a toast, or steer the user's view.

This page covers the "agent drives the UI" shape of frontend tools. To render a component for a tool call, see [Generative UI](https://docs.copilotkit.ai/generative-ui). To ask the user before a tool runs, see [Human-in-the-loop](https://docs.copilotkit.ai/human-in-the-loop).

## When should I use this?Copy Anchor Link

Use frontend tools when your agent needs to:

  * Read or modify React component state
  * Access browser APIs like `localStorage`, `sessionStorage`, or cookies
  * Trigger UI updates, animations, or transitions
  * Show alerts, toasts, or notifications
  * Interact with third-party frontend libraries



## How it works in codeCopy Anchor Link

### Nothing to wire in config modeCopy Anchor Link

A `BuiltInAgent` built from configuration merges the request's tool definitions into the tool list it hands the model, so the agent declares none of its own. A tool registered with `useFrontendTool`, or a component registered with `useComponent`, reaches the model by name with no extra wiring.

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { BuiltInAgent } from "@copilotkit/runtime/v2";
    
    const builtInAgent = new BuiltInAgent({
      model: "openai:gpt-6-luna",
      prompt: SYSTEM_PROMPT,
    });

Keep the `useComponent` name distinct from every tool in `config.tools`. The runtime layers the configured tools over the forwarded ones, so a shared name resolves to the backend tool and the component never renders.

### In factory mode you pass the tools yourselfCopy Anchor Link

A factory owns the model call, so `BuiltInAgent` ignores `config.tools` and forwards nothing on your behalf. Read the tools off `input` and pass them to the model, or the component never renders.

app/api/copilotkit/factory.ts

Copy Text
    
    
    import {
      BuiltInAgent,
      convertMessagesToVercelAISDKMessages,
      convertToolsToVercelAITools,
    } from "@copilotkit/runtime/v2";
    import { openai } from "@ai-sdk/openai";
    import { streamText } from "ai";
    
    const agent = new BuiltInAgent({
      type: "aisdk",
      factory: ({ input, abortSignal }) =>
        streamText({
          model: openai("gpt-6-luna"),
          messages: convertMessagesToVercelAISDKMessages(input.messages),
          tools: convertToolsToVercelAITools(input.tools),
          abortSignal,
        }),
    });

The factory owns precedence here. Nothing merges the two lists for you, so a backend tool and a `useComponent` registration that share a name is your conflict to resolve. Keep the names distinct.

### Tell the model when to call itCopy Anchor Link

This is the part that is easy to miss. The tool arrives on every run, but a model with no instruction about it will answer in prose and never call it. Name the tool in the prompt and say what it is for.

app/api/copilotkit/prompts.ts

Copy Text
    
    
    export const SYSTEM_PROMPT = `You are a data visualization assistant.
    
    When the user asks for a chart, call \`render_bar_chart\` with a concise
    title and a \`data\` array of \`{label, value}\` items.
    
    If the user names a subject but supplies no numbers, invent plausible
    sample values and render the chart on the first turn. Never reply with a
    clarifying question asking for the data.`;

Register a frontend tool with `useFrontendTool`. Give it a name, a Zod schema for parameters, and a handler. The agent can then call it like any other tool and your frontend runs it in the browser.

page.tsx

Copy Text
    
    
    import React, { useState } from "react";
    import {
      CopilotKit,
      CopilotSidebar,
      useFrontendTool,
    } from "@copilotkit/react-core/v2";
    import { z } from "zod";
    import { Background, DEFAULT_BACKGROUND } from "./background";
    import { useFrontendToolsSuggestions } from "./suggestions";
    
    function Chat() {
      const [background, setBackground] = useState<string>(DEFAULT_BACKGROUND);
    
      useFrontendTool({
        name: "change_background",
        description:
          "Change the page background. Accepts any valid CSS background value — colors, linear or radial gradients, etc.",
        parameters: z.object({
          background: z
            .string()
            .describe("The CSS background value. Prefer gradients."),
        }),
        handler: async ({ background }) => {
          setBackground(background);
          return { status: "success" };
        },
      });

The handler receives the parsed, type-safe parameters and can do anything the browser can: update state, call an API, touch the DOM. Its return value is sent back to the agent as the tool result so the model can reason about what happened.

page.tsx

Copy Text
    
    
        handler: async ({ background }) => {
          setBackground(background);
          return { status: "success" };
        },

Ask the agent to change the background to a blue gradient. The page background changes, and the agent gets `{ status: "success" }` as the tool result.

## Registering a list of toolsCopy Anchor Link

`useFrontendTool` registers one tool per call, so it cannot be called in a loop over a list whose length changes between renders. When the set of tools comes from state, from props, or from a backend response, use [`useFrontendTools`](https://docs.copilotkit.ai/reference/hooks/useFrontendTools) instead. It takes an array and runs a single effect over it, so the array can be empty on one render and hold twenty entries on the next.

Copy Text
    
    
    useFrontendTools(
      reports.map((report) => ({
        name: `open_${report.id}`,
        description: `Open the ${report.title} report`,
        handler: async () => navigate(`/reports/${report.id}`),
      })),
      [navigate],
    );

On each render:

  * A tool that leaves the array is unregistered.
  * A tool that joins the array is registered.
  * A re-render that produces an equal list does not re-register anything.



A description built from your data stays current on its own. The second argument is for values a handler closes over, such as `navigate` above.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/frontend-tools)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/frontend-tools)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/frontend-tools)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/frontend-tools)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/frontend-tools)

How is this guide?

GoodBad

[Previous PageHeadless Threads](https://docs.copilotkit.ai/headless-threads)[Next PageComponents as Tools](https://docs.copilotkit.ai/generative-ui/tool-based)
