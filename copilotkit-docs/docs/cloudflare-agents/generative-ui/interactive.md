---
url: https://docs.copilotkit.ai/cloudflare-agents/generative-ui/interactive/
title: Interactive components
method: scrapling+scrapegraph
fetched_at: 2026-12-10T17:57:27.606651+00:00
---

# Interactive components

> Source: https://docs.copilotkit.ai/cloudflare-agents/generative-ui/interactive/

# Interactive components

Create approval flows where the agent pauses and waits for human input.

Copy MarkdownOpen

In-Chat HITL (useInterrupt — low-level primitive)

DemoCode

[](https://showcase-cloudflare-agents-production.up.railway.app/demos/gen-ui-interrupt "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/cloudflare-agents/src/app/demos/gen-ui-interrupt "View the code on GitHub")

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

### Install the Cloudflare Agents AG-UI adapterCopy Anchor Link

Copy Text
    
    
    npm install agents @ag-ui/cloudflare-agents ai

### Ask for the human with a frontend toolCopy Anchor Link

The simplest route is an ordinary frontend tool. Register it in the browser with `useHumanInTheLoop`, or with `useFrontendTool` and an `async` handler that resolves once the user has answered. `run.streamTextOptions()` hands the tool to the model on every run. When the model calls it, the run ends and the browser asks the user. The answer goes back with the next request as the call's result, and the model continues from there.

That leaves the agent with one job: knowing the tool exists and when to call it. Name it in the instructions you pass to `run.streamTextOptions()`, or a model that is never told about it may answer in prose.

### Or pause a server tool with tool approvalCopy Anchor Link

When the backend decides it needs the user, put the tool under the AI SDK's tool approval: `toolApproval: { schedule_meeting: "user-approval" }` on `streamText` with AI SDK v7, or `needsApproval: true` on the tool with AI SDK v6. The AI SDK stops before the tool runs, and the adapter ends the AG-UI run with an interrupt for that call, which `useInterrupt` renders. The interrupt's `reason` is `"tool_approval"`, its `metadata` carries `tool_name` and the parsed `tool_input`, and its `responseSchema` asks for `{ "approved": boolean }`.

The showcase's agents list the tools that need approval in `approvalRequired`, and the shared run loop turns that list into `toolApproval`:

agents.ts

Copy Text
    
    
      onAGUIRun(run: Run) {
        const options = run.streamTextOptions({
          instructions: this.prompt,
          tools: this.tools(run),
        });
        return streamText({
          model: this.model(run),
          ...options,
          tools: this.modelTools(options.tools),
          toolApproval: Object.fromEntries(
            this.approvalRequired.map((name) => [name, "user-approval" as const]),
          ),
          providerOptions: this.providerOptions(),
          stopWhen: stepCountIs(this.maxSteps),
        });
      }

The next request resumes the interrupt, and its answer has to decide. `true` or `{ "approved": true }` runs the tool before the model is called again. `false` or `{ "approved": false }` tells the model the tool did not run, and a nonempty `reason` beside `"approved": false` becomes the reason the model reads. A resume entry with `status: "cancelled"` (what `useInterrupt`'s `cancel()` sends) also skips the tool, but the model reads the adapter's fixed reason, `The user cancelled this tool call. It did not run.`, whatever the payload says. Any other answer is refused with a `RUN_ERROR` (code `INVALID_RESUME`), so nothing but a yes runs the tool.

### Hand the tool more than a yes or noCopy Anchor Link

An approval can carry a value, such as the slot the user picked. Declare the value's schema under the tool's name in the agent's `approvalValues`, and the interrupt's `responseSchema` asks for it beside the approval: `{ "approved": true, "value": ... }`. The showcase's `Interrupt` agent declares the picked slot:

agents.ts

Copy Text
    
    
    /**
     * gen-ui-interrupt and interrupt-headless: `schedule_meeting` pauses for the
     * user's pick (AI SDK `toolApproval`, an AG-UI interrupt). Its approval
     * carries the picked slot (`approvalValues`): the pages approve with it, or
     * deny the call from Cancel, and the tool reads it from the run (see
     * ./scheduling.ts).
     */
    export class Interrupt extends ShowcaseAgentBase {
      protected readonly prompt = INTERRUPT_SYSTEM_PROMPT;
      protected readonly approvalRequired = ["schedule_meeting"];
      approvalValues = { schedule_meeting: meetingChoice };
    
      protected tools(run: Run): ToolSet {
        return { schedule_meeting: scheduleMeetingTool(run) };
      }
    }

The time picker approves with the slot it shows, and its Cancel button denies the call. Before the tool runs, the adapter checks the slot against the schema; an approval without a slot (a bare `true` too), or with one the schema refuses, is refused with `INVALID_RESUME`, and the approval keeps waiting. `schedule_meeting` then reads the slot with `run.approvalValue(toolCallId)` (`execute` gets the `toolCallId` as its second argument):

scheduling.ts

Copy Text
    
    
    /** The slot the time picker approves `schedule_meeting` with. */
    export const meetingChoice = z.object({
      chosen_time: z.string().describe("The picked slot, as an ISO date-time."),
      chosen_label: z
        .string()
        .optional()
        .describe("The slot as the picker showed it."),
    });
    export type MeetingChoice = z.infer<typeof meetingChoice>;
    
    /**
     * `schedule_meeting`, paused for the user's pick (the `Interrupt` agent
     * requires approval for it, with a `meetingChoice` value). It runs once the
     * picker approved it, and reports the slot the approval carried.
     */
    export function scheduleMeetingTool(run: Pick<AGUIRun, "approvalValue">) {
      return tool({
        description:
          "Ask the user to pick a meeting time, then confirm what was scheduled.",
        inputSchema: z.object({
          topic: z.string().describe("Short description of the meeting purpose."),
          attendee: z.string().optional().describe("Who the meeting is with."),
        }),
        execute: async ({ topic }, { toolCallId }) => {
          const choice = run.approvalValue<MeetingChoice>(toolCallId);
          return `Meeting scheduled for ${choice?.chosen_label || choice?.chosen_time}: ${topic}`;
        },
      });
    }

The Durable Object guards the approval

The agent records in its Durable Object which calls it paused, so a resume can only approve a call the model actually made, and an approved tool runs at most once, even if a retry answers the same approval again. Answer every waiting approval: a request that leaves one unanswered is refused with a `RUN_ERROR` (code `INVALID_RESUME`) before the model runs. For a tool whose effect must never repeat, also pass the tool call id (`execute`'s second argument has `toolCallId`) as the idempotency key of the API it calls.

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
    import { approveSlot, cancelBooking } from "../_shared/interrupt-approval";
    import { useGenUiInterruptSuggestions } from "./suggestions";
    
    // What the picker shows: the paused `schedule_meeting` call's arguments. The
    // tool takes only a topic and an attendee, so `slots` stays empty and the
    // picker falls back to generated slots.
    type SchedulingPayload = {
      topic?: string;
      attendee?: string;
      slots?: TimeSlot[];
    };
    
    // `schedule_meeting` needs approval (AI SDK `toolApproval`), so
    // @ag-ui/cloudflare-agents ends the run with a `tool_approval` interrupt
    // before the tool runs. Its `metadata.tool_input` holds the call's arguments.
    function readSchedulingPayload(
      interrupt: { metadata?: unknown } | null | undefined,
    ): SchedulingPayload {
      const input = (interrupt?.metadata as { tool_input?: unknown } | undefined)
        ?.tool_input;
      return input && typeof input === "object" && !Array.isArray(input)
        ? (input as SchedulingPayload)
        : {};
    }
    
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
      // The failure banner lives OUTSIDE the interrupt element on purpose. The hook
      // caches the element it rendered, so a picker already on screen never sees an
      // updated prop: a flag threaded into the card would keep showing a stale
      // failure on the NEXT booking, before that booking's resume has even started.
      const [resumeFailed, setResumeFailed] = useState(false);
    
      return (
        <div className="flex h-full flex-col">
          {resumeFailed && (
            <div
              role="alert"
              data-testid="time-picker-resume-error"
              className="m-4 rounded-lg border border-red-200 bg-red-50 p-3 text-sm text-red-800 dark:border-red-900 dark:bg-red-950/40 dark:text-red-300"
            >
              Your previous selection could not be sent. Please try booking again.
            </div>
          )}
          <div className="min-h-0 flex-1">
            <InterruptChat setResumeFailed={setResumeFailed} />
          </div>
        </div>
      );
    }
    
    function InterruptChat({
      setResumeFailed,
    }: {
      setResumeFailed: (failed: boolean) => void;
    }) {
      useGenUiInterruptSuggestions();
    
      // Native interrupt path. The run finishes with `outcome.type ===
      // "interrupt"` before `schedule_meeting` runs. `resolve(...)` approves the
      // call with the picked slot as its value, which the tool reads from the run
      // (src/agent/scheduling.ts), or denies it when the user cancels.
      useInterrupt({
        agentId: "gen-ui-interrupt",
        renderInChat: true,
        render: ({ interrupt, resolve }) => {
          const payload = readSchedulingPayload(interrupt);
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
                setResumeFailed(false);
                // Defer resolve so React commits the picked/cancelled badge before
                // useInterrupt clears the interrupt element (a single rAF is not
                // reliable: it can fire before React's commit). The rejection is
                // re-surfaced rather than dropped, because the card has already
                // shown a green "Booked" badge by then and a silently failed
                // resume would leave the user reading a success that never
                // happened.
                window.setTimeout(() => {
                  const answer =
                    "cancelled" in result ? cancelBooking() : approveSlot(result);
                  void resolve(answer).catch((error: unknown) => {
                    setResumeFailed(true);
                    queueMicrotask(() => {
                      throw error;
                    });
                  });
                }, 500);
              }}
            />
          );
        },
      });

On the backend, the agent pauses the run with its framework's interrupt primitive and waits for the user's answer before it continues.

agents.ts

Copy Text
    
    
    /**
     * gen-ui-interrupt and interrupt-headless: `schedule_meeting` pauses for the
     * user's pick (AI SDK `toolApproval`, an AG-UI interrupt). Its approval
     * carries the picked slot (`approvalValues`): the pages approve with it, or
     * deny the call from Cancel, and the tool reads it from the run (see
     * ./scheduling.ts).
     */
    export class Interrupt extends ShowcaseAgentBase {
      protected readonly prompt = INTERRUPT_SYSTEM_PROMPT;
      protected readonly approvalRequired = ["schedule_meeting"];
      approvalValues = { schedule_meeting: meetingChoice };
    
      protected tools(run: Run): ToolSet {
        return { schedule_meeting: scheduleMeetingTool(run) };
      }
    }

Ask the agent to book a call, for example `Book an intro call with the sales team to discuss pricing`. The time picker appears in the chat. Pick a slot, and the agent confirms the booked time.

How is this guide?

GoodBad
