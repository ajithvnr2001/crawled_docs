---
url: https://docs.copilotkit.ai/langgraph-python/generative-ui/interactive/
title: Interactive components
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:10.284917+00:00
---

# Interactive components

> Source: https://docs.copilotkit.ai/langgraph-python/generative-ui/interactive/

# Interactive components

Create approval flows where the agent pauses and waits for human input.

Copy MarkdownOpen

Human in the Loop: Interrupts

DemoCode

[](https://showcase-langgraph-python-production.up.railway.app/demos/gen-ui-interrupt "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/langgraph-python/src/app/demos/gen-ui-interrupt "View the code on GitHub")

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

### Install the LangGraph Python SDKCopy Anchor Link

uvpoetrypipconda

Copy Text
    
    
    uv add copilotkit

### Wire CopilotKit middleware into your graphCopy Anchor Link

For `useHumanInTheLoop` tool-based HITL, the tool is defined entirely on the frontend and forwarded to the agent. `CopilotKitMiddleware` is what forwards it — drop it into your `create_agent` call.

frontend_tools.py

Copy Text
    
    
    from langchain.agents import create_agent
    from langchain_openai import ChatOpenAI
    from copilotkit import CopilotKitMiddleware
    
    graph = create_agent(
        model=ChatOpenAI(reasoning_effort="none", model="gpt-6-luna"),
        tools=[],
        middleware=[CopilotKitMiddleware()],
        system_prompt="You are a helpful, concise assistant.",
    )

For the `useInterrupt` graph-paused pattern, you'll also use LangGraph's native `interrupt(...)` primitive inside a graph node — no extra CopilotKit setup beyond the middleware above.

### Using a custom graph instead of `create_agent`Copy Anchor Link

`CopilotKitMiddleware` only works with `create_agent`. In a graph where you define the nodes and edges yourself, inherit your state from `CopilotKitState` and bind the forwarded tools from `state["copilotkit"]["actions"]` to the model, or it can never call the `useHumanInTheLoop` tool:

agent.py

Copy Text
    
    
    from copilotkit import CopilotKitState
    from langchain_core.runnables import RunnableConfig
    from langchain_openai import ChatOpenAI
    
    class AgentState(CopilotKitState):
        pass
    
    async def agent_node(state: AgentState, config: RunnableConfig):
        # Access the tools from the copilotkit property
        tools = state.get("copilotkit", {}).get("actions", [])
        model = ChatOpenAI(model="gpt-6-luna", reasoning_effort="none").bind_tools(tools)
    
        # ...

On the frontend, register an interrupt renderer with `useInterrupt`. When the agent pauses, your component mounts inline in the chat, captures the user's choice, and resumes the run with that input. The excerpt imports the demo's `TimePickerCard`, its fallback slots, and its suggestions. Use your own picker component in their place.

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
    
      // `useInterrupt` is the low-level primitive for handling LangGraph
      // `interrupt(...)` events. The backend's `schedule_meeting` tool surfaces
      // a structured payload — `{ topic, attendee, slots }` — which we render
      // inline in the chat as a message bubble. Calling `resolve(...)` resumes
      // the LangGraph run with the user's selection.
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

On the backend, the agent pauses the run with its framework's interrupt primitive and waits for the user's answer before it continues.

interrupt_agent.py

Copy Text
    
    
    from __future__ import annotations
    
    from datetime import datetime, time, timedelta
    from typing import Any, List, Optional
    from zoneinfo import ZoneInfo
    
    from langchain.agents import create_agent
    from langchain_core.tools import tool
    from langchain_openai import ChatOpenAI
    from langgraph.types import interrupt
    from copilotkit import CopilotKitMiddleware
    
    
    SYSTEM_PROMPT = (
        "You are a scheduling assistant. Whenever the user asks you to book a "
        "call / schedule a meeting, you MUST call the `schedule_meeting` tool. "
        "Pass a short `topic` describing the purpose and `attendee` describing "
        "who the meeting is with. After the tool returns, confirm briefly "
        "whether the meeting was scheduled and at what time, or that the user "
        "cancelled."
    )
    
    # Demo-only fixed timezone. A real app would use the user's calendar +
    # locale (e.g. zoneinfo.ZoneInfo(user.timezone) and Google Calendar /
    # Outlook availability); we hardcode Pacific so screenshots are stable.
    _DEMO_TZ = ZoneInfo("America/Los_Angeles")
    
    
    def _candidate_slots() -> List[dict]:
        """Upcoming candidate slots, relative to "now" so the picker never
        shows stale dates."""
        now = datetime.now(_DEMO_TZ)
        tomorrow = (now + timedelta(days=1)).date()
        # Skip a week when the result would collide with `tomorrow` — i.e.
        # today is Mon (0 days away, picker would show two slots both
        # labelled "Monday") or Sun (1 day away, picker would show
        # "Tomorrow" and "Monday" both pointing at the same date).
        days_to_monday = (7 - now.weekday()) % 7
        if days_to_monday <= 1:
            days_to_monday += 7
        next_monday = (now + timedelta(days=days_to_monday)).date()
        candidates = [
            ("Tomorrow 10:00 AM", tomorrow, time(10, 0)),
            ("Tomorrow 2:00 PM", tomorrow, time(14, 0)),
            ("Monday 9:00 AM", next_monday, time(9, 0)),
            ("Monday 3:30 PM", next_monday, time(15, 30)),
        ]
        return [
            {"label": label, "iso": datetime.combine(d, t, _DEMO_TZ).isoformat()}
            for label, d, t in candidates
        ]
    
    
    @tool
    def schedule_meeting(topic: str, attendee: Optional[str] = None) -> str:
        """Ask the user to pick a time slot for a call, via an in-chat picker.
    
        Args:
            topic: Short human-readable description of the call's purpose.
            attendee: Who the call is with (optional).
    
        Returns:
            Human-readable result string describing the chosen slot or
            indicating the user cancelled.
        """
        # `interrupt()` pauses the LangGraph run and forwards a structured
        # payload to the client. The frontend v2 `useInterrupt` hook renders
        # the picker inline in the chat, then calls `resolve(...)` with the
        # user's selection — that value comes back here as `response`.
        response: Any = interrupt(
            {
                "topic": topic,
                "attendee": attendee,
                "slots": _candidate_slots(),
            }
        )
    
        if isinstance(response, dict):
            if response.get("cancelled"):
                return f"User cancelled. Meeting NOT scheduled: {topic}"
            chosen_label = response.get("chosen_label") or response.get("chosen_time")
            if chosen_label:
                return f"Meeting scheduled for {chosen_label}: {topic}"
    
        return f"User did not pick a time. Meeting NOT scheduled: {topic}"
    

Ask the agent to book a call, for example `Book an intro call with the sales team to discuss pricing`. The time picker appears in the chat. Pick a slot, and the agent confirms the booked time.

How is this guide?

GoodBad
