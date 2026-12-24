---
url: https://docs.copilotkit.ai/claude-sdk-typescript/frontend-tools/
title: Frontend Tools
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:31.636029+00:00
---

# Frontend Tools

> Source: https://docs.copilotkit.ai/claude-sdk-typescript/frontend-tools/

# Frontend Tools

Let your agent interact with and update your application's UI.

Copy MarkdownOpen

Frontend Tools (In-App Actions)

DemoCode

[](https://showcase-claude-sdk-typescript-production.up.railway.app/demos/frontend-tools "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/claude-sdk-typescript/src/app/demos/frontend-tools "View the code on GitHub")

Waking up the demo

See this in Inspector

Open Inspector on localhost. Go to **Inspect** , then **Frontend Tools**. Your tool and its schema are listed.

More detail: [Inspector](https://docs.copilotkit.ai/claude-sdk-typescript/inspector).

## What is this?Copy Anchor Link

A frontend tool is a function that you register in the browser. Your agent can call it, and the function runs in the user's browser. Because the handler runs in the browser, it has direct access to component state, browser APIs, and any third-party UI library the page already uses. That's how an agent can "reach into" the app: update React state, trigger animations, read `localStorage`, pop a toast, or steer the user's view.

This page covers the "agent drives the UI" shape of frontend tools. To render a component for a tool call, see [Generative UI](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui). To ask the user before a tool runs, see [Human-in-the-loop](https://docs.copilotkit.ai/claude-sdk-typescript/human-in-the-loop).

## When should I use this?Copy Anchor Link

Use frontend tools when your agent needs to:

  * Read or modify React component state
  * Access browser APIs like `localStorage`, `sessionStorage`, or cookies
  * Trigger UI updates, animations, or transitions
  * Show alerts, toasts, or notifications
  * Interact with third-party frontend libraries



## How it works in codeCopy Anchor Link

### Forward browser tools to ClaudeCopy Anchor Link

Frontend tools registered with `useFrontendTool` arrive in the AG-UI run input. This demo's server calls the Anthropic Messages API directly for runs that carry frontend tools, so it converts each AG-UI tool definition into a Messages API tool schema first.

The published `ClaudeAgentAdapter` from `@ag-ui/claude-agent-sdk` needs no such conversion. It registers each frontend tool on its own in-process MCP tool server as `mcp__ag_ui__<name>`, allows it, and ends the run when Claude calls it so the browser can execute the tool. Pass the run input to the adapter and frontend tools work with no extra wiring.

agent_server.ts

Copy Text
    
    
    function buildTools(tools: RunAgentInput["tools"]): Anthropic.Tool[] {
      if (!tools || tools.length === 0) return [];
    
      return tools.map((tool) => {
        let inputSchema: Anthropic.Tool.InputSchema = {
          type: "object",
          properties: {},
        };
        if (tool.parameters) {
          try {
            const parsed =
              typeof tool.parameters === "string"
                ? JSON.parse(tool.parameters)
                : tool.parameters;
            inputSchema = parsed as Anthropic.Tool.InputSchema;
          } catch (parseErr) {
            // Don't silently swap in an empty schema — Claude will then accept
            // any input shape, which compounds whatever caller bug produced
            // the malformed JSON. Warn loudly so the tool definition gets
            // fixed instead of being papered over.
            const message =
              parseErr instanceof Error ? parseErr.message : String(parseErr);
            console.warn(
              `[agent_server] failed to parse tool.parameters for ${tool.name}; using empty schema. error=${message}`,
            );
          }
        }
        return {
          name: tool.name,
          description: tool.description ?? "",
          input_schema: inputSchema,
        };
      });
    }

Register a frontend tool with `useFrontendTool`. Give it a name, a Zod schema for parameters, and a handler. The agent can then call it like any other tool and your frontend runs it in the browser.

page.tsx

Copy Text
    
    
    import React, { useState } from "react";
    import {
      CopilotKit,
      CopilotSidebar,
      useFrontendTool,
    } from "@copilotkit/react-core/v2";
    import { z } from "zod";
    import { Background, DEFAULT_BACKGROUND } from "./background";
    import { useFrontendToolsSuggestions } from "./suggestions";
    
    function Chat() {
      const [background, setBackground] = useState<string>(DEFAULT_BACKGROUND);
    
      useFrontendTool({
        name: "change_background",
        description:
          "Change the page background. Accepts any valid CSS background value — colors, linear or radial gradients, etc.",
        parameters: z.object({
          background: z
            .string()
            .describe("The CSS background value. Prefer gradients."),
        }),
        handler: async ({ background }) => {
          setBackground(background);
          return { status: "success" };
        },
      });

The handler receives the parsed, type-safe parameters and can do anything the browser can: update state, call an API, touch the DOM. Its return value is sent back to the agent as the tool result so the model can reason about what happened.

page.tsx

Copy Text
    
    
        handler: async ({ background }) => {
          setBackground(background);
          return { status: "success" };
        },

Ask the agent to change the background to a blue gradient. The page background changes, and the agent gets `{ status: "success" }` as the tool result.

## Registering a list of toolsCopy Anchor Link

`useFrontendTool` registers one tool per call, so it cannot be called in a loop over a list whose length changes between renders. When the set of tools comes from state, from props, or from a backend response, use [`useFrontendTools`](https://docs.copilotkit.ai/reference/hooks/useFrontendTools) instead. It takes an array and runs a single effect over it, so the array can be empty on one render and hold twenty entries on the next.

Copy Text
    
    
    useFrontendTools(
      reports.map((report) => ({
        name: `open_${report.id}`,
        description: `Open the ${report.title} report`,
        handler: async () => navigate(`/reports/${report.id}`),
      })),
      [navigate],
    );

On each render:

  * A tool that leaves the array is unregistered.
  * A tool that joins the array is registered.
  * A re-render that produces an equal list does not re-register anything.



A description built from your data stays current on its own. The second argument is for values a handler closes over, such as `navigate` above.

How is this guide?

GoodBad

[Previous PageHeadless Threads](https://docs.copilotkit.ai/claude-sdk-typescript/headless-threads)[Next PageComponents as Tools](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui/tool-based)
