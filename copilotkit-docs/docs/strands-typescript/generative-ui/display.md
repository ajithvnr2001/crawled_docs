---
url: https://docs.copilotkit.ai/strands-typescript/generative-ui/display/
title: Display components
method: scrapling+scrapegraph
fetched_at: 2026-12-20T09:13:44.889126+00:00
---

# Display components

> Source: https://docs.copilotkit.ai/strands-typescript/generative-ui/display/

# Display components

Register React components that your agent can render in the chat.

Copy MarkdownOpen

Tool-Based Generative UI

DemoCode

[](https://showcase-strands-typescript-production.up.railway.app/demos/gen-ui-tool-based "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/strands-typescript/src/app/demos/gen-ui-tool-based "View the code on GitHub")

Waking up the demo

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

### Nothing to wire on the agentCopy Anchor Link

On every run the AG-UI Strands adapter registers a proxy tool in the agent's tool registry for each tool the request carries, so the agent declares none of its own. Frontend-registered tools reach the model by name, and the browser handles their calls.

src/agent/agent.ts

Copy Text
    
    
    import { Agent } from "@strands-agents/sdk";
    import { StrandsAgent } from "@ag-ui/aws-strands";
    
    const strandsAgent = new Agent({
      model: await createModel(),
      systemPrompt: SYSTEM_PROMPT,
      tools: [],
    });
    
    export const aguiAgent = new StrandsAgent({
      agent: strandsAgent,
      name: "chart_agent",
      description: "Renders charts from data.",
    });

A backend tool that already owns the name wins: the adapter never replaces a native tool with a proxy. Keep frontend tool names distinct from every tool in `tools`.

### Tell the model when to call itCopy Anchor Link

This is the part that is easy to miss. The tool arrives on every run, but a model with no instruction about it will answer in prose and never call it. Name the tool in `systemPrompt` and say what it is for.

src/agent/prompts.ts

Copy Text
    
    
    export const SYSTEM_PROMPT = `You are a data visualization assistant.
    
    When the user asks for a chart, call the frontend \`render_bar_chart\` tool
    with a concise title and a \`data\` array of \`{label, value}\` items.
    
    Keep chat responses brief and let the chart do the talking.`;

The display component receives the tool's arguments as typed props and mounts inline in the chat. Below is the bar chart from the demo. The agent sends the data, and the component draws it.

page.tsx

Copy Text
    
    
      useComponent({
        name: "render_bar_chart",
        description: "Display a bar chart with labeled numeric values.",
        parameters: barChartPropsSchema,
        render: BarChart,
      });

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
