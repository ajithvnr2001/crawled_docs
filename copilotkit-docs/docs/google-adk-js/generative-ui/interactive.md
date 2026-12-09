---
url: https://docs.copilotkit.ai/google-adk-js/generative-ui/interactive/
title: Interactive components
method: scrapling+scrapegraph
fetched_at: 2026-12-09T16:20:03.741519+00:00
---

# Interactive components

> Source: https://docs.copilotkit.ai/google-adk-js/generative-ui/interactive/

# Interactive components

Create approval flows where the agent pauses and waits for human input.

Copy MarkdownOpen

Not available for ADK JS yet

The code on this page comes from the showcase's `gen-ui-interrupt` demo, and ADK JS doesn't have it yet. See this page for [CopilotKit's Built-in Agent](https://docs.copilotkit.ai/generative-ui/interactive), [LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/generative-ui/interactive), [LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/interactive).

## What is this?Copy Anchor Link

Interactive generative UI creates flows where the agent pauses execution and waits for user input before continuing. This enables approval workflows, confirmation dialogs, and any scenario where human judgment is needed mid-execution.

## When should I use this?Copy Anchor Link

Use interactive generative UI when you need:

  * Approval/rejection flows (e.g. "Run this command?")
  * User decisions that the agent should know about
  * Confirmation dialogs with structured responses
  * Any flow where the agent pauses for human judgment



## How it works in codeCopy Anchor Link

ADK JS supports both patterns. A `useHumanInTheLoop` tool is a frontend tool, so it reaches your agent with no backend change. For `useInterrupt`, the agent pauses itself: ADK's `requestInputTool` asks the user for a value, and a tool with `requireConfirmation` asks for approval before it runs. `@ag-ui/adk-js` reports both as AG-UI interrupts and resumes ADK with the answer. ADK JS has no live demo on these pages yet, so the steps below carry the code.

### Let the model ask the user (`useHumanInTheLoop`)Copy Anchor Link

Register the tool in the browser. CopilotKit renders it when the model calls it, and `respond` sends the user's answer back as the tool result. Once the call completes, `result` holds that answer, so the card can say whether the user picked a time or cancelled:

app/page.tsx

Copy Text
    
    
    "use client";
    
    import { z } from "zod";
    import { useHumanInTheLoop } from "@copilotkit/react-core/v2";
    
    // `result` is what `respond` sent, as a JSON string. If the run stopped
    // before the user answered, it can be an error message instead.
    function chosenLabel(result: string): string | undefined {
      try {
        return JSON.parse(result).chosen_label;
      } catch {
        return undefined;
      }
    }
    
    export function BookCallTool() {
      useHumanInTheLoop({
        name: "book_call",
        description: "Ask the user to pick a time for a call.",
        parameters: z.object({
          topic: z.string().describe("What the call is about"),
        }),
        render: ({ args, status, result, respond }) => {
          if (status === "complete") {
            const label = chosenLabel(result);
            return <p>{label ? `Call booked for ${label}.` : "No call booked."}</p>;
          }
          return (
            <div>
              <p>Pick a time for {args.topic ?? "the call"}:</p>
              <button onClick={() => respond?.({ chosen_label: "Tue 3 PM" })}>Tue 3 PM</button>
              <button onClick={() => respond?.({ cancelled: true })}>None of these work</button>
            </div>
          );
        },
      });
      return null;
    }

Render `<BookCallTool />` inside your `CopilotKit` provider, and name `book_call` in the agent's `instruction` so the model knows when to use it.

### Pause the run in your agent (`useInterrupt`)Copy Anchor Link

Give the agent ADK's `requestInputTool`. When the model calls it (`adk_request_input`), the run stops and the client receives an interrupt with reason `input_required`. Its `message` is the question the model wrote:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { Agent, requestInputTool } from "@google/adk";
    
    const agent = new Agent({
      name: "scheduler",
      model: "gemini-3.8-flash",
      instruction: `You schedule meetings.
    When the user asks to book a meeting without an exact time, call
    adk_request_input once. Its message must name the meeting topic and ask the
    user to pick a time. After the user answers, confirm the chosen_label. If the
    answer says cancelled, say the meeting was not booked.`,
      tools: [requestInputTool],
    });

### Handle the interrupt in your frontendCopy Anchor Link

`resolve(payload)` resumes the run. The adapter returns the payload to ADK as the tool's response and also adds it to the conversation, so the model reads the answer. `cancel()` answers `{ cancelled: true }`.

app/page.tsx

Copy Text
    
    
    "use client";
    
    import { useInterrupt } from "@copilotkit/react-core/v2";
    
    const SLOTS = [
      { iso: "2026-12-08T15:00:00Z", label: "Tue 3 PM" },
      { iso: "2026-12-09T10:00:00Z", label: "Wed 10 AM" },
    ];
    
    export function MeetingPicker() {
      useInterrupt({
        render: ({ interrupt, resolve, cancel }) => (
          <div>
            <p>{interrupt?.message}</p>
            {SLOTS.map((slot) => (
              <button
                key={slot.iso}
                onClick={() => resolve({ chosen_time: slot.iso, chosen_label: slot.label })}
              >
                {slot.label}
              </button>
            ))}
            <button onClick={() => cancel()}>Cancel</button>
          </div>
        ),
      });
      return null;
    }

The element renders in `<CopilotChat>` (or `CopilotSidebar`) while the run waits. When your app already selects an agent in its `CopilotKit` provider, `useInterrupt` uses that agent. Pass `agentId` only to target a different one.

### Ask before a tool runsCopy Anchor Link

Set `requireConfirmation: true` on a `FunctionTool`, and ADK pauses before every call to it. The interrupt has reason `confirmation`, and `metadata.toolName` names the tool. Its `message` is ADK's own text for developers, so build the prompt from the tool name instead:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { Agent, FunctionTool } from "@google/adk";
    import { z } from "zod";
    
    const deleteFile = new FunctionTool({
      name: "delete_file",
      description: "Delete a file from the workspace.",
      parameters: z.object({ path: z.string() }),
      requireConfirmation: true,
      execute: ({ path }) => ({ deleted: path }),
    });
    
    const agent = new Agent({
      name: "file_manager",
      model: "gemini-3.8-flash",
      instruction:
        "You manage files. Use delete_file when the user asks to delete one. " +
        "If the call is rejected, tell the user the file was kept.",
      tools: [deleteFile],
    });

Answer with `{ approved: true }` to run the tool, or `{ approved: false }` to reject the call. ADK then gives the model an error result instead of running the tool:

app/page.tsx

Copy Text
    
    
    "use client";
    
    import { useInterrupt } from "@copilotkit/react-core/v2";
    
    export function ToolApproval() {
      useInterrupt({
        render: ({ interrupt, resolve }) => (
          <div>
            <p>Allow {String(interrupt?.metadata?.toolName ?? "this tool")} to run?</p>
            <button onClick={() => resolve({ approved: true })}>Approve</button>
            <button onClick={() => resolve({ approved: false })}>Reject</button>
          </div>
        ),
      });
      return null;
    }

Use one `useInterrupt` per agent. When an agent raises both kinds, branch on `interrupt?.reason` (`input_required` or `confirmation`) inside a single `render`.

On the frontend, register an interrupt renderer with `useInterrupt`. When the agent pauses, your component mounts inline in the chat, captures the user's choice, and resumes the run with that input. The excerpt imports the demo's `TimePickerCard`, its fallback slots, and its suggestions. Use your own picker component in their place.

On the backend, the agent pauses the run with its framework's interrupt primitive and waits for the user's answer before it continues.

Ask the agent to book a call, for example `Book an intro call with the sales team to discuss pricing`. The time picker appears in the chat. Pick a slot, and the agent confirms the booked time.

How is this guide?

GoodBad
