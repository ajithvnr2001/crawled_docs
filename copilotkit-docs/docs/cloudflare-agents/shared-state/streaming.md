---
url: https://docs.copilotkit.ai/cloudflare-agents/shared-state/streaming/
title: State Streaming
method: scrapling+scrapegraph
fetched_at: 2026-12-10T17:57:35.538449+00:00
---

# State Streaming

> Source: https://docs.copilotkit.ai/cloudflare-agents/shared-state/streaming/

Shared state

# State Streaming

Stream partial agent state updates to the UI while a tool call is still running.

Copy MarkdownOpen

State Streaming

DemoCode

[](https://showcase-cloudflare-agents-production.up.railway.app/demos/shared-state-streaming "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/cloudflare-agents/src/app/demos/shared-state-streaming "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

By default, agent state only updates _between_ backend checkpoints, so a long-running tool call (writing a full document, drafting an email) appears to the UI as one big burst at the end. For agent-native apps, that feels broken: users expect to watch the output materialise.

**State streaming** copies one tool argument into an agent state key while the model writes the argument. The UI, subscribed via `useAgent`, re-renders every token.

## When should I use this?Copy Anchor Link

Use state streaming whenever a tool's output is long-form text or a growing structured value and you want the user to see it assemble in real time. Common shapes:

  * A collaborative writing agent that emits a document
  * A research agent that accumulates a list of findings
  * A planning agent that builds up a step-by-step plan



## The backend: one streaming state mappingCopy Anchor Link

The adapter streams a tool call's arguments as `TOOL_CALL_ARGS` events while the model writes them, but it does not copy them into state. To fill the state while the model is still writing, update it from the tool's own AI SDK input callbacks:

  * `onInputStart` runs when the call starts. Reset a buffer there.
  * `onInputDelta` runs with each new chunk of the arguments' JSON. Append it to the buffer, parse the buffer with the AI SDK's `parsePartialJson` (the JSON is unfinished until the call ends), and write the field you want with `this.setState()`.
  * `execute` runs once the arguments are complete. Write the final value if it differs.



Every `this.setState()` during a run streams a `STATE_SNAPSHOT` to the page at once, so the page sees the document grow chunk by chunk, and the Durable Object keeps the final value. The showcase's `write_document` tool does this for its `document` argument.

The backend pattern is always the same: map one streaming tool argument to one shared-state key. Each framework does this in its own way:

  * LangChain Python: `StateStreamingMiddleware` with `StateItem(...)` entries.
  * LangChain TypeScript: `copilotkitCustomizeConfig` with an `emitIntermediateState` mapping.
  * Direct SDK adapters: parse partial tool arguments in the streaming loop, and emit `STATE_SNAPSHOT` whenever the mapped value changes.
  * LlamaIndex and Pydantic AI: there is no per-token mapping. A backend tool sends a state snapshot after each step or tool call instead (see the setup above).



When the LLM streams that argument, CopilotKit writes every partial value into shared state before the tool even finishes executing.

tools.ts

Copy Text
    
    
      // write_document streams the document into state while the model is still
      // writing the call's arguments (shared-state-streaming).
      let documentArgs = "";
    
        write_document: tool({
          description:
            "Write a document for the user. Call this whenever the user asks you to write, draft, or revise any piece of text (a poem, email, essay, summary, etc.). Pass the FULL content as a single string in the `document` argument — the document lives in shared state and the UI renders it live; never paste it into a chat message.",
          inputSchema: z.object({
            document: z
              .string()
              .describe("The full document content as a single string."),
          }),
          onInputStart: () => {
            documentArgs = "";
          },
          // The document reaches the page as the model writes it, not only once
          // the call is complete.
          onInputDelta: async ({ inputTextDelta }) => {
            documentArgs += inputTextDelta;
            const { value } = await parsePartialJson(documentArgs);
            const document = (value as { document?: unknown } | undefined)
              ?.document;
            if (typeof document === "string" && document !== state.get().document) {
              update(state, { document });
            }
          },
          execute: async ({ document }) => {
            // Usually streamed in full already; write only what is still missing.
            if (state.get().document !== document) update(state, { document });
            return "Document written to shared state.";
          },
        }),

A few things to note:

  * The state key must exist in your agent state (`document` in this demo).
  * The tool and argument names must match the exact LLM-facing tool call you want to forward (`write_document.document` here).
  * Streamed values are previews. When the step ends, the state the agent saves replaces them, so save the final value when the tool finishes. On CrewAI, LlamaIndex and Pydantic AI, write the final value to the agent state yourself, or it is overwritten when the step returns.



## The frontend: useAgent + OnStateChangedCopy Anchor Link

The UI side is the same as any other [shared-state](https://docs.copilotkit.ai/cloudflare-agents/shared-state) subscription: `useAgent` with `OnStateChanged` gives you a reactive `agent.state`. Add `OnRunStatusChanged` if you want a "LIVE" / "done" indicator.

page.tsx

Copy Text
    
    
      // Subscribe to BOTH state changes and run-status changes. The former
      // drives the per-token document rerender; the latter toggles the
      // "LIVE" badge when the agent starts / stops.
      const { agent } = useAgent({
        agentId: "shared-state-streaming",
        updates: [UseAgentUpdate.OnStateChanged, UseAgentUpdate.OnRunStatusChanged],
      });

From there, `agent.state.document` is just a string that grows on every token, and `agent.isRunning` tells you whether to show a streaming indicator.

## Try itCopy Anchor Link

Ask the agent to write a short poem. The `document` text grows in your UI while the agent writes. When the run ends, `agent.isRunning` is `false`, so your streaming indicator turns off.

How is this guide?

GoodBad

[Previous PageRender agent state in your app](https://docs.copilotkit.ai/cloudflare-agents/shared-state/rendering-in-app)[Next PageAgent Read-Only Context](https://docs.copilotkit.ai/cloudflare-agents/shared-state/agent-readonly)
