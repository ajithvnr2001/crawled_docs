---
url: https://docs.copilotkit.ai/google-adk-js/agent-config/
title: Agent Config
method: scrapling+scrapegraph
fetched_at: 2026-12-09T16:20:03.874244+00:00
---

# Agent Config

> Source: https://docs.copilotkit.ai/google-adk-js/agent-config/

# Agent Config

Forward typed configuration from your UI into the agent's reasoning loop.

Copy MarkdownOpen

Not available for ADK JS yet

The code on this page comes from the showcase's `agent-config` demo, and ADK JS doesn't have it yet. See this page for [CopilotKit's Built-in Agent](https://docs.copilotkit.ai/agent-config), [LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/agent-config), [LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/agent-config).

You have a working agent and want the user to be able to tune how it behaves: tone, expertise level, response length, language, persona. By the end of this guide, your UI will own a typed config object that the agent reads on every run and rebuilds its system prompt from.

## When to use thisCopy Anchor Link

Reach for agent config whenever the agent's behaviour depends on user-controllable settings that don't fit naturally as chat input:

  * **Tone, voice, persona** : "playful", "formal", "casual"
  * **Expertise level** : "beginner", "intermediate", "expert"
  * **Response shape** : short / medium / long, structured / prose, language
  * **Domain switches** : which knowledge base to consult, which tool subset to enable



If the values are a _channel_ the user occasionally tunes (a settings panel, a toolbar of selects), agent config is the right shape. If the values are _content_ the agent should write back to (notes, a document, a plan), use [Shared State](https://docs.copilotkit.ai/google-adk-js/shared-state) instead.

How agent config flows from the UI into the agent's reasoning loop depends on your runtime architecture. Most agents read the config from the context that the UI publishes with `useAgentContext`. The Built-in Agent reads it from `input.forwardedProps`, which the UI sets with the `properties` prop on `<CopilotKit>`.

## How it worksCopy Anchor Link

### Build the prompt from the config entryCopy Anchor Link

`useAgentContext` sends the config as a context entry, and `@ag-ui/adk-js` stores the run's context in ADK session state under `AG_UI_CONTEXT_KEY`. An instruction provider runs before every model call: it finds the entry by its `description`, parses the JSON `value`, and turns it into the system prompt for that turn.

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { AG_UI_CONTEXT_KEY } from "@ag-ui/adk-js";
    import { Agent, type ReadonlyContext } from "@google/adk";
    
    type ContextEntry = { description: string; value: string };
    type AgentConfig = { tone: string; expertise: string; responseLength: string };
    
    function readConfig(context: ReadonlyContext): AgentConfig | undefined {
      const entries = context.state.get<ContextEntry[]>(AG_UI_CONTEXT_KEY) ?? [];
      // The latest entry wins when the UI registered more than one.
      const entry = entries
        .filter((e) => e.description === "Agent response preferences")
        .pop();
      if (!entry) return undefined;
      try {
        return JSON.parse(entry.value) as AgentConfig;
      } catch {
        return undefined;
      }
    }
    
    function instruction(context: ReadonlyContext) {
      const config = readConfig(context);
      if (!config) return "You are a helpful assistant.";
      return `You are a helpful assistant.
    Tone: ${config.tone}.
    Assume the user's expertise is ${config.expertise}.
    Keep every answer ${config.responseLength}.`;
    }
    
    const agent = new Agent({
      name: "assistant",
      model: "gemini-3.8-flash",
      instruction,
    });

Register `agent` with `ADKJSAgent`, as in the [quickstart](https://docs.copilotkit.ai/google-adk-js/quickstart). A plain string `instruction` never sees the config: the adapter stores it and does not add it to the prompt.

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
