---
url: https://docs.copilotkit.ai/google-adk/generative-ui/tool-based/
title: Components as Tools
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:14.770032+00:00
---

# Components as Tools

> Source: https://docs.copilotkit.ai/google-adk/generative-ui/tool-based/

Controlled

# Components as Tools

Let your agent render rich React components directly in the chat by calling them as tools.

Copy MarkdownOpen

Tool-Based Generative UI

DemoCode

[](https://showcase-google-adk-production.up.railway.app/demos/gen-ui-tool-based "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/google-adk/src/app/demos/gen-ui-tool-based "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

Tool-based Generative UI is the simplest form of Generative UI: you register a React component with `useComponent`, and CopilotKit exposes it to the agent as a tool. When the agent calls the tool, CopilotKit renders your component inline in the chat, passing the tool's arguments straight through as typed props.

Unlike [tool rendering](https://docs.copilotkit.ai/google-adk/generative-ui/tool-rendering), which wraps a real backend tool in a custom UI, tool-based GenUI is the component. There is no handler, no user interaction, no server-side execution. The agent decides when to show it, populates the data, and CopilotKit renders it.

## When should I use this?Copy Anchor Link

Use `useComponent` when you want to:

  * Display rich UI (cards, charts, tables, dashboards) inline in the chat
  * Show structured data the agent has derived from its reasoning
  * Render previews, status indicators, or visual summaries
  * Let the agent present information beyond plain text



For components that need user interaction, see [Human-in-the-loop](https://docs.copilotkit.ai/google-adk/human-in-the-loop). For operational transparency around a real backend tool, see [Tool rendering](https://docs.copilotkit.ai/google-adk/generative-ui/tool-rendering).

## How it works in codeCopy Anchor Link

### Install the ADK + AG-UI bridgeCopy Anchor Link

Copy Text
    
    
    pip install ag-ui-adk

### Add `AGUIToolset()` to your agentCopy Anchor Link

`AGUIToolset()` exposes CopilotKit's frontend tools to the model. Add it to your `LlmAgent`'s `tools=` list. Use an ADK-supported model available to your project.

The callback below preserves the Gemini termination safeguard: it stops on final text with a `STOP` finish reason, while leaving partial responses and pending tool calls alone. It is defined here in full, not imported from `ag-ui-adk` or a showcase-only module.

Copy Text
    
    
    from ag_ui_adk import AGUIToolset
    from google.adk.agents import LlmAgent
    from google.adk.agents.callback_context import CallbackContext
    from google.adk.models.llm_response import LlmResponse
    
    
    def stop_on_terminal_text(
        callback_context: CallbackContext, llm_response: LlmResponse
    ) -> None:
        content = llm_response.content
        if llm_response.partial or not content or content.role != "model":
            return
        finish_reason = llm_response.finish_reason
        if getattr(finish_reason, "name", finish_reason) != "STOP":
            return
        parts = content.parts or []
        if not any(part.text for part in parts) or any(part.function_call for part in parts):
            return
        # ADK's invocation context is private; tolerate SDK changes.
        invocation = getattr(callback_context, "_invocation_context", None)
        if invocation is not None:
            try:
                invocation.end_invocation = True
            except AttributeError:
                pass
    
    
    agent = LlmAgent(
        name="assistant",
        model="gemini-3.1-flash-lite",
        instruction="Help the user and call the available frontend tools when appropriate.",
        tools=[AGUIToolset()],
        after_model_callback=stop_on_terminal_text,
    )

The built-in agent needs no backend step. Import the hook and Zod in the component that registers the tool:

Copy Text
    
    
    import { useComponent } from "@copilotkit/react-core/v2";
    import { z } from "zod";

`useComponent` takes a name, a Zod schema for its props, and the component to render. The hook registers it as a frontend tool, so the agent can call it. The schema becomes the tool's parameters, which tell the model which arguments to send.

`parameters` is optional, but leaving it out advertises the tool with an empty parameter schema (`{ "type": "object", "properties": {} }`). The model then has nothing to fill in, so it calls the tool with no arguments and your component renders with no props. Pass a schema for any component that needs data.

Define the props of your component as a Zod schema:

bar-chart.tsx

Copy Text
    
    
    import { z } from "zod";
    
    export const barChartPropsSchema = z.object({
      title: z.string().describe("Chart title"),
      description: z.string().describe("Brief description or subtitle"),
      data: z.array(
        z.object({
          label: z.string(),
          value: z.number(),
        }),
      ),
    });

Pass the schema and your component to `useComponent`:

page.tsx

Copy Text
    
    
      useComponent({
        name: "render_bar_chart",
        description: "Display a bar chart with labeled numeric values.",
        parameters: barChartPropsSchema,
        render: BarChart,
      });

`BarChart` is your own React component. It reads only its props and can stream in as the agent fills the payload. The demo builds it with [Recharts](https://recharts.org). It does not know anything about CopilotKit.

The `name` you pass to `useComponent` is what the agent sees as the tool name. Make it a verb like `render_bar_chart` or `show_weather` so the LLM reliably picks it when the user asks for that visualization.

To check it, ask the agent for a bar chart of quarterly sales. The bar chart renders inline in the chat with the data from the agent.

## Rendering in a headless chatCopy Anchor Link

CopilotKit's built-in chat components render registered components for you. A headless or custom chat renders the message list itself, so no tool call renders unless you render it. The component is registered and the agent calls it, but the chat stays empty.

Render the tool calls on each assistant message with `CopilotChatToolCallsView`:

Copy Text
    
    
    import { CopilotChatToolCallsView } from "@copilotkit/react-core/v2";
    
    <CopilotChatToolCallsView message={assistantMessage} messages={allMessages} />;

It looks up the sibling `tool`-role message for each tool call and hands both to the registered renderer. For finer placement, call `useRenderToolCall()` and render each tool call yourself. See [Headless UI](https://docs.copilotkit.ai/google-adk/custom-look-and-feel/headless-ui).

How is this guide?

GoodBad

[Previous PageFrontend-tools](https://docs.copilotkit.ai/google-adk/frontend-tools)[Next PageTool Call Rendering](https://docs.copilotkit.ai/google-adk/generative-ui/tool-rendering)
