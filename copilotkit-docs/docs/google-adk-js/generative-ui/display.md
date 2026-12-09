---
url: https://docs.copilotkit.ai/google-adk-js/generative-ui/display/
title: Display components
method: scrapling+scrapegraph
fetched_at: 2026-12-09T16:20:03.613587+00:00
---

# Display components

> Source: https://docs.copilotkit.ai/google-adk-js/generative-ui/display/

# Display components

Register React components that your agent can render in the chat.

Copy MarkdownOpen

Not available for ADK JS yet

The code on this page comes from the showcase's `gen-ui-tool-based` demo, and ADK JS doesn't have it yet. See this page for [CopilotKit's Built-in Agent](https://docs.copilotkit.ai/generative-ui/display), [LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/generative-ui/display), [LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/display).

## What is this?Copy Anchor Link

A display component is a React component that your agent can call as a tool. When the agent calls the tool, CopilotKit renders your component directly in the chat with the tool's arguments as props. You do not write a handler, and the user does not need to do anything.

page.tsxchart.tsx

Copy Text
    
    
    import { useComponent } from "@copilotkit/react-core/v2";
    import { Chart, ChartProps } from "./chart";
    
    useComponent({
    name: "showChart",
    description: "Populate data and show the user a chart",
    parameters: ChartProps,
    render: Chart
    });
    

## When should I use this?Copy Anchor Link

Use a display component when you want to:

  * Display rich UI (cards, charts, tables) inline in the chat
  * Show structured data from agent responses
  * Render previews, status indicators, or visual feedback
  * Let the agent present information beyond plain text



## How it works in codeCopy Anchor Link

### Keep your agent as it isCopy Anchor Link

`@ag-ui/adk-js` hands every tool your UI registers to the ADK agent. On each run it adds an `AGUIClientToolset` to the root agent's tools, so the model sees `useFrontendTool` tools next to your own. When the model calls one, the run pauses, the browser runs the handler, and the result goes back to ADK as the tool's response.

To give frontend tools to a sub-agent instead of the root agent, put `new AGUIClientToolset()` in that sub-agent's `tools`.

### Tell the model when to call itCopy Anchor Link

The tool arrives on every run, but a model with no instruction about it answers in prose and never calls it. Name the tool in the agent's `instruction` and say what it is for:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import { Agent } from "@google/adk";
    
    const agent = new Agent({
      name: "assistant",
      model: "gemini-3.8-flash",
      instruction:
        "You are a helpful assistant. When the user asks to change the " +
        "background, call change_background with a CSS background value.",
    });

### Register the tool in the browserCopy Anchor Link

ADK JS has no live demo on these pages yet, so the demo code below does not show for it. This is the `change_background` tool to start from:

app/page.tsx

Copy Text
    
    
    "use client";
    
    import { z } from "zod";
    import { useFrontendTool } from "@copilotkit/react-core/v2";
    
    export function BackgroundTool() {
      useFrontendTool({
        name: "change_background",
        description: "Change the page background.",
        parameters: z.object({
          background: z.string().describe("A CSS background value, such as a gradient."),
        }),
        handler: async ({ background }) => {
          document.body.style.background = background;
          return { status: "success" };
        },
      });
      return null;
    }

Render `<BackgroundTool />` anywhere inside your `CopilotKit` provider.

The display component receives the tool's arguments as typed props and mounts inline in the chat. Below is the bar chart from the demo. The agent sends the data, and the component draws it.

Ask the agent for a chart, for example `Show me a bar chart of quarterly sales for Q1, Q2, Q3, Q4`. The chart renders in the chat with the data that the agent filled in.

## Without parametersCopy Anchor Link

For simple components that don't need typed parameters, leave out `parameters`. The component then accepts any props:

Copy Text
    
    
    useComponent({
      name: "showGreeting",
      render: ({ message }: { message: string }) => (
        <div className="rounded border p-3 bg-blue-50">
          <p>{message}</p>
        </div>
      ),
    });

## Scoping to an agentCopy Anchor Link

In multi-agent setups, pass `agentId` to scope a component to one agent:

Copy Text
    
    
    useComponent({
      name: "renderProfile",
      parameters: z.object({ userId: z.string() }),
      render: ProfileCard,
      agentId: "support-agent",
    });

How is this guide?

GoodBad
