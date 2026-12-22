---
url: https://docs.copilotkit.ai/vue/generative-ui/tool-based/
title: Components as Tools
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.399099+00:00
---

# Components as Tools

> Source: https://docs.copilotkit.ai/vue/generative-ui/tool-based/

Controlled

# Components as Tools

Let your agent render rich Vue components directly in the chat by calling them as tools.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Tool-based Generative UI is the simplest form of Generative UI: you register a Vue component with `useComponent`, and CopilotKit exposes it to the agent as a tool. When the agent calls the tool, CopilotKit renders your component inline in the chat, passing the tool's arguments straight through as typed props.

Unlike [tool rendering](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering), which wraps a real backend tool in a custom UI, tool-based GenUI is the component. There is no handler, no user interaction, no server-side execution. The agent decides when to show it, populates the data, and CopilotKit paints it.

## When should I use this?Copy Anchor Link

Use `useComponent` when you want to:

  * Display rich UI (cards, charts, tables, dashboards) inline in the chat
  * Show structured data the agent has derived from its reasoning
  * Render previews, status indicators, or visual summaries
  * Let the agent present information beyond plain text



For components that need user interaction, see [Human-in-the-loop](https://docs.copilotkit.ai/vue/human-in-the-loop). For operational transparency around a real backend tool, see [Tool rendering](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering).

## How it works in codeCopy Anchor Link

`useComponent` takes a name, a Zod schema for its props, and the component to render. CopilotKit sends that schema to the agent when it registers the frontend tool, and TypeScript infers the component props from it. Runtime arguments are JSON-parsed but are not validated against the schema.

src/components/WeatherCard.vue

Copy Text
    
    
    <script setup lang="ts">
    defineProps<{ city: string; temperature: number; condition: string }>();
    </script>
    
    <template>
      <article>
        <strong>{{ city }}</strong>
        <p>{{ temperature }}° · {{ condition }}</p>
      </article>
    </template>

Vue composables execute during component setup, so the component calling `useComponent` must be a descendant of `CopilotKitProvider`.

src/components/AgentExperience.vue

Copy Text
    
    
    <script setup lang="ts">
    import { z } from "zod";
    import { CopilotChat, useComponent } from "@copilotkit/vue/v2";
    import WeatherCard from "./WeatherCard.vue";
    
    useComponent({
      name: "show_weather",
      description: "Display the weather for one city.",
      parameters: z.object({
        city: z.string(),
        temperature: z.number(),
        condition: z.string(),
      }),
      render: WeatherCard,
    });
    </script>
    
    <template><CopilotChat /></template>

src/App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotKitProvider } from "@copilotkit/vue/v2";
    import AgentExperience from "./components/AgentExperience.vue";
    </script>
    
    <template>
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <AgentExperience />
      </CopilotKitProvider>
    </template>

Ask the agent for the weather in Paris. A weather card with the city, temperature, and condition appears in the chat.

The component itself is ordinary Vue: it reads only its props and can stream in as the agent fills the payload. It doesn't know anything about CopilotKit.

The `name` you pass to `useComponent` is what the agent sees as the tool name. Make it a verb like `render_bar_chart` or `show_weather` so the LLM reliably picks it when the user asks for that visualization.

The model supplies the props, so validate consequential data against application state rather than treating a well-formed card as proof that the values are authorized or current.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/generative-ui/tool-based)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/generative-ui/tool-based)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/generative-ui/tool-based)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/generative-ui/tool-based)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/generative-ui/tool-based)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/generative-ui/tool-based)

How is this guide?

GoodBad

[Previous PageFrontend Tools](https://docs.copilotkit.ai/vue/frontend-tools)[Next PageTool Call Rendering](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering)
