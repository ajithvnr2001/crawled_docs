---
url: https://docs.copilotkit.ai/claude-sdk-python/generative-ui/interactive/
title: Interactive components
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:48.827397+00:00
---

# Interactive components

> Source: https://docs.copilotkit.ai/claude-sdk-python/generative-ui/interactive/

# Interactive components

Create approval flows where the agent pauses and waits for human input.

Copy MarkdownOpen

In-Chat HITL (useInterrupt — low-level primitive)

DemoCode

[](https://showcase-claude-sdk-python-production.up.railway.app/demos/gen-ui-interrupt "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/claude-sdk-python/src/app/demos/gen-ui-interrupt "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

Interactive generative UI creates flows where the agent pauses execution and waits for user input before continuing. This enables approval workflows, confirmation dialogs, and any scenario where human judgment is needed mid-execution.

## When should I use this?Copy Anchor Link

Use interactive generative UI when you need:

  * Approval/rejection flows (e.g. "Run this command?")
  * User decisions that the agent should know about
  * Confirmation dialogs with structured responses
  * Any flow where the agent pauses for human judgment



## How it works in codeCopy Anchor Link

### Model approvals as async frontend toolsCopy Anchor Link

Claude Agent SDK human-in-the-loop demos use CopilotKit's promise-based frontend tool flow. The agent calls an approval tool, the UI resolves the tool result after the user decides, and the same Claude run continues with that result. Register the approval UI from the page component.

page.tsx - useHumanInTheLoop

Copy Text
    
    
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
            slots={slots}
            status={status}
            onSubmit={(result) => respond?.(result)}
          />
        ),
      });

This framework registers `schedule_meeting` as a frontend tool with `useHumanInTheLoop`. The agent calls the tool, and the chat renders the picker. The tool call resolves when the picker calls `respond(...)`, after the user chooses a slot or cancels.

page.tsx

Copy Text
    
    
    import {
      CopilotKit,
      CopilotChat,
      useInterrupt,
    } from "@copilotkit/react-core/v2";
    import type { TimeSlot } from "./_components/time-picker-card";
    import { TimePickerCard } from "./_components/time-picker-card";
    import { generateFallbackSlots } from "../_shared/interrupt-fallback-slots";
    import { useGenUiInterruptSuggestions } from "./suggestions";
    
    export default function GenUiInterruptDemo() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent="gen-ui-interrupt">
          <div className="flex justify-center items-center h-screen w-full">
            <div className="h-full w-full max-w-4xl">
              <Chat />
            </div>
          </div>
        </CopilotKit>
      );
    }
    
    function Chat() {
      useGenUiInterruptSuggestions();
    
      // The Claude backend surfaces a structured scheduling payload —
      // `{ topic, attendee, slots }` — which we render inline in the chat as a
      // message bubble. Calling `resolve(...)` sends the user's selection back
      // through the AG-UI resume path.
      useInterrupt({
        agentId: "gen-ui-interrupt",
        renderInChat: true,
        render: ({ event, resolve }) => {
          // The AG-UI adapter JSON-stringifies interrupt values, so parse
          // when needed to extract the structured payload.
          const raw = event.value ?? {};
          const payload = (typeof raw === "string" ? JSON.parse(raw) : raw) as {
            topic?: string;
            attendee?: string;
            slots?: TimeSlot[];
          };
          const slots =
            payload.slots && payload.slots.length > 0
              ? payload.slots
              : generateFallbackSlots();
          return (
            <TimePickerCard
              topic={payload.topic ?? "a call"}
              attendee={payload.attendee}
              slots={slots}
              onSubmit={(result) => {
                // Defer resolve so React commits the picked/cancelled state
                // before useInterrupt clears the interrupt element. A single
                // requestAnimationFrame is not reliable — rAF fires before
                // React's commit in some scheduling scenarios. Using a short
                // setTimeout ensures the commit lands first and the user sees
                // the "Booked"/"Cancelled" badge before the card unmounts.
                setTimeout(() => resolve(result), 500);
              }}
            />
          );
        },
      });

interrupt_agent.py

Copy Text
    
    
    SYSTEM_PROMPT = dedent("""
        You are a scheduling assistant. Whenever the user asks you to book a call
        or schedule a meeting, you MUST call the `schedule_meeting` tool. Pass a
        short `topic` describing the purpose of the meeting and, if known, an
        `attendee` describing who the meeting is with.
    
        The `schedule_meeting` tool is implemented on the client: it surfaces a
        time-picker UI to the user and returns the user's selection. After the
        tool returns, briefly confirm whether the meeting was scheduled and at
        what time, or note that the user cancelled. Do NOT ask for approval
        yourself — always call the tool and let the picker handle the decision.
    
        Keep responses short and friendly. After you finish executing tools,
        always send a brief final assistant message summarizing what happened so
        the message persists.
    """).strip()

Ask the agent to book a call, for example `Book an intro call with the sales team to discuss pricing`. The time picker appears in the chat. Pick a slot, and the agent confirms the booked time.

How is this guide?

GoodBad
