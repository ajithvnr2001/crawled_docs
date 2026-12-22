---
url: https://docs.copilotkit.ai/vue/human-in-the-loop/
title: HITL Overview
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:56.652647+00:00
---

# HITL Overview

> Source: https://docs.copilotkit.ai/vue/human-in-the-loop/

Human-in-the-loop

# HITL Overview

Allow your agent and users to collaborate on complex tasks.

Copy MarkdownOpen

## What is this?Copy Anchor Link

Human-in-the-loop (HITL) lets an agent pause mid-run to collect input, confirmation, or a choice from the user, then resume with that answer folded back into its reasoning. It's what turns an autonomous workflow into a collaborative one: the agent keeps its context, the user keeps the steering wheel.

## When should I use this?Copy Anchor Link

Use HITL when you need:

  * **Quality control** : a human gate at high-stakes decision points.
  * **Missing information** : the agent asks the user for a value it cannot find.
  * **Expert input** : the user supplies domain knowledge the model lacks.



## Two patterns for HITL in CopilotKitCopy Anchor Link

CopilotKit ships two complementary ways to pause an agent turn and ask the human something. They look similar from the outside (the chat pauses, a custom component appears, the user answers, the run resumes), but they're wired differently on the backend, and each has its own niche.

Pattern| Who decides to pause?| Backend surface  
---|---|---  
`useHumanInTheLoop`| The **LLM** , by calling a registered client-side tool| A frontend-only tool description (Zod schema + `render`)  
`useInterrupt`| Your **agent code** , at a step that must stop for a person| An interrupt the agent emits, for example `interrupt()` in a LangGraph node  
  
**Pick`useHumanInTheLoop`** when the pause is an _agent-initiated_ decision (the model chose to ask the user) and you want the picker UI inlined into the normal tool-call flow.

**Pick`useInterrupt`** when the pause is a checkpoint in your agent code: the code path always requires a human answer, and the server-side contract is an interrupt. On the Built-in Agent, interrupts are temporarily unavailable, so use `useHumanInTheLoop` there.

## Pattern 1: `useHumanInTheLoop` (tool-based)Copy Anchor Link

The app registers a HITL tool on the client with `useHumanInTheLoop`. When the LLM calls that tool, CopilotKit renders your Vue component and gives it a `respond` callback during the executing phase. The agent sees the answer as the tool result and continues from there.

src/components/MeetingApproval.vue

Copy Text
    
    
    <script setup lang="ts">
    import { z } from "zod";
    import { useHumanInTheLoop } from "@copilotkit/vue/v2";
    import TimePickerCard from "./TimePickerCard.vue";
    
    useHumanInTheLoop({
      name: "schedule_meeting",
      description: "Ask the user to select a meeting time.",
      parameters: z.object({
        topic: z.string(),
        attendee: z.string(),
      }),
      render: TimePickerCard,
    });
    </script>
    
    <template><p>Meeting approval tool registered.</p></template>

`TimePickerCard.vue` receives the tool arguments and a `respond` callback. `respond` is defined only while the tool call is executing:

src/components/TimePickerCard.vue

Copy Text
    
    
    <script setup lang="ts">
    const props = defineProps<{
      args: { topic?: string; attendee?: string };
      respond?: (result: unknown) => Promise<void>;
    }>();
    </script>
    
    <template>
      <section>
        <p>Pick a time for {{ props.args.topic ?? "the meeting" }}</p>
        <button
          :disabled="!props.respond"
          @click="props.respond?.({ chosen_time: '09:00' })"
        >
          Tomorrow at 09:00
        </button>
      </section>
    </template>

The picker UI can use static candidate slots, live availability, a calendar API, or any other application data. Mount the registration component beneath `CopilotKitProvider` so the composable can reach the runtime.

## Pattern 2: `useInterrupt` (graph-paused)Copy Anchor Link

With a runtime interrupt, your agent code enforces the pause:

  1. The agent interrupts with a serializable payload.
  2. The run stops.
  3. The client renders your UI with the payload.
  4. The user answers, and the client resumes the run with the answer.



CopilotKit's `useInterrupt` composable and `CopilotChat`'s `#interrupt` slot form the Vue render contract.

See the [`useInterrupt` deep dive](https://docs.copilotkit.ai/vue/human-in-the-loop/useInterrupt) for the full walkthrough, including the backend contract and Vue slot wiring.

## Going headlessCopy Anchor Link

Both patterns above can drive custom UI. For runtime interrupts, set `renderInChat: false` and use the reactive state returned by `useInterrupt`; for a frontend-tool pause, let the Promise-returning HITL tool drive application state. See the [headless interrupts guide](https://docs.copilotkit.ai/vue/human-in-the-loop/headless) for the interrupt path.

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/vue/langgraph-python/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/vue/langgraph-typescript/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/vue/langgraph-fastapi/human-in-the-loop)### [Langchain DeepAgents](https://docs.copilotkit.ai/vue/deepagents/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/vue/google-adk/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/vue/google-adk-js/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/vue/mastra/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/vue/crewai-crews/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/vue/pydantic-ai/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/vue/google-antigravity/human-in-the-loop)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/vue/openai-agents-python/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/vue/cloudflare-agents/human-in-the-loop)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/vue/claude-sdk-python/human-in-the-loop)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/vue/claude-sdk-typescript/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/vue/agno/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/vue/ag2/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/vue/llamaindex/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/vue/strands/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/vue/strands-typescript/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/vue/ms-agent-python/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/vue/ms-agent-dotnet/human-in-the-loop)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/vue/ms-agent-harness-dotnet/human-in-the-loop)

How is this guide?

GoodBad

[Previous PageAgent Read-Only Context](https://docs.copilotkit.ai/vue/shared-state/agent-readonly)[Next PagePausing the Agent for Input](https://docs.copilotkit.ai/vue/human-in-the-loop/useInterrupt)
