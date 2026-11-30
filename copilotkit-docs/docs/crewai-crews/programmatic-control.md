---
url: https://docs.copilotkit.ai/crewai-crews/programmatic-control/
title: Programmatic Control
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:39.041906+00:00
---

# Programmatic Control

> Source: https://docs.copilotkit.ai/crewai-crews/programmatic-control/

# Programmatic Control

Drive agent runs directly from code, with no chat UI required.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Programmatic control is what you reach for when you want to drive an agent run from code rather than from a chat composer: a button, a form, a cron job, a keyboard shortcut, a graph callback. CopilotKit exposes three primitives that cover every triggering pattern:

  * `agent.addMessage(...)`: append a message to the conversation without running the agent. Pair with `copilotkit.runAgent({ agent })` when you want the appended message to kick off a turn.
  * `copilotkit.runAgent({ agent })`: the same entry point `<CopilotChat />` calls internally. Orchestrates frontend tools, follow-up runs, and the subscriber lifecycle.
  * `agent.subscribe(subscriber)`: low-level AG-UI event subscription (`onCustomEvent`, `onRunStartedEvent`, `onRunFinalized`, `onRunFailed`, …). Pairs with `copilotkit.runAgent({ agent, resume })` for standard AG-UI interrupts, or `copilotkit.runAgent({ agent, forwardedProps: { command: { resume, interruptEvent } } })` for the `on_interrupt` custom events that the LangGraph adapter emits, to drive interrupt resolution from arbitrary UI.



## When should I use this?Copy Anchor Link

Use programmatic control when you want to:

  * Trigger agent runs from buttons, forms, or other UI elements
  * Execute specific tools directly from UI interactions (without an LLM turn)
  * Build agent features without a chat window (to build your own chat UI, see [Headless UI](https://docs.copilotkit.ai/headless))
  * Access agent state and results programmatically
  * Create fully custom agent-driven workflows



## Sending a message from codeCopy Anchor Link

The canonical pattern is to append a user message with `agent.addMessage`, then call `copilotkit.runAgent({ agent })`. Use `copilotkit.stopAgent({ agent })` to cancel an in-flight run.

frontend/src/app/agent-trigger.tsx

Copy Text
    
    
    "use client";
    
    import { useAgent, useCopilotKit } from "@copilotkit/react-core/v2";
    
    export function AgentTrigger({ agentId }: { agentId: string }) {
      const { agent } = useAgent({ agentId });
      const { copilotkit } = useCopilotKit();
    
      const run = async () => {
        if (agent.isRunning) return;
    
        agent.addMessage({
          id: crypto.randomUUID(),
          role: "user",
          content: "Summarize the latest sales data",
        });
    
        try {
          await copilotkit.runAgent({ agent });
        } catch (error) {
          console.error("CopilotKit runAgent failed:", error);
        }
      };
    
      return (
        <>
          <button onClick={run} disabled={agent.isRunning}>
            Run agent
          </button>
          <button
            onClick={() => copilotkit.stopAgent({ agent })}
            disabled={!agent.isRunning}
          >
            Stop
          </button>
        </>
      );
    }

Click **Run agent**. The agent's reply arrives in `agent.messages`. To see it, render the last message, for example `agent.messages.at(-1)?.content`.

### `copilotkit.runAgent()` vs `agent.runAgent()`Copy Anchor Link

Both methods trigger the agent, but they operate at different levels:

  * **`copilotkit.runAgent({ agent })`** : the recommended default. Orchestrates the full lifecycle: executes frontend tools, handles follow-up runs, and routes errors through the subscriber system.
  * **`agent.runAgent(options)`** : low-level method on the agent instance. Sends the request to the runtime but does **not** execute frontend tools or chain follow-ups. Reach for this only when you need direct control.



## Subscribing to agent eventsCopy Anchor Link

`agent.subscribe(subscriber)` returns `{ unsubscribe }`. The subscriber object accepts every AG-UI lifecycle callback: `onCustomEvent`, `onRunStartedEvent`, `onRunFinalized`, `onRunFailed`, and the streaming deltas. Use it to drive custom progress UI, forward events to analytics, or catch framework pause/resume events and resolve them with a payload (the pattern below).

## Resolving a LangGraph interrupt from a buttonCopy Anchor Link

The `interrupt-headless` demo resolves the interrupt outside the chat, without `useInterrupt`. A plain hook subscribes to `on_interrupt` custom events, buffers the payload until the run finalizes (so the UI doesn't flash mid-stream), and exposes a `resolve(response)` callback that calls `copilotkit.runAgent({ agent, forwardedProps: { command: { resume, interruptEvent } } })` to unblock the graph:

page.tsx

Copy Text
    
    
    import React, { useEffect, useState } from "react";
    import {
      CopilotKit,
      CopilotChat,
      useConfigureSuggestions,
      useInterrupt,
    } from "@copilotkit/react-core/v2";
    import { generateFallbackSlots } from "../_shared/interrupt-fallback-slots";
    import type { TimeSlot } from "../_shared/interrupt-fallback-slots";
    
    type InterruptPayload = {
      topic?: string;
      attendee?: string;
      slots?: TimeSlot[];
    };
    
    export default function InterruptHeadlessDemo() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent="interrupt-headless">
          <Layout />
        </CopilotKit>
      );
    }
    
    function Layout() {
      const [resolving, setResolving] = useState(false);
      const interruptElement = useInterrupt({
        agentId: "interrupt-headless",
        renderInChat: false,
        render: ({ event, interrupt, resolve }) => {
          const metadata = interrupt?.metadata as
            | { crewai?: { output?: InterruptPayload } }
            | undefined;
          const raw = event.value ?? {};
          const fallback = (typeof raw === "string" ? JSON.parse(raw) : raw) as
            | InterruptPayload
            | { metadata?: { crewai?: { output?: InterruptPayload } } };
          const fallbackPayload: InterruptPayload =
            "metadata" in fallback
              ? (fallback.metadata?.crewai?.output ?? {})
              : (fallback as InterruptPayload);
          const payload: InterruptPayload =
            metadata?.crewai?.output ?? fallbackPayload;
          const resumeAfterPaint = (response: unknown) => {
            setResolving(true);
            requestAnimationFrame(() => {
              // The frame boundary must stay fire-and-forget so React can paint the
              // resolving marker before resume unmounts the interrupt. Re-surface a
              // rejected resume globally instead of letting that failure disappear.
              void resolve(response).then(
                () => setResolving(false),
                (error) => {
                  setResolving(false);
                  queueMicrotask(() => {
                    throw error;
                  });
                },
              );
            });
          };
          return (
            <TimeSlotPopup
              payload={payload}
              onPick={(slot) => {
                resumeAfterPaint({
                  chosen_time: slot.iso,
                  chosen_label: slot.label,
                });
              }}
              onCancel={() => {
                resumeAfterPaint({ cancelled: true });
              }}
            />
          );
        },
      });
    
      useEffect(() => {
        if (interruptElement) {
          setResolving(false);
        }
      }, [interruptElement]);
    
      useConfigureSuggestions({
        suggestions: [
          {
            title: "Book a call with sales",
            message: "Book an intro call with the sales team to discuss pricing.",
          },
          {
            title: "Schedule a 1:1 with Alice",
            message: "Schedule a 1:1 with Alice next week to review Q2 goals.",
          },
        ],
        available: "always",
      });
    
      return (
        <div className="grid h-screen grid-cols-[1fr_420px] bg-[#FAFAFC] dark:bg-background">
          <AppSurface interruptElement={interruptElement} resolving={resolving} />
          <div className="border-l border-[#DBDBE5] bg-white dark:border-border dark:bg-background">
            <CopilotChat agentId="interrupt-headless" className="h-full" />
          </div>
        </div>
      );
    }

The excerpt imports `generateFallbackSlots` and `TimeSlot` from a demo helper that makes sample time slots when the interrupt payload has none. Use your own data in their place.

The resulting `{ pending, resolve }` tuple is pure data; any UI can drive it. The demo itself renders a simple button grid, but the same hook would power a modal, a toast, a sidebar form, or a voice UI. To pause inside the chat instead, see [Human-in-the-Loop](https://docs.copilotkit.ai/human-in-the-loop).

How is this guide?

GoodBad
