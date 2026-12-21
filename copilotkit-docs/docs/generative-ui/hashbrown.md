---
url: https://docs.copilotkit.ai/generative-ui/hashbrown/
title: Hashbrown
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:18.338011+00:00
---

# Hashbrown

> Source: https://docs.copilotkit.ai/generative-ui/hashbrown/

Declarative

# Hashbrown

Stream a structured sales dashboard through Hashbrown's UI kit and progressive JSON parser.

Copy MarkdownOpen

Declarative UI: Hashbrown

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/declarative-hashbrown "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/declarative-hashbrown "View the code on GitHub")

Waking up the demo

You want a dashboard to appear while the agent is still answering. Hashbrown parses the agent's JSON as it streams and renders each finished component from your UI kit.

## When to use thisCopy Anchor Link

  * **Streaming dashboards** that should appear before the full response arrives.
  * **Agent-authored UI** constrained to components you expose in a UI kit.
  * **Apps already using Hashbrown** for progressive JSON rendering.



For a validated `{ root, elements }` spec that renders as one tree, see [JSON Render](https://docs.copilotkit.ai/generative-ui/json-render). Its agent output and React API are different from Hashbrown's.

## FrontendCopy Anchor Link

The bundled demos pin `@hashbrownai/core` and `@hashbrownai/react` to `0.5.0-beta.4`. The chart components also need `recharts` and `zod`.

  1. Wrap the chat in `HashBrownDashboard`. That provider creates the UI kit once and shares it with the assistant-message renderer.

  2. Register `HashBrownRenderMessage` in the `assistantMessage` slot of `CopilotChat`:

chat.tsx

Copy Text
         
         <CopilotChat
           messageView={{
             assistantMessage:
               HashBrownRenderMessage as unknown as typeof CopilotChatAssistantMessage,
           }}
         />

  3. Tell the agent to answer with one `{ "ui": [...] }` object, as shown in Backend.




The UI kit exposes `metric`, `pieChart`, `barChart`, `dealCard`, and Markdown with their prop schemas. The renderer parses the streamed message against the kit schema and renders what it has so far:

hashbrown-renderer.tsx (excerpt)

Copy Text
    
    
    const { value } = useJsonParser(content, kit.schema);
    if (!value) return null;
    return <div>{kit.render(value)}</div>;

Chart `data` is a JSON-encoded **string**. The chart wrappers parse it before they pass an array to the chart components.

## BackendCopy Anchor Link

The agent sends **one JSON object** as the assistant message, without a Markdown fence or prose before it. Its top-level `ui` array contains component names from the kit. Each component has a `props` object matching its schema. For example:

example assistant message

Copy Text
    
    
    {
      "ui": [
        { "metric": { "props": { "label": "Total Revenue", "value": "$1.2M" } } },
        {
          "pieChart": {
            "props": {
              "title": "Revenue by Segment",
              "data": "[{\"label\":\"Enterprise\",\"value\":600000},{\"label\":\"SMB\",\"value\":400000},{\"label\":\"Startup\",\"value\":200000}]"
            }
          }
        }
      ]
    }

The bundled agents use this envelope and the same component names. The parser can render finished parts of `ui` while the rest of the JSON is still streaming.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/generative-ui/hashbrown)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/generative-ui/hashbrown)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/generative-ui/hashbrown)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/generative-ui/hashbrown)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/generative-ui/hashbrown)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui/hashbrown)

How is this guide?

GoodBad

[Previous PageJSON Render](https://docs.copilotkit.ai/generative-ui/json-render)[Next PageMCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps)
