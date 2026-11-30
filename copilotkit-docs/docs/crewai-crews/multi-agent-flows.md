---
url: https://docs.copilotkit.ai/crewai-crews/multi-agent-flows/
title: Multi-Agent Flows
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:39.570059+00:00
---

# Multi-Agent Flows

> Source: https://docs.copilotkit.ai/crewai-crews/multi-agent-flows/

CrewAI Flows

# Multi-Agent Flows

Use multiple agents to orchestrate complex flows.

Copy MarkdownOpen

## What are Multi-Agent Flows?Copy Anchor Link

When building agentic applications, you often want to orchestrate complex flows together that require the coordination of multiple agents. This is traditionally called multi-agent orchestration.

## When should I use this?Copy Anchor Link

As your agentic application grows, delegation of sub-tasks to other agents can help you scale key pieces of your application.

  * Divide context into smaller chunks
  * Delegate sub-tasks to other agents
  * Use a single agent to orchestrate the flow



## How does CopilotKit support this?Copy Anchor Link

Each chat talks to one agent. Set the agent with the `agent` prop on the `CopilotKit` provider:

Copy Text
    
    
    <CopilotKit runtimeUrl="<copilot-runtime-url>" agent="<the-name-of-the-agent>">
      {/* Your application components */}
    </CopilotKit>

Without the `agent` prop, CopilotKit uses the agent named `default`.

To use several agents in one app, give each chat component or `useAgent` hook its own `agentId`.

How is this guide?

GoodBad

[Previous PageExiting the agent loop](https://docs.copilotkit.ai/crewai-crews/advanced/exit-agent)[Next PageSub-agents](https://docs.copilotkit.ai/crewai-crews/multi-agent/subagents)
