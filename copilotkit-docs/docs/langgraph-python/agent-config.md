---
url: https://docs.copilotkit.ai/langgraph-python/agent-config/
title: Agent Config
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:03.634686+00:00
---

# Agent Config

> Source: https://docs.copilotkit.ai/langgraph-python/agent-config/

# Agent Config

Forward typed configuration from your UI into the agent's reasoning loop.

Copy MarkdownOpen

Agent Config Object

DemoCode

[](https://showcase-langgraph-python-production.up.railway.app/demos/agent-config "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/langgraph-python/src/app/demos/agent-config "View the code on GitHub")

Waking up the demo

You have a working agent and want the user to be able to tune how it behaves: tone, expertise level, response length, language, persona. By the end of this guide, your UI will own a typed config object that the agent reads on every run and rebuilds its system prompt from.

## When to use thisCopy Anchor Link

Reach for agent config whenever the agent's behaviour depends on user-controllable settings that don't fit naturally as chat input:

  * **Tone, voice, persona** : "playful", "formal", "casual"
  * **Expertise level** : "beginner", "intermediate", "expert"
  * **Response shape** : short / medium / long, structured / prose, language
  * **Domain switches** : which knowledge base to consult, which tool subset to enable



If the values are a _channel_ the user occasionally tunes (a settings panel, a toolbar of selects), agent config is the right shape. If the values are _content_ the agent should write back to (notes, a document, a plan), use [Shared State](https://docs.copilotkit.ai/langgraph-python/shared-state) instead.

How agent config flows from the UI into the agent's reasoning loop depends on your runtime architecture. Most agents read the config from the context that the UI publishes with `useAgentContext`. The Built-in Agent reads it from `input.forwardedProps`, which the UI sets with the `properties` prop on `<CopilotKit>`.

## How it worksCopy Anchor Link

### Install the LangGraph Python SDKCopy Anchor Link

uvpoetrypipconda

Copy Text
    
    
    uv add copilotkit

### Wire CopilotKit middleware into your graphCopy Anchor Link

Agent config flows from the UI into the agent via `useAgentContext` — the frontend publishes a typed object and `CopilotKitMiddleware` injects it into the model's prompt on every turn. Make sure the middleware is in your `create_agent` call.

agent_config_agent.py

Copy Text
    
    
    graph = create_agent(
        model=ChatOpenAI(reasoning_effort="none", model="gpt-6-luna", temperature=0.4),
        tools=[],
        middleware=[CopilotKitMiddleware()],
        system_prompt=SYSTEM_PROMPT,
    )

Read the resulting config inside your system prompt or a custom middleware — see `src/agents/agent_config_agent.py` for the full rulebook-driven shape used in the showcase.

Agent config is a typed object the frontend owns and publishes to the agent as runtime context. The backend reads that context entry and turns it into a system prompt.

Hold the typed config in React state, then mirror every change into the agent through `useAgentContext`:

frontend/src/app/page.tsx — UI publishes the typed config

Copy Text
    
    
    import { useAgentContext } from "@copilotkit/react-core/v2";
    
    type AgentConfig = { tone: string; expertise: string; responseLength: string };
    
    function ConfigContextRelay({ config }: { config: AgentConfig }) {
      useAgentContext({
        description: "Agent response preferences",
        value: {
          tone: config.tone,
          expertise: config.expertise,
          responseLength: config.responseLength,
        },
      });
      return null;
    }

The framework setup above shows the exact backend bridge for the selected agent. In every framework, the flow is the same: read the latest valid context from the current run and use it to build the system prompt for that turn.

Backend flow

Copy Text
    
    
    config = latestValidConfig(currentRun.context)
    systemPrompt = buildSystemPrompt(config)
    model.invoke(systemPrompt, currentUserRequest)

At the start of every turn, the agent reads the latest config. Then it rebuilds the system prompt and runs the turn.

Change the tone in your UI and send a message. The next reply uses the new tone.

How is this guide?

GoodBad
