---
url: https://docs.copilotkit.ai/vue/programmatic-control/
title: Programmatic Control
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:55.699288+00:00
---

# Programmatic Control

> Source: https://docs.copilotkit.ai/vue/programmatic-control/

# Programmatic Control

Drive agent runs directly from code, with no chat UI.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Programmatic control is what you reach for when you want to drive an agent run from code rather than from a chat composer: a button, a form, a cron job, a keyboard shortcut, or a graph callback. CopilotKit exposes three primitives that cover every triggering pattern:

  * `agent.addMessage(...)`: append a message to the conversation without running the agent. Pair it with `copilotkit.runAgent({ agent })` when the message starts a turn.
  * `copilotkit.runAgent({ agent })`: the same entry point that `<CopilotChat />` calls internally. It orchestrates frontend tools, follow-up runs, and the subscriber lifecycle. To build your own chat surface on it, see [Headless UI](https://docs.copilotkit.ai/vue/custom-look-and-feel/headless-ui).
  * `agent.subscribe(subscriber)`: low-level AG-UI event subscription (`onCustomEvent`, `onRunStartedEvent`, `onRunFinalized`, `onRunFailed`, and streaming deltas).



## When should I use this?Copy Anchor Link

Use programmatic control when you want to:

  * Trigger agent runs from buttons, forms, or other UI elements
  * Execute specific tools directly from UI interactions without an LLM turn
  * Build agent features without a chat window
  * Access agent state and results programmatically
  * Create fully custom agent-driven workflows



## Sending a message from codeCopy Anchor Link

The canonical pattern is to append a user message with `agent.addMessage`, then call `copilotkit.runAgent({ agent })`. Use `copilotkit.stopAgent({ agent })` to cancel an in-flight run.

src/components/AgentTrigger.vue

Copy Text
    
    
    <script setup lang="ts">
    import { toRaw } from "vue";
    import { useAgent, useCopilotKit } from "@copilotkit/vue/v2";
    
    const { agent } = useAgent({ agentId: "sales" });
    const { copilotkit } = useCopilotKit();
    
    async function run() {
      const current = agent.value;
      if (!current || current.isRunning) return;
    
      current.addMessage({
        id: crypto.randomUUID(),
        role: "user",
        content: "Summarize the latest sales data",
      });
    
      try {
        await copilotkit.value.runAgent({ agent: toRaw(current) });
      } catch (error) {
        console.error("CopilotKit runAgent failed:", error);
      }
    }
    
    function stop() {
      const current = agent.value;
      if (!current) return;
      copilotkit.value.stopAgent({ agent: toRaw(current) });
    }
    </script>
    
    <template>
      <button :disabled="agent?.isRunning" @click="run">Run agent</button>
      <button :disabled="!agent?.isRunning" @click="stop">Stop</button>
    </template>

src/App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotChat, CopilotKitProvider } from "@copilotkit/vue/v2";
    import AgentTrigger from "./components/AgentTrigger.vue";
    </script>
    
    <template>
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <AgentTrigger />
        <CopilotChat agent-id="sales" />
      </CopilotKitProvider>
    </template>

Click **Run agent**. The message and the agent's reply appear in the chat, and **Stop** is enabled while the run is in progress.

### `copilotkit.runAgent()` vs `agent.runAgent()`Copy Anchor Link

Both methods trigger the agent, but they operate at different levels:

  * **`copilotkit.runAgent({ agent })`** : the recommended default. It orchestrates the full lifecycle, executes frontend tools, handles follow-up runs, and routes errors through the subscriber system.
  * **`agent.runAgent(options)`** : a low-level method on the agent instance. It sends the request to the runtime but does **not** execute frontend tools or chain follow-ups. Reach for it only when you need direct control.



## Subscribing to agent eventsCopy Anchor Link

`agent.subscribe(subscriber)` returns `{ unsubscribe }`. The subscriber accepts every AG-UI lifecycle callback: `onCustomEvent`, `onRunStartedEvent`, `onRunFinalized`, `onRunFailed`, and the streaming deltas. Use it to drive progress UI, forward events to analytics, or inspect framework pause/resume events.

Copy Text
    
    
    import { watch } from "vue";
    
    watch(
      agent,
      (current, _previous, onCleanup) => {
        if (!current) return;
        const subscription = current.subscribe({
          onRunStartedEvent: () => console.log("started"),
          onRunFinalized: () => console.log("done"),
          onRunFailed: ({ error }) => console.error(error),
        });
        onCleanup(() => subscription.unsubscribe());
      },
      { immediate: true },
    );

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/programmatic-control)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/programmatic-control)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/programmatic-control)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/programmatic-control)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/programmatic-control)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/programmatic-control)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/programmatic-control)

How is this guide?

GoodBad
