---
url: https://docs.copilotkit.ai/vue/human-in-the-loop/useInterrupt/
title: Pausing the Agent for Input
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:56.461481+00:00
---

# Pausing the Agent for Input

> Source: https://docs.copilotkit.ai/vue/human-in-the-loop/useInterrupt/

Human-in-the-loop

# Pausing the Agent for Input

Pause an agent run, hand control to a custom Vue component, and resume with the user's answer.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Some agent steps need a person's answer before the run can continue, such as approving a payment or picking a meeting time. `useInterrupt` pauses the run, shows your Vue component, and resumes the run with the answer. How the pause works depends on your agent framework.

> **Use`useHumanInTheLoop` on this framework.** `useInterrupt` needs an agent that emits an AG-UI interrupt (`RUN_FINISHED` with `outcome.type === "interrupt"`) or an `on_interrupt` custom event, and a working resume path. On the Built-in Agent, interrupts are temporarily unavailable. [`useHumanInTheLoop`](https://docs.copilotkit.ai/vue/human-in-the-loop) pauses on a tool call instead. It works on every framework that supports frontend tools.

## When should I use this?Copy Anchor Link

Reach for `useInterrupt` when the pause is a **graph-enforced checkpoint** where the code path _must_ stop and wait for a human, not an LLM-initiated tool call. Typical cases:

  * A sensitive action (payments, irreversible writes) must be approved
  * A required piece of state isn't known and can only be collected from the user
  * The agent explicitly reaches an approval node in a longer workflow
  * You want the server-side contract to be `interrupt(...)` and resume with a payload



For LLM-initiated pauses where the model decides on the fly to ask the user, prefer [`useHumanInTheLoop`](https://docs.copilotkit.ai/human-in-the-loop).

## AG-UI standard interrupt flow vs. legacyCopy Anchor Link

This section is a reference for developers who write interrupt UI for their own agent. The [Vue `useInterrupt` reference](https://docs.copilotkit.ai/reference/vue/hooks/useInterrupt) lists every option. `useInterrupt` handles two kinds of interrupt, and your agent framework decides which kind it sends.

### Standard flow (`RUN_FINISHED` with `outcome.type === "interrupt"`)Copy Anchor Link

When the agent backend conforms to the AG-UI protocol, it signals an interrupt by emitting a `RUN_FINISHED` event whose outcome carries the interrupts array:

Copy Text
    
    
    outcome.type === "interrupt"
    outcome.interrupts  // Interrupt[]

The composable detects this on `onRunFinishedEvent` and exposes the interrupts after `onRunFinalized` fires. `slotProps.value` contains:

  * **`interrupt`** : the primary `Interrupt` (`interrupts[0]`), with shape `{ id, reason, message?, toolCallId?, responseSchema?, expiresAt?, metadata? }`.
  * **`interrupts`** : the full open set.
  * **`resolve(payload?, interruptId?)`** : records a resolved response for the targeted interrupt. The run resumes once every open interrupt has a response.
  * **`cancel(interruptId?)`** : records a cancelled response for the targeted interrupt. The same accumulate-then-submit logic applies.



### Legacy flow (`on_interrupt` custom event)Copy Anchor Link

Agents can emit a custom `on_interrupt` event. The LangGraph adapter does this by default. The composable exposes its payload in `event.value`, with `interrupt` set to `null` and `interrupts` to `[]`. Calling `resolve(payload)` resumes via `forwardedProps.command`. `cancel()` dismisses the interrupt without resuming because the custom-event flow has no cancel response.

### PriorityCopy Anchor Link

If both signals appear on the same run, the standard flow wins.

### Approve / Cancel exampleCopy Anchor Link

src/components/ApprovalPanel.vue

Copy Text
    
    
    <script setup lang="ts">
    import { useInterrupt } from "@copilotkit/vue/v2";
    
    const { slotProps } = useInterrupt({ renderInChat: false });
    </script>
    
    <template>
      <section v-if="slotProps">
        <p>{{ slotProps.interrupt?.message ?? "Approve this action?" }}</p>
        <button @click="slotProps.resolve({ approved: true })">Approve</button>
        <button @click="slotProps.cancel()">Cancel</button>
      </section>
    </template>

Both methods return the `RunAgentResult` once the run restarts, or `void` while waiting for responses to other open interrupts.

### Multi-interrupt behaviorCopy Anchor Link

Some agents issue more than one interrupt in a single run. Each interrupt has its own `id`; address them individually:

Copy Text
    
    
    <template>
      <ul v-if="slotProps">
        <li v-for="item in slotProps.interrupts" :key="item.id">
          {{ item.message }}
          <button @click="slotProps.resolve({ ok: true }, item.id)">Approve</button>
          <button @click="slotProps.cancel(item.id)">Cancel</button>
        </li>
      </ul>
    </template>

The agent run resumes only after **every** open interrupt has been addressed. If you omit `interruptId`, the primary interrupt is targeted; Vue warns when several are open.

### `responseSchema`: surface only, no client-side validationCopy Anchor Link

The `Interrupt` type exposes a `responseSchema` JSON Schema that the agent can use to describe the expected payload. `useInterrupt` surfaces it on `interrupt.responseSchema` for your UI to read, but it does **not** validate `resolve` payloads against it. Validation is the agent's responsibility on resume.

How is this guide?

GoodBad

[Previous PageHITL Overview](https://docs.copilotkit.ai/vue/human-in-the-loop)[Next PageHeadless Interrupts](https://docs.copilotkit.ai/vue/human-in-the-loop/headless)
