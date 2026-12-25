---
url: https://docs.copilotkit.ai/agentic-protocols/
title: Overview
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:00.291181+00:00
---

# Overview

> Source: https://docs.copilotkit.ai/agentic-protocols/

Concepts

# Overview

CopilotKit connects to your agents through the Agentic Protocol of your choice

Copy MarkdownOpen

CopilotKit is fully compatible with three major agentic protocols: AG-UI, MCP, and A2A.

![Agentic Protocols - Venn Diagram](https://docs.copilotkit.ai/images/venn-agentic-light.svg)![Agentic Protocols - Venn Diagram](https://docs.copilotkit.ai/images/venn-agentic-dark.svg)Connection| Protocol| Purpose  
---|---|---  
**Agent ↔ User Interaction**| [**AG-UI**](https://docs.copilotkit.ai/agentic-protocols/ag-ui)  
(Agent-User Interaction Protocol)| The open, event-based standard that connects agents to user-facing applications. It enables real-time, multimodal, interactive experiences.  
**Agent ↔ Tools & Data**| [**MCP**](https://docs.copilotkit.ai/agentic-protocols/mcp)  
(Model Context Protocol)| Open standard that lets agents securely connect to external systems: tools, workflows, and data sources.  
**Agent ↔ Agent**| [**A2A**](https://docs.copilotkit.ai/agentic-protocols/a2a)  
(Agent to Agent)| Defines how agents coordinate and share work across distributed agentic systems.  
**Agent ↔ Generative UI**| **[A2UI](https://docs.copilotkit.ai/generative-ui/a2ui)** (Google)  
**[MCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps)** (MCP Ecosystem)| Declarative, LLM-friendly [generative UI specs](https://docs.copilotkit.ai/generative-ui/tool-based) that define _what_ to render and how to structure agent responses visually. CopilotKit renders A2UI and MCP Apps.  
  
## **Mixing and Matching Protocols** Copy Anchor Link

CopilotKit lets developers connect to any of these protocols **directly or in combination.** CopilotKit can connect to your agent backend through any of these protocols.

![Any Agentic Backend](https://docs.copilotkit.ai/images/any-agentic-backend-light.png)![Any Agentic Backend](https://docs.copilotkit.ai/images/any-agentic-backend-dark.png)

AG-UI middleware connects CopilotKit to A2A agents and MCP servers through one AG-UI agent. See [A2A](https://docs.copilotkit.ai/agentic-protocols/a2a) and [AG-UI middleware](https://docs.copilotkit.ai/agentic-protocols/ag-ui-middleware).

This means that if your host agent connects to subagents using **MCP** or **A2A** , their UI properties can be propagated all the way through to the user-facing application.

![MCP and A2A through AG-UI](https://docs.copilotkit.ai/images/mcp-and-a2a-through-agui-light.png)![MCP and A2A through AG-UI](https://docs.copilotkit.ai/images/mcp-and-a2a-through-agui-dark.png)

How is this guide?

GoodBad

[Previous PageOpen source vs Intelligence](https://docs.copilotkit.ai/concepts/oss-vs-enterprise)[Next PageAG-UI](https://docs.copilotkit.ai/agentic-protocols/ag-ui)
