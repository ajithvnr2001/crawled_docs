---
url: https://docs.copilotkit.ai/concepts/architecture/
title: Architecture
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:58.732293+00:00
---

# Architecture

> Source: https://docs.copilotkit.ai/concepts/architecture/

Concepts

# Architecture

How CopilotKit's pieces fit together

Copy MarkdownOpen

CopilotKit is a three-layer stack (**frontend, runtime, agent**) connected by the open **[AG-UI](https://docs.copilotkit.ai/agentic-protocols/ag-ui)** event protocol. The runtime lives in your own application server, so the only thing between your UI and your agent is a wire format you can inspect.

## The 30-second versionCopy Anchor Link

  * **Frontend.** A framework-native SDK and prebuilt chat components that connect your UI to a running agent.
  * **Runtime.** A request handler mounted in your app server (Next.js, Express, Hono, Bun, Deno, Workers). Brokers auth, tool calls, and the AG-UI stream.
  * **Agent.** Any AG-UI-compatible backend: Built-in, LangChain, Mastra, CrewAI, Pydantic AI, MAF, or your own.
  * **AG-UI** is the wire format: standard event types, transport-agnostic, framework-agnostic. Swap any layer without rewriting the others.



## The three layersCopy Anchor Link

![Architecture diagram: the frontend SDK connects to the Copilot Runtime. The runtime connects to remote endpoints, LangGraph agents, and Copilot Cloud.](https://cdn.copilotkit.ai/docs/copilotkit/images/architecture-diagram.png)

### 1\. FrontendCopy Anchor Link

The application your users interact with. CopilotKit ships framework-native state and tool APIs plus prebuilt components such as `CopilotChat`, `CopilotSidebar`, and `CopilotPopup`. Use a prebuilt chat surface, build a fully custom UI with the headless APIs, or mix the two. To wire all three layers, follow the [Quickstart](https://docs.copilotkit.ai/quickstart).

### 2\. RuntimeCopy Anchor Link

A request handler that mounts inside your application server (Next.js App Router, Express, Hono, Bun, Deno, Cloudflare Workers). The runtime accepts requests from the frontend, mediates auth and tool calls, and forwards work to your agent over AG-UI. For the framework-agnostic path you can instantiate a `BuiltInAgent` in-process and skip an external agent process entirely. See [Copilot Runtime](https://docs.copilotkit.ai/backend/copilot-runtime) for agent routing and setup.

### 3\. AgentCopy Anchor Link

The agent backend you choose: LangChain, Mastra, CrewAI, Pydantic AI, Microsoft Agent Framework, the Built-in Agent, or any custom AG-UI-compatible implementation. The agent runs your prompt, calls tools, emits state, and streams events back to the runtime.

## AG-UI: the protocol bridgeCopy Anchor Link

CopilotKit doesn't lock you into one agent framework. The runtime talks to your agent over **[AG-UI](https://docs.copilotkit.ai/agentic-protocols/ag-ui)** , an open, event-driven protocol that standardizes how agents communicate with applications:

  * **Event-driven** : standard event types (text deltas, tool calls, state snapshots and deltas, reasoning, run lifecycle) stream from the agent through the runtime to the frontend.
  * **Bidirectional** : users send input, agents respond, agents pause for human-in-the-loop input, frontends expose frontend tools the agent can invoke.
  * **Transport-agnostic** : SSE, WebSockets, webhooks, whatever your stack prefers.
  * **Framework-agnostic** : every supported integration ships a thin AG-UI adapter. Switch backends with one line of runtime configuration.



Because AG-UI is a protocol, you can:

  * swap the agent layer without a change to the frontend.
  * run several agent backends side by side.
  * connect any AG-UI-compatible system, such as MCP servers or A2UI components.



## Request flow at a glanceCopy Anchor Link

  1. A user sends a message in your frontend application.
  2. The frontend agent API posts to your runtime endpoint.
  3. Runtime opens an AG-UI session with the configured agent.
  4. Agent emits text, tool calls, and state updates as AG-UI events.
  5. Runtime streams the events back; the frontend renders them in real time.
  6. If the agent calls a frontend tool, the runtime relays the request, your browser handler runs, and the result flows back to the agent.
  7. Threads, persistence, and realtime sync (when configured) are mediated by [CopilotKit Intelligence](https://docs.copilotkit.ai/intelligence/overview), the platform backend that sits beside the runtime.



How is this guide?

GoodBad

[Previous PageVS Code Extension](https://docs.copilotkit.ai/vs-code-extension)[Next PageGenerative UI](https://docs.copilotkit.ai/concepts/generative-ui-overview)
