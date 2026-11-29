---
url: https://docs.copilotkit.ai/langgraph-python/subgraphs/
title: Subgraphs
method: scrapling+scrapegraph
fetched_at: 2026-11-29T11:46:14.917868+00:00
---

# Subgraphs

> Source: https://docs.copilotkit.ai/langgraph-python/subgraphs/

LangGraph (Python)

# Subgraphs

Use multiple agents as subgraphs in your application.

Copy MarkdownOpen

Sub-Agents

DemoCode

[](https://showcase-langgraph-python-production.up.railway.app/demos/subagents "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/langgraph-python/src/app/demos/subagents "View the code on GitHub")

Waking up the demo

This example demonstrates subgraphs in the [CopilotKit Feature Viewer](https://feature-viewer.copilotkit.ai/langgraph/feature/subgraphs).

## What are Subgraphs?Copy Anchor Link

If your LangGraph graph uses [subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs), CopilotKit streams their state and interrupts to your UI like a single graph.

## How does CopilotKit support this?Copy Anchor Link

CopilotKit supports streaming directly from subgraphs, so nested graphs can emit events in real time just like a single graph.

Using this feature requires no extra steps on the agent side. All you need to do is subscribe to the agent state in your frontend:

Copy Text
    
    
    import { useAgent } from "@copilotkit/react-core/v2";
    
    const { agent } = useAgent({
      agentId: "sample_agent",
    });
    
    // Access agent state as usual - subgraph streaming is handled automatically
    const state = agent.state;

The subgraph nodes will stream as usual, and you can also use `interrupt()` directly from a subgraph.

How is this guide?

GoodBad

[Previous PageConfigurable](https://docs.copilotkit.ai/langgraph-python/configurable)[Next PageGuardrails & DLP](https://docs.copilotkit.ai/langgraph-python/guardrails)
