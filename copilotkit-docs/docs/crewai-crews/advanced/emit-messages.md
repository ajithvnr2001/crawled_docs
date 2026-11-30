---
url: https://docs.copilotkit.ai/crewai-crews/advanced/emit-messages/
title: Showing status while a method runs
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:40.251082+00:00
---

# Showing status while a method runs

> Source: https://docs.copilotkit.ai/crewai-crews/advanced/emit-messages/

CrewAI Flows/Advanced

# Showing status while a method runs

Copy MarkdownOpen

## What is this?Copy Anchor Link

A Flow method can run for many seconds before its reply streams to the chat. During that time, the user sees nothing. Write a status to the Flow state and emit it with `copilotkit_emit_state`. Your UI shows the status while the method runs.

## When should I use this?Copy Anchor Link

Use this when a method does slow work before it answers and you want to:

  * Show that the agent is still working
  * Show which step the method is on
  * Show a warning before the reply arrives



## ImplementationCopy Anchor Link

### Run and Connect Your Agent to CopilotKitCopy Anchor Link

You'll need to run your agent and connect it to CopilotKit before proceeding. If you haven't done so already, you can follow the instructions in the [quickstart](https://docs.copilotkit.ai/crewai-crews/quickstart) guide.

If you do not have an agent yet, the quickstart shows how to create one.

### Install the packagesCopy Anchor Link

Copy Text
    
    
    pip install ag-ui-crewai litellm

### Emit a status from your FlowCopy Anchor Link

Add a `status` field to the state. Set it, then call `copilotkit_emit_state` to send the state to the UI at once.

Python

agent.py

Copy Text
    
    
    import asyncio
    
    from crewai.flow.flow import Flow, start
    from litellm import acompletion
    from ag_ui_crewai import CopilotKitState, copilotkit_emit_state, copilotkit_stream 
    
    
    class AgentState(CopilotKitState):
        status: str = ""
    
    
    class StatusFlow(Flow[AgentState]):
        @start()
        async def chat(self) -> None:
            self.state.status = "Thinking really hard..."
            await copilotkit_emit_state(self.state)
    
            # simulate a long running task
            await asyncio.sleep(2)
    
            response = await copilotkit_stream(
                await acompletion(
                    reasoning_effort="none",
                    allowed_openai_params=["reasoning_effort"],
                    model="openai/gpt-6-luna",
                    messages=[
                        {"role": "system", "content": "You are a helpful assistant."},
                        *self.state.messages,
                    ],
                    stream=True,
                )
            )
            self.state.messages.append(response.choices[0].message)
            self.state.status = ""

### Show the status in your UICopy Anchor Link

Read `status` from the agent state with `useAgent`. Use the agent ID that you registered in your runtime.

app/page.tsx

Copy Text
    
    
    import { useAgent } from "@copilotkit/react-core/v2";
    
    export function AgentStatus() {
      const { agent } = useAgent({ agentId: "sample_agent" });
      const status = (agent.state as { status?: string } | undefined)?.status;
    
      if (!status) return null;
      return <p>{status}</p>;
    }

### Give it a tryCopy Anchor Link

Send the agent a message. "Thinking really hard..." shows at once. About 2 seconds later, the reply streams into the chat and the status line goes away.

How is this guide?

GoodBad

[Previous PageDisabling message streaming](https://docs.copilotkit.ai/crewai-crews/advanced/disabling-state-streaming)[Next PageExiting the agent loop](https://docs.copilotkit.ai/crewai-crews/advanced/exit-agent)
