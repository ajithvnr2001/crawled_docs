---
url: https://docs.copilotkit.ai/agentic-protocols/mcp/
title: MCP
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:09:59.719665+00:00
---

# MCP

> Source: https://docs.copilotkit.ai/agentic-protocols/mcp/

Concepts/[Agentic Protocols](https://docs.copilotkit.ai/agentic-protocols)

# MCP

Integrate Model Context Protocol (MCP) servers into your React applications

Copy MarkdownOpen

## IntroductionCopy Anchor Link

Your agent needs tools and data that live in an MCP server, such as a docs search or a ticket system. Add the server to your agent, and the agent can call its tools from the chat.

For the protocol itself, see the [Model Context Protocol](https://modelcontextprotocol.io/introduction) website. To decide whether your server needs its own UI, see When you do (and don't) need an MCP App below.

Looking for MCP Apps?

If you want MCP servers to return **interactive UI components** that render directly in the chat, check out [MCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps).

![CopilotKit with Agentic Protocols](https://docs.copilotkit.ai/images/any-agentic-backend-light.png)![CopilotKit with Agentic Protocols](https://docs.copilotkit.ai/images/any-agentic-backend-dark.png)

MCP is one of three prominent [agentic protocols](https://docs.copilotkit.ai/agentic-protocols) CopilotKit supports to connect agents to user-facing frontends

## Quickstart with CopilotKitCopy Anchor Link

### Get an MCP ServerCopy Anchor Link

First, we need to make sure we have an MCP server to connect to. You can use any MCP SSE endpoint you have configured.

### Get an MCP Server from Composio

Composio provides a registry of ready-to-use MCP servers with simple authentication and setup.

To get started, go to [Composio](https://mcp.composio.dev/), find a server that suits your needs and copy the SSE URL before continuing here.

### Connect to MCP ServersCopy Anchor Link

Add the MCP server to the agent in your runtime route:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      BuiltInAgent,
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    
    const runtime = new CopilotRuntime({
      agents: {
        default: new BuiltInAgent({
          model: "openai/gpt-6-luna",
          mcpServers: [
            {
              type: "sse",
              // Try a sample MCP server at https://mcp.composio.dev/
              url: "your_mcp_sse_url",
              // Optional: send a token to the server
              // headers: { Authorization: `Bearer ${process.env.MCP_API_KEY}` },
            },
          ],
        }),
      },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;

The agent opens a client for each server at the start of a run and closes it when the run ends. For the HTTP transport, multiple servers, and `mcpClients`, see [MCP servers](https://docs.copilotkit.ai/built-in-agent/mcp-servers).

### Set up the CopilotKit ProviderCopy Anchor Link

Wrap your application with the `CopilotKit` provider. Set `runtimeUrl` to the route above:

Copy Text
    
    
    "use client";
    
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    export default function App() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit">
          {/* Your app content */}
        </CopilotKit>
      );
    }

### Add the Chat InterfaceCopy Anchor Link

Add the `CopilotChat` component to your page:

Copy Text
    
    
    "use client";
    
    import { CopilotChat } from "@copilotkit/react-core/v2";
    
    export default function ChatInterface() {
      return (
        <div className="flex h-screen p-4">
          <CopilotChat
            className="flex-grow rounded-lg w-full"
          />
        </div>
      );
    }

### Visualize MCP Tool Calls (Optional)Copy Anchor Link

Create a component to display MCP tool calls in your UI. The `McpToolCall` component is in Advanced Usage:

ToolRenderer.tsx

Copy Text
    
    
    "use client";
    
    import { useDefaultRenderTool } from "@copilotkit/react-core/v2";
    import { McpToolCall } from "./McpToolCall";
    
    export function ToolRenderer() {
      /**
       * useDefaultRenderTool registers the wildcard ("*") renderer,
       * so it paints every tool call that has no renderer of its own.
       */
      useDefaultRenderTool({
        render: ({ name, status, parameters, result }) => (
          <McpToolCall status={status} name={name} args={parameters} result={result} />
        ),
      });
      return null;
    }

### Complete ImplementationCopy Anchor Link

Combine all components together:

Copy Text
    
    
    "use client";
    
    import { CopilotKit, CopilotChat } from "@copilotkit/react-core/v2";
    import { ToolRenderer } from "./ToolRenderer";
    
    export default function Page() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit">
          <div className="flex h-screen p-4">
            <CopilotChat
              className="flex-grow rounded-lg w-full"
            />
            <ToolRenderer />
          </div>
        </CopilotKit>
      );
    }

### Give it a tryCopy Anchor Link

Ask the agent to use one of the server's tools. The reply uses the tool result. With `ToolRenderer`, a tool card also appears in the chat.

## When you do (and don't) need an MCP AppCopy Anchor Link

"MCP server" covers three different things, and only one of them needs an [MCP App](https://docs.copilotkit.ai/generative-ui/mcp-apps). If you pick the wrong one, you build UI that you do not need, or you ship a tool that nobody can act on.

Work out which kind of server you have:

Your server…| What the user should see| What to build  
---|---|---  
Reads data and returns it| Nothing, or a status line. The answer belongs in the agent's reply.| Plain MCP tool. No renderer needed.  
Changes something (writes, sends, deletes)| What is about to happen, with a way to stop it| Plain MCP tool + a renderer, plus approval for anything irreversible  
Has its own interface (a form, a picker, a chart to interact with)| The interface itself| An MCP App with a UI resource  
  
### Read-only context serversCopy Anchor Link

This is the most common case, and it needs the least work. Examples are a docs search, a database query, or a "look up this customer" tool. The tool result is _context for the model_. The user does not read it directly. The agent folds it into its answer, and that answer is the UI.

Connect the server and stop there. If you want the call to be visible rather than invisible, a wildcard renderer gives every tool call a status card without writing one renderer per tool:

Copy Text
    
    
    import { useDefaultRenderTool } from "@copilotkit/react-core/v2";
    import { McpToolCall } from "./McpToolCall";
    
    useDefaultRenderTool({
      render: ({ name, status, parameters, result }) => (
        <McpToolCall status={status} name={name} args={parameters} result={result} />
      ),
    });

Use an MCP App here only if the _result_ is interactive, such as a chart that the user filters. A table that the user only reads does not need one.

### Action and mutation serversCopy Anchor Link

When a tool sends an email, files a ticket, or deletes a row, the user needs to see it, and usually needs to authorize it. Use a renderer plus human-in-the-loop for this case.

The renderer shows what happened. The approval step decides whether it happens at all, and belongs on anything the user can't undo. See [Human in the loop](https://docs.copilotkit.ai/human-in-the-loop) for the approval flow, and [Tool rendering](https://docs.copilotkit.ai/generative-ui/tool-rendering) for renderer options.

A useful test: if you're considering an MCP App purely to render a confirmation button, you want human-in-the-loop instead. Approval is a CopilotKit concern, not a server-supplied UI.

### Interactive MCP AppsCopy Anchor Link

An MCP App is the right answer when the _server_ owns the interface. The server exposes a tool with an associated UI resource. CopilotKit fetches and renders that resource in a sandboxed iframe, with no frontend code from you.

Use one when the interaction needs real UI (a seat picker, a configuration form, an embedded editor), and when the server author should define how it looks. The cost is that the server now ships and versions UI, so a read-only lookup does not justify it.

See [MCP Apps](https://docs.copilotkit.ai/generative-ui/mcp-apps) for setup.

These aren't exclusive. One server can expose plain tools and App-backed tools side by side; CopilotKit renders each call according to whether it carries a UI resource.

## Advanced UsageCopy Anchor Link

### Implementing the McpToolCall ComponentCopy Anchor Link

Click to see the McpToolCall component implementation

McpToolCall.tsx

Copy Text
    
    
    "use client";
    
    import { useState } from "react";
    
    interface ToolCallProps {
      status: "complete" | "inProgress" | "executing";
      name?: string;
      args?: any;
      result?: any;
    }
    
    export function McpToolCall({
      status,
      name = "",
      args,
      result,
    }: ToolCallProps) {
      const [isOpen, setIsOpen] = useState(false);
    
      // Format content for display
      const format = (content: any): string => {
        if (!content) return "";
        const text =
          typeof content === "object"
            ? JSON.stringify(content, null, 2)
            : String(content);
        return text
          .replace(/\\n/g, "\n")
          .replace(/\\t/g, "\t")
          .replace(/\\"/g, '"')
          .replace(/\\\\/g, "\\");
      };
    
      return (
        <div className="bg-[#1e2738] rounded-lg overflow-hidden w-full">
          <div
            className="p-3 flex items-center cursor-pointer"
            onClick={() => setIsOpen(!isOpen)}
          >
            <span className="text-white text-sm overflow-hidden text-ellipsis">
              {name || "MCP Tool Call"}
            </span>
            <div className="ml-auto">
              <div
                className={`w-2 h-2 rounded-full ${
                  status === "complete"
                    ? "bg-gray-300"
                    : status === "inProgress" || status === "executing"
                      ? "bg-gray-500 animate-pulse"
                      : "bg-gray-700"
                }`}
              />
            </div>
          </div>
    
          {isOpen && (
            <div className="px-4 pb-4 text-gray-300 font-mono text-xs">
              {args && (
                <div className="mb-4">
                  <div className="text-gray-400 mb-2">Parameters:</div>
                  <pre className="whitespace-pre-wrap max-h-[200px] overflow-auto">
                    {format(args)}
                  </pre>
                </div>
              )}
    
              {status === "complete" && result && (
                <div>
                  <div className="text-gray-400 mb-2">Result:</div>
                  <pre className="whitespace-pre-wrap max-h-[200px] overflow-auto">
                    {format(result)}
                  </pre>
                </div>
              )}
            </div>
          )}
        </div>
      );
    }

How is this guide?

GoodBad

[Previous PageAG-UI Middleware](https://docs.copilotkit.ai/agentic-protocols/ag-ui-middleware)[Next PageA2A](https://docs.copilotkit.ai/agentic-protocols/a2a)
