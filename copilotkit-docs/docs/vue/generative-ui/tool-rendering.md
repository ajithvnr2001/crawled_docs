---
url: https://docs.copilotkit.ai/vue/generative-ui/tool-rendering/
title: Tool Call Rendering
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.175827+00:00
---

# Tool Call Rendering

> Source: https://docs.copilotkit.ai/vue/generative-ui/tool-rendering/

Controlled

# Tool Call Rendering

Render your agent's tool calls with custom UI components.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Tools are how an LLM invokes predefined, typically-deterministic functions. Tool rendering lets you decide how each of those tool calls appears in the chat. Instead of showing raw JSON, you register a Vue component that draws a branded card for the call (arguments, live status, and the eventual result). This is the **Generative UI** variant CopilotKit calls **tool rendering**.

## When should I use this?Copy Anchor Link

Render tool calls when you want to:

  * Show users exactly what tools the agent is invoking and with what arguments
  * Display live progress indicators while a tool executes
  * Render rich, polished results once a tool completes
  * Give tool-heavy agents a transparent, on-brand chat experience



## Default tool rendering (zero-config)Copy Anchor Link

The simplest entry point is `useDefaultRenderTool()` with no arguments. CopilotKit registers its built-in default renderer as the `*` wildcard: every tool call renders as a status card (tool name, live **Running → Done** state, collapsible arguments/result) without you writing any UI.

Without this composable, CopilotKit has no `*` renderer and tool calls are not shown. The user only sees the assistant's final text summary.

src/components/AgentExperience.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotChat, useDefaultRenderTool } from "@copilotkit/vue/v2";
    
    useDefaultRenderTool();
    </script>
    
    <template><CopilotChat /></template>

## Custom catch-allCopy Anchor Link

Once you want on-brand chrome, pass a `render` component or function to `useDefaultRenderTool`. It's a convenience wrapper around `useRenderTool({ name: "*", ... })`: one wildcard renderer handles every tool call, named or not.

src/components/AgentExperience.vue

Copy Text
    
    
    useDefaultRenderTool({ render: BrandedToolCard });

## Per-tool renderersCopy Anchor Link

The most expressive path is one renderer per tool name. Each renderer receives the tool's parsed arguments, a live `status`, and, once the agent returns, the `result`.

  1. Write the card component:

src/components/WeatherToolCard.vue

Copy Text
         
         <script setup lang="ts">
         defineProps<{
           parameters: { city?: string };
           status: "inProgress" | "executing" | "complete";
           result?: string;
         }>();
         </script>
         
         <template>
           <p v-if="status !== 'complete'">Checking {{ parameters.city ?? "…" }}</p>
           <article v-else>
             <strong>{{ parameters.city }}</strong>
             <pre>{{ result }}</pre>
           </article>
         </template>

  2. Register it with `useRenderTool` in a component:

src/components/AgentExperience.vue

Copy Text
         
         <script setup lang="ts">
         import { z } from "zod";
         import { CopilotChat, useDefaultRenderTool, useRenderTool } from "@copilotkit/vue/v2";
         import WeatherToolCard from "./WeatherToolCard.vue";
         
         useRenderTool({
           name: "get_weather",
           parameters: z.object({ city: z.string() }),
           render: WeatherToolCard,
         });
         
         useDefaultRenderTool(); // wildcard fallback for every other tool
         </script>
         
         <template><CopilotChat /></template>

  3. Mount that component under `CopilotKitProvider`:

src/App.vue

Copy Text
         
         <script setup lang="ts">
         import { CopilotKitProvider } from "@copilotkit/vue/v2";
         import AgentExperience from "./components/AgentExperience.vue";
         </script>
         
         <template>
           <CopilotKitProvider runtime-url="/api/copilotkit"><AgentExperience /></CopilotKitProvider>
         </template>




`parameters` is partial while arguments stream. Read required fields only after the status advances from `inProgress`. The result is a string when status is `complete`; parse it only if your backend deliberately returns a documented serialized shape.

The `name` you pass to `useRenderTool` must match the tool name the agent exposes. That is how CopilotKit routes the call to your component.

Per-tool renderers compose with a catch-all: named renderers claim the "interesting" tools and a wildcard handles everything else. The example registers the built-in wildcard after the named `get_weather` renderer.

If the renderer closes over reactive values, pass Vue watch sources as the second argument:

Copy Text
    
    
    useRenderTool({ name: "get_weather", parameters, render: WeatherToolCard }, [locale]);

## The backend tool definitionCopy Anchor Link

The frontend renderer only sees what the agent sends down. The matching backend must expose a tool named `get_weather`, return structured data, and let the frontend renderer with the same name paint the card. The Vue renderer does not create or execute that backend tool.

Select an AI backend above to see this code example.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/generative-ui/tool-rendering)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/generative-ui/tool-rendering)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/generative-ui/tool-rendering)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/generative-ui/tool-rendering)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/generative-ui/tool-rendering)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/generative-ui/tool-rendering)

How is this guide?

GoodBad

[Previous PageComponents as Tools](https://docs.copilotkit.ai/vue/generative-ui/tool-based)[Next PageMCP Apps](https://docs.copilotkit.ai/vue/generative-ui/mcp-apps)
