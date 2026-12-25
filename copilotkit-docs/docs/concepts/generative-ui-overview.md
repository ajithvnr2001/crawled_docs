---
url: https://docs.copilotkit.ai/concepts/generative-ui-overview/
title: Generative UI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:58.844781+00:00
---

# Generative UI

> Source: https://docs.copilotkit.ai/concepts/generative-ui-overview/

Concepts

# Generative UI

How CopilotKit lets agents drive UI. Learn the primitives it ships, what each one is for, and how to pick the right one.

Copy MarkdownOpen

Generative UI lets your agent decide what appears on the screen. The agent can render a component you built, compose a layout from a catalog, or embed sandboxed UI from an MCP server.

## What CopilotKit shipsCopy Anchor Link

Seven primitives. Each one solves a different problem.

Primitive| What it does  
---|---  
**[Components as Tools](https://docs.copilotkit.ai/generative-ui/tool-based)**|  Register an application component as a frontend tool; the agent calls it and CopilotKit renders it inline with typed inputs.  
**[Tool Call Rendering](https://docs.copilotkit.ai/generative-ui/tool-rendering)**|  Map your agent's existing backend tool calls to custom UI cards showing live status, arguments, and results.  
**[State Rendering](https://docs.copilotkit.ai/generative-ui/state-rendering)**|  Subscribe to the agent's streamed state and re-render UI as values arrive.  
**[Reasoning](https://docs.copilotkit.ai/generative-ui/reasoning)**|  Render the model's reasoning tokens inline as a first-class message type (default card, or fully custom).  
**[A2UI](https://docs.copilotkit.ai/generative-ui/a2ui)**|  Render UI from a declarative schema the agent emits, composed against a catalog you register. Two flavors: [Dynamic Schema](https://docs.copilotkit.ai/generative-ui/a2ui/dynamic-schema) (LLM generates the schema) and [Fixed Schema](https://docs.copilotkit.ai/generative-ui/a2ui/fixed-schema) (you author the schema, agent supplies data).  
**[MCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps)**|  Embed UI that an MCP server ships alongside its tools, rendered in a sandboxed iframe. No frontend renderer required.  
**[Open Generative UI](https://docs.copilotkit.ai/generative-ui/open-generative-ui)**|  The agent generates sandboxed HTML, CSS, and JavaScript that streams live into the chat.  
  
### React APICopy Anchor Link

Use `useComponent` to register a React component as a frontend tool. Use `useRenderTool` when the tool runs on the backend and React only controls how the call appears.

**Prefer to learn by building?** [Build Interactive Agents with Generative UI](https://www.deeplearning.ai/short-courses/build-interactive-agents-with-generative-ui/) is a free DeepLearning.AI short course taught by CopilotKit's CEO. It walks through the Generative UI patterns end-to-end with React, LangChain, and AG-UI.

## Pick oneCopy Anchor Link

Match the row that sounds like your situation:

You want to…| Use  
---|---  
Let the agent render a specific application component you've already built| **[Components as Tools](https://docs.copilotkit.ai/generative-ui/tool-based)**  
Brand the cards CopilotKit draws for your agent's existing backend tools| **[Tool Call Rendering](https://docs.copilotkit.ai/generative-ui/tool-rendering)**  
Update UI as the agent's state changes (progress, drafts, dashboards)| **[State Rendering](https://docs.copilotkit.ai/generative-ui/state-rendering)**  
Surface the model's thinking chain in the chat| **[Reasoning](https://docs.copilotkit.ai/generative-ui/reasoning)**  
Let the agent compose layouts from a catalog you define| **[A2UI](https://docs.copilotkit.ai/generative-ui/a2ui)** : [Fixed Schema](https://docs.copilotkit.ai/generative-ui/a2ui/fixed-schema) if the surface is known, [Dynamic Schema](https://docs.copilotkit.ai/generative-ui/a2ui/dynamic-schema) if it isn't  
Embed someone else's MCP-hosted UI in the chat| **[MCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps)**  
Let the agent generate a complete interactive UI in the chat| **[Open Generative UI](https://docs.copilotkit.ai/generative-ui/open-generative-ui)**  
  
## How the primitives compareCopy Anchor Link

These primitives sit along a spectrum from author-controlled to agent-invented. All of them use the same frontend, runtime, and AG-UI protocol, so you can choose a different primitive for each feature.

  * **Controlled** : you wrote the component; the agent only picks _which_ one to render and _what data_ to pass. Highest predictability, highest engineering cost per capability. _Components as Tools, Tool Call Rendering, State Rendering, Reasoning._
  * **Declarative** : the agent emits a structured spec; the frontend composes from a catalog you registered. Creativity inside a guardrail. _A2UI (Dynamic and Fixed Schema)._
  * **Open-Ended** : the UI is invented outside your app (by an MCP server or by the agent) and you sandbox it. Highest expressive range, hardest to guarantee accessibility / brand / security. _MCP Apps, Open Generative UI._



How is this guide?

GoodBad

[Previous PageArchitecture](https://docs.copilotkit.ai/concepts/architecture)[Next PageWhich Hook for Which Job](https://docs.copilotkit.ai/concepts/which-hook)
