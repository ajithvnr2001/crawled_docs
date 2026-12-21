---
url: https://docs.copilotkit.ai/langgraph-typescript/generative-ui/state-rendering/
title: State Rendering
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:07.018267+00:00
---

# State Rendering

> Source: https://docs.copilotkit.ai/langgraph-typescript/generative-ui/state-rendering/

Controlled

# State Rendering

Render your agent's state with custom UI components in real-time.

Copy MarkdownOpen

Shared State: Streaming

DemoCode

[](https://showcase-langgraph-typescript-production.up.railway.app/demos/shared-state-streaming "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/langgraph-typescript/src/app/demos/shared-state-streaming "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

State rendering lets you build UI that reflects your agent's state in real-time. As your agent progresses through nodes and emits state updates, your frontend renders those changes, showing progress, drafts, or intermediate results.

## When should I use this?Copy Anchor Link

Use state rendering when you want to:

  * Show real-time progress (e.g. "Researching... 2/5 complete")
  * Display drafts that update as the agent works
  * Build dashboards that reflect agent state
  * Render structured output outside of the chat



## How it works in codeCopy Anchor Link

### Install the CopilotKit LangGraph SDKCopy Anchor Link

Copy Text
    
    
    npm install @copilotkit/sdk-js

### Wire CopilotKit state into your graphCopy Anchor Link

Shared state requires that your graph's state annotation extends `CopilotKitStateAnnotation`'s `spec`. That's what gives the runtime a place to forward state updates from `agent.setState(...)`.

shared-state-read-write.ts

Copy Text
    
    
    export interface Preferences {
      name?: string;
      tone?: "formal" | "casual" | "playful";
      language?: string;
      interests?: string[];
    }
    
    const AgentStateAnnotation = Annotation.Root({
      ...CopilotKitStateAnnotation.spec,
      preferences: Annotation<Preferences | undefined>,
      notes: Annotation<string[]>,
    });
    
    export type AgentState = typeof AgentStateAnnotation.State;

See `src/agent/shared-state-read-write.ts` for the bidirectional pattern: a `set_notes` tool emits a `Command({ update: ... })` to push agent-authored state, and a preferences-injecting chat node reads UI-authored state every turn.

  1. On the backend, write the value to a key in the [agent state](https://docs.copilotkit.ai/langgraph-typescript/shared-state). To stream a tool argument into a state key token by token, see [State Streaming](https://docs.copilotkit.ai/langgraph-typescript/shared-state/streaming).

  2. On the frontend, import `useAgent` from `@copilotkit/react-core/v2`:

Copy Text
         
         import { useAgent, UseAgentUpdate } from "@copilotkit/react-core/v2";

  3. Subscribe to the agent state. Each time the state changes, your component renders again with the latest value:

page.tsx

Copy Text
         
         // Subscribe to BOTH state changes and run-status changes. The former
           // drives the per-token document rerender; the latter toggles the
           // "LIVE" badge when the agent starts / stops.
           const { agent } = useAgent({
             agentId: "shared-state-streaming",
             updates: [UseAgentUpdate.OnStateChanged, UseAgentUpdate.OnRunStatusChanged],
           });

  4. Read the key from `agent.state` and render it:

Copy Text
         
         const document = (agent.state as { document?: string }).document ?? "";




To check it, ask the agent to write a short poem. Your component renders the poem each time the agent updates `document` in its state.

To render the state inside the chat instead, pass a `children` function to the chat's `messageView` slot and add your UI next to the messages. For example, to list the searches an agent keeps in a `searches` key:

Copy Text
    
    
    <CopilotChat
      agentId="sample_agent"
      messageView={{
        children: ({ messageElements, interruptElement }) => (
          <div>
            {messageElements}
            {state.searches?.map((search, index) => (
              <div key={index}>{search.done ? "✅" : "❌"} {search.query}</div>
            ))}
            {interruptElement}
          </div>
        ),
      }}
    />

Here `state` is `agent.state` from `useAgent`.

**Free course:** See this pattern built end-to-end in [Build Interactive Agents with Generative UI](https://www.deeplearning.ai/short-courses/build-interactive-agents-with-generative-ui/). This free DeepLearning.AI short course is taught by CopilotKit's CEO. It covers the full Generative UI spectrum (Controlled, Declarative, and Open-Ended).

How is this guide?

GoodBad

[Previous PageTool Call Rendering](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/tool-rendering)[Next PageComponents and surfaces](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/components)
