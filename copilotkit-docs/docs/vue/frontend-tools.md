---
url: https://docs.copilotkit.ai/vue/frontend-tools/
title: Frontend Tools
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.129284+00:00
---

# Frontend Tools

> Source: https://docs.copilotkit.ai/vue/frontend-tools/

# Frontend Tools

Let your agent interact with and update your application's UI.

Copy MarkdownOpen

## What is this?Copy Anchor Link

A frontend tool is a function that you register in the browser. Your agent can call it, and the function runs in the user's browser. Because the handler runs in the browser, it has direct access to component state, browser APIs, and any third-party UI library the page already uses. That's how an agent can "reach into" the app: update Vue state, trigger animations, read `localStorage`, pop a toast, or steer the user's view.

This page covers the "agent drives the UI" shape of frontend tools. To render a component for a tool call, see [Components as Tools](https://docs.copilotkit.ai/vue/generative-ui/tool-based). To ask the user before a tool runs, see [Human in the Loop](https://docs.copilotkit.ai/vue/human-in-the-loop).

## When should I use this?Copy Anchor Link

Use frontend tools when your agent needs to:

  * Read or modify Vue component state
  * Access browser APIs like `localStorage`, `sessionStorage`, or cookies
  * Trigger UI updates, animations, or transitions
  * Show alerts, toasts, or notifications
  * Interact with third-party frontend libraries



## How it works in codeCopy Anchor Link

Register a frontend tool with `useFrontendTool`. Give it a name, a Zod schema for parameters, and a handler. The agent can then call it like any other tool and your frontend runs it in the browser.

src/components/DashboardAgent.vue

Copy Text
    
    
    <script setup lang="ts">
    import { ref } from "vue";
    import { z } from "zod";
    import { CopilotChat, useFrontendTool } from "@copilotkit/vue/v2";
    
    const severity = ref("all");
    
    useFrontendTool(
      {
        name: "filter_incidents",
        description: "Filter the visible incident list by severity.",
        parameters: z.object({
          severity: z.enum(["all", "sev1", "sev2", "sev3"]),
        }),
        handler: async ({ severity: nextSeverity }) => {
          severity.value = nextSeverity;
          return { applied: true, severity: nextSeverity };
        },
      },
      [severity],
    );
    </script>
    
    <template>
      <p>Current filter: {{ severity }}</p>
      <CopilotChat />
    </template>

The handler receives the parsed, type-safe parameters and can do anything the browser can: update state, call an API, or touch the DOM. Its return value is sent back to the agent as the tool result so the model can reason about what happened.

The second argument is an optional array of Vue watch sources. When one changes, CopilotKit registers the tool again. The handler reads refs when it runs, so it always sees current values.

src/App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotKitProvider } from "@copilotkit/vue/v2";
    import DashboardAgent from "./components/DashboardAgent.vue";
    </script>
    
    <template>
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <DashboardAgent />
      </CopilotKitProvider>
    </template>

Ask the agent to show only sev1 incidents. "Current filter" changes to `sev1`, and the agent replies after it reads the `{ applied: true }` result.

Your agent discovers the name, description, and parameter schema through the runtime connection. Before you ship a tool:

  * Keep the description narrow.
  * Validate the inputs.
  * Ask the user before an action that cannot be undone.
  * Keep privileged changes, secret API calls, and authorization checks on your backend.



For a tool that must wait for a user's answer, use `useHumanInTheLoop` instead.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/frontend-tools)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/frontend-tools)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/frontend-tools)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/frontend-tools)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/frontend-tools)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/frontend-tools)

How is this guide?

GoodBad

[Previous PageHeadless Threads](https://docs.copilotkit.ai/vue/headless-threads)[Next PageComponents as Tools](https://docs.copilotkit.ai/vue/generative-ui/tool-based)
