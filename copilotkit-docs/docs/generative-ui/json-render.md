---
url: https://docs.copilotkit.ai/generative-ui/json-render/
title: JSON Render
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:18.495362+00:00
---

# JSON Render

> Source: https://docs.copilotkit.ai/generative-ui/json-render/

Declarative

# JSON Render

Bring your own component library. Have the agent emit a JSON spec and render allowed component types through a typed React registry.

Copy MarkdownOpen

Declarative UI: json-render

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/declarative-json-render "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/declarative-json-render "View the code on GitHub")

Waking up the demo

You have a chat surface and you want the agent to draw a dashboard from a typed JSON spec. By the end of this guide, the agent will emit a `{ root, elements }` object, and [`@json-render/react`](https://www.npmjs.com/package/@json-render/react) will render it through your React component registry.

## When to use thisCopy Anchor Link

  * **Structured UI with a typed contract** where the renderer accepts known component types.
  * **Tolerance for prose preamble + code fences** in the agent's output (the demo's parser handles them).
  * **Cases where you already use json-render** elsewhere or prefer a Zod-described catalog.



If you'd rather have a streaming progressive render than a one-shot JSON render, see the sibling page [Hashbrown](https://docs.copilotkit.ai/generative-ui/hashbrown) for the same scenario with `@hashbrownai/react`.

## FrontendCopy Anchor Link

The demos use `@json-render/react` and `@json-render/core` 0.18.0, with Zod 4 for the catalog. Demos that also use Zod 3 import Zod 4 through the `zod4` package alias.

  1. Copy `catalog.ts` and `registry.tsx`. `catalog.ts` defines component names and Zod prop schemas with `defineCatalog`. `registry.tsx` uses `defineRegistry(catalog, ...)` to bind those names to React components.

  2. Copy `json-render-renderer.tsx`. It parses the assistant content and falls back to the normal assistant message until it can parse a spec:

json-render-renderer.tsx (excerpt)

Copy Text
         
         export function JsonRenderAssistantMessage(
           props: CopilotChatAssistantMessageProps,
         ) {
           const content =
             typeof props.message.content === "string" ? props.message.content : "";
           const spec = useMemo(() => parseSpec(content), [content]);
         
           if (!spec) return <CopilotChatAssistantMessage {...props} />;
         
           return (
             <JSONUIProvider registry={registry}>
               <Renderer
                 spec={spec as unknown as Parameters<typeof Renderer>[0]["spec"]}
                 registry={registry}
               />
             </JSONUIProvider>
           );
         }

  3. Install the renderer in the `assistantMessage` slot of `CopilotChat`:

chat.tsx

Copy Text
         
         <CopilotChat
           messageView={{
             assistantMessage:
               JsonRenderAssistantMessage as unknown as typeof CopilotChatAssistantMessage,
           }}
         />

  4. Tell the agent to answer with one `{ root, elements }` object, as shown in Backend.




The demo's `parseSpec` allowlists component types and checks the basic object shape, but does **not** validate emitted props against the Zod schemas at runtime. Validate props before rendering if you rely on that guarantee.

## BackendCopy Anchor Link

The agent emits a `{ root, elements }` JSON object as the assistant message content. `root` references a top-level element id; `elements` maps each id to a `{ type, props, children }` triple matching the catalog.

example agent output

Copy Text
    
    
    {
      "root": "revenue-card",
      "elements": {
        "revenue-card": {
          "type": "MetricCard",
          "props": { "label": "Total revenue", "value": "$184,302", "trend": "+12%" },
          "children": ["by-region"]
        },
        "by-region": {
          "type": "BarChart",
          "props": {
            "title": "Revenue by region",
            "description": null,
            "data": [
              { "label": "North America", "value": 112000 },
              { "label": "EMEA", "value": 72302 }
            ]
          }
        }
      }
    }

The example uses a `MetricCard` root and its registered `BarChart` child. The renderer tolerates a prose preamble or code fence around the JSON, but the agent prompts ask for plain JSON.

## Comparing the two patternsCopy Anchor Link

JSON Render and [Hashbrown](https://docs.copilotkit.ai/generative-ui/hashbrown) solve the same problem with two different rendering libraries. The agent contract is similar. The React glue, validation strategy, and rendering behavior differ.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/generative-ui/json-render)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/generative-ui/json-render)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/generative-ui/json-render)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/generative-ui/json-render)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/generative-ui/json-render)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui/json-render)

How is this guide?

GoodBad

[Previous PageFixed Schema A2UI](https://docs.copilotkit.ai/generative-ui/a2ui/fixed-schema)[Next PageHashbrown](https://docs.copilotkit.ai/generative-ui/hashbrown)
