---
url: https://docs.copilotkit.ai/crewai-crews/human-in-the-loop/
title: HITL Overview
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:40.347130+00:00
---

# HITL Overview

> Source: https://docs.copilotkit.ai/crewai-crews/human-in-the-loop/

Human-in-the-loop

# HITL Overview

Allow your agent and users to collaborate on complex tasks.

Copy MarkdownOpen

In-Chat Human in the Loop

DemoCode

[](https://showcase-crewai-crews-production.up.railway.app/demos/hitl-in-chat "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/crewai-crews/src/app/demos/hitl-in-chat "View the code on GitHub")

Waking up the demo

See this in Inspector

Open Inspector on localhost. Go to **Inspect** , then **Frontend Tools**. Your tool and its schema are listed.

More detail: [Inspector](https://docs.copilotkit.ai/crewai-crews/inspector).

## What is this?Copy Anchor Link

Human-in-the-loop (HITL) lets an agent pause mid-run to collect input, confirmation, or a choice from the user, then resume with that answer folded back into its reasoning. It's what turns an autonomous workflow into a collaborative one: the agent keeps its context, the user keeps the steering wheel.

## When should I use this?Copy Anchor Link

Use HITL when you need:

  * **Quality control** : a human gate at high-stakes decision points.
  * **Missing input** : the agent needs a value only the user knows, such as a meeting time.
  * **Risky actions** : the agent must get a yes before it sends, pays, or deletes.
  * **Expert input** : the user supplies domain knowledge the model lacks.



## Two patterns for HITL in CopilotKitCopy Anchor Link

CopilotKit ships two complementary ways to pause an agent turn and ask the human something. They look similar from the outside (the chat pauses, a custom component appears, the user answers, the run resumes) but they're wired differently on the backend, and each has its own niche.

Pattern| Who decides to pause?| Backend surface  
---|---|---  
`useHumanInTheLoop`| The **LLM** , by calling a registered client-side tool| A frontend-only tool description (Zod schema + `render`)  
`useInterrupt`| Your **agent code** , at a step that must stop for a person| An interrupt your agent emits, for example LangGraph `interrupt()` or Mastra `suspend()`  
  
**Pick`useHumanInTheLoop`** when the pause is an _agent-initiated_ decision (the model chose to ask the user) and you want the picker UI inlined into the normal tool-call flow.

**Pick`useInterrupt`** when the pause is a checkpoint in your agent code: the code path always requires a human answer, and the server-side contract is an interrupt. On the Built-in Agent, interrupts are temporarily unavailable, so use `useHumanInTheLoop` there.

### Install the CrewAI AG-UI packageCopy Anchor Link

Copy Text
    
    
    pip install ag-ui-crewai litellm

### Give `useHumanInTheLoop` tools to the modelCopy Anchor Link

A Flow makes its own model call, so it must pass the tools itself:

  * Type the Flow on `CopilotKitState`. A tool registered with `useHumanInTheLoop` arrives in `self.state.copilotkit.actions`.
  * Pass the actions as `tools`, inside `copilotkit_stream`, so the tool call reaches the browser as it streams.
  * The run ends when the model calls the tool. After the user answers, CopilotKit runs the Flow again with the answer as the last message, with `role: "tool"`. Read it in the `@start()` step to decide what happens next.



agent.py

Copy Text
    
    
    from typing import Any, cast
    
    from crewai.flow.flow import Flow, listen, start
    from litellm import acompletion
    
    from ag_ui_crewai import CopilotKitState, copilotkit_stream
    
    
    class AgentState(CopilotKitState):
        pass
    
    
    class SampleAgentFlow(Flow[AgentState]):
        @start()
        async def check_for_user_feedback(self):
            if not self.state.messages:
                return
    
            last_message = cast(Any, self.state.messages[-1])
    
            # The result of the useHumanInTheLoop tool (SEND or CANCEL)
            if last_message["role"] == "tool":
                if last_message.get("content") == "SEND":
                    self.state.messages.append({
                        "role": "assistant",
                        "content": "✅ Great! Sending your essay via email.",
                    })
                    return
    
                if last_message.get("content") == "CANCEL":
                    self.state.messages.append({
                        "role": "assistant",
                        "content": "❌ Okay, we can improve the draft. What would you like to change?",
                    })
                    return
    
        @listen(check_for_user_feedback)
        async def chat(self):
            system_message = {
                "role": "system",
                "content": (
                    "You write essays. Use your tools to write an essay; "
                    "don't just write it in plain text."
                ),
            }
    
            response = await copilotkit_stream(
                await acompletion(
                    reasoning_effort="none",
                    allowed_openai_params=["reasoning_effort"],
                    model="openai/gpt-6-luna",
                    messages=[system_message, *self.state.messages],
                    tools=self.state.copilotkit.actions,
                    stream=True,
                )
            )
    
            self.state.messages.append(response.choices[0].message)

### Pause the Flow for `useInterrupt`Copy Anchor Link

To pause at a fixed step in your code instead, decorate the step with CrewAI's `@human_feedback` and the AG-UI feedback provider. The step's return value is the interrupt payload. The listening step receives the user's answer as a `HumanFeedbackResult`.

src/agents/interrupt_flow.py

Copy Text
    
    
    import json
    from typing import Any
    
    from crewai.flow import Flow, HumanFeedbackResult, human_feedback, listen, start
    
    from ag_ui_crewai import CopilotKitState, agui_feedback_provider
    
    
    class InterruptFlow(Flow[CopilotKitState]):
        @start()
        @human_feedback(
            message="Choose a meeting time or cancel the request.",
            llm=None,
            provider=agui_feedback_provider,
        )
        async def request_schedule(self) -> dict[str, Any]:
            # ... call the model, then return what the picker needs:
            return {"topic": topic, "attendee": attendee, "slots": slots}
    
        @listen("request_schedule")
        async def confirm_schedule(self, result: HumanFeedbackResult) -> None:
            feedback_text = result.feedback or ""
            # A cancelled interrupt resumes with an empty feedback string.
            cancelled = not feedback_text.strip()
            feedback = {} if cancelled else json.loads(feedback_text)

Register the endpoint so it emits standard AG-UI interrupts:

src/agent_server.py

Copy Text
    
    
    add_crewai_flow_fastapi_endpoint(
        app,
        interrupt_flow,
        "/interrupt",
        emit_interrupt_outcome=True,
        enable_legacy_on_interrupt_event=False,
    )

For a Conversational Flow, pass these two flags in addition to `conversational=True`. On the frontend, read the payload from `interrupt.metadata.crewai.output`. See `src/agents/interrupt_flow.py` for the full Flow.

## Pattern 1: `useHumanInTheLoop` (tool-based)Copy Anchor Link

Register a HITL tool in your React app with `useHumanInTheLoop`. When the LLM calls that tool, CopilotKit routes the call through your `render` function, which shows a custom component and calls `respond` with the user's answer. The agent sees the answer as the tool result and continues from there.

page.tsx

Copy Text
    
    
    import React from "react";
    import {
      CopilotKit,
      CopilotChat,
      useHumanInTheLoop,
      useConfigureSuggestions,
    } from "@copilotkit/react-core/v2";
    import { z } from "zod";
    import { TimePickerCard, TimeSlot } from "./time-picker-card";
    
    const DEFAULT_SLOTS: TimeSlot[] = [
      { label: "Tomorrow 10:00 AM", iso: "2026-04-19T10:00:00-07:00" },
      { label: "Tomorrow 2:00 PM", iso: "2026-04-19T14:00:00-07:00" },
      { label: "Monday 9:00 AM", iso: "2026-04-21T09:00:00-07:00" },
      { label: "Monday 3:30 PM", iso: "2026-04-21T15:30:00-07:00" },
    ];
    
    export default function HitlInChatDemo() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent="hitl-in-chat">
          <div className="flex justify-center items-center h-screen w-full">
            <div className="h-full w-full max-w-4xl">
              <Chat />
            </div>
          </div>
        </CopilotKit>
      );
    }
    
    function Chat() {
      useConfigureSuggestions({
        suggestions: [
          {
            title: "Book a call with sales",
            message:
              "Please book an intro call with the sales team to discuss pricing.",
          },
          {
            title: "Schedule a 1:1 with Alice",
            message: "Schedule a 1:1 with Alice next week to review Q2 goals.",
          },
        ],
        available: "always",
      });
    
      useHumanInTheLoop({
        agentId: "hitl-in-chat",
        name: "book_call",
        description:
          "Ask the user to pick a time slot for a call. The picker UI presents fixed candidate slots; the user's choice is returned to the agent.",
        parameters: z.object({
          topic: z
            .string()
            .describe("What the call is about (e.g. 'Intro with sales')"),
          attendee: z
            .string()
            .describe("Who the call is with (e.g. 'Alice from Sales')"),
        }),
        render: ({ args, status, respond }: any) => (
          <TimePickerCard
            topic={args?.topic ?? "a call"}
            attendee={args?.attendee}
            slots={DEFAULT_SLOTS}
            status={status}
            onSubmit={(result) => respond?.(result)}
          />
        ),
      });

The sample imports `TimePickerCard` from its own file. The card renders the slots and calls `onSubmit` with the user's choice. These are its props:

time-picker-card.tsx

Copy Text
    
    
    export interface TimePickerCardProps {
      topic: string;
      attendee?: string;
      slots: TimeSlot[];
      status: TimePickerStatus;
      onSubmit: (
        result: { chosen_time: string; chosen_label: string } | { cancelled: true },
      ) => void;
    }

Each slot button calls `onSubmit({ chosen_time: s.iso, chosen_label: s.label })`. The "None of these work" button calls `onSubmit({ cancelled: true })`. The full file is in the Code view of the demo at the top of this page.

The picker UI is fed a static list of candidate slots. This is just data the demo page owns, so you can swap in real availability, a calendar API, or anything else:

page.tsx

Copy Text
    
    
    import React from "react";
    import {
      CopilotKit,
      CopilotChat,
      useHumanInTheLoop,
      useConfigureSuggestions,
    } from "@copilotkit/react-core/v2";
    import { z } from "zod";
    import { TimePickerCard, TimeSlot } from "./time-picker-card";
    
    const DEFAULT_SLOTS: TimeSlot[] = [
      { label: "Tomorrow 10:00 AM", iso: "2026-04-19T10:00:00-07:00" },
      { label: "Tomorrow 2:00 PM", iso: "2026-04-19T14:00:00-07:00" },
      { label: "Monday 9:00 AM", iso: "2026-04-21T09:00:00-07:00" },
      { label: "Monday 3:30 PM", iso: "2026-04-21T15:30:00-07:00" },
    ];

## Pattern 2: `useInterrupt` (agent-paused)Copy Anchor Link

With an interrupt, your agent code enforces the pause, for example with LangGraph's `interrupt()`:

  1. A node calls `interrupt({...})`, and the run stops.
  2. The client receives the payload and renders your UI.
  3. The user answers, and the run resumes with the answer.



CopilotKit's `useInterrupt` hook is the render contract.

See the [`useInterrupt` deep dive](https://docs.copilotkit.ai/crewai-crews/human-in-the-loop/useInterrupt) for the full walkthrough, including the backend tool and render-prop wiring.

Human in the Loop: Interrupts

DemoCode

[](https://showcase-crewai-crews-production.up.railway.app/demos/gen-ui-interrupt "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/crewai-crews/src/app/demos/gen-ui-interrupt "View the code on GitHub")

Waking up the demo

## Going headlessCopy Anchor Link

Both patterns above ship with a `render` prop. CopilotKit handles the "when to show the picker" logic for you. If you want to drive interrupt resolution from a custom UI that lives anywhere in the tree (not necessarily inside a chat), see the [headless interrupts guide](https://docs.copilotkit.ai/crewai-crews/human-in-the-loop/headless). It shows how to compose `useAgent`, `agent.subscribe`, and `copilotkit.runAgent` to build your own `useInterrupt` equivalent.

How is this guide?

GoodBad

[Previous PageAgent Read-Only Context](https://docs.copilotkit.ai/crewai-crews/shared-state/agent-readonly)[Next PagePausing the Agent for Input](https://docs.copilotkit.ai/crewai-crews/human-in-the-loop/useInterrupt)
