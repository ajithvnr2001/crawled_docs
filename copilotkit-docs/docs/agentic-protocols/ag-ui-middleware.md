---
url: https://docs.copilotkit.ai/agentic-protocols/ag-ui-middleware/
title: AG-UI Middleware
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:00.363406+00:00
---

# AG-UI Middleware

> Source: https://docs.copilotkit.ai/agentic-protocols/ag-ui-middleware/

Concepts/[Agentic Protocols](https://docs.copilotkit.ai/agentic-protocols)

# AG-UI Middleware

Configure AG-UI middleware for your CopilotKit application.

Copy MarkdownOpen

To log every agent event, block a request, or rewrite events before they reach the user, add middleware to the agent with `agent.use(middleware)`. CopilotKit runs it in the [Copilot Runtime](https://docs.copilotkit.ai/backend/copilot-runtime) on your server, so the browser cannot change it.

Middleware is an [AG-UI protocol](https://docs.copilotkit.ai/ag-ui) concept from `@ag-ui/client`. For the protocol-level reference (lifecycle, `runNextWithState`, the `Middleware` base class), see the [upstream middleware guide](https://docs.ag-ui.com/sdk/js/client/middleware).

## Defining a MiddlewareCopy Anchor Link

A middleware extends the `Middleware` base class from `@ag-ui/client` and implements `run(input, next)`. It receives the incoming `RunAgentInput` and returns an `Observable<BaseEvent>` of [AG-UI events](https://docs.copilotkit.ai/backend/ag-ui), typically by subscribing to `runNextWithState(input, next)` and transforming the stream:

my-middleware.ts

Copy Text
    
    
    import {
      Middleware,
      RunAgentInput,
      AbstractAgent,
      BaseEvent,
    } from "@ag-ui/client";
    import { Observable } from "rxjs";
    
    export class LoggingMiddleware extends Middleware {
      run(input: RunAgentInput, next: AbstractAgent): Observable<BaseEvent> {
        return new Observable<BaseEvent>((subscriber) => {
          const sub = this.runNextWithState(input, next).subscribe({
            next: ({ event }) => {
              console.log("[agent event]", event.type);
              subscriber.next(event);
            },
            error: (err) => subscriber.error(err),
            complete: () => subscriber.complete(),
          });
          return () => sub.unsubscribe();
        });
      }
    }

## Attaching Middleware to an AgentCopy Anchor Link

Call `.use(...)` on the agent before registering it with the runtime:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
      InMemoryAgentRunner,
    } from "@copilotkit/runtime/v2";
    import { LangGraphAgent } from "@copilotkit/runtime/langgraph";
    import { LoggingMiddleware } from "./my-middleware";
    
    const agent = new LangGraphAgent({
      deploymentUrl: process.env.LANGGRAPH_DEPLOYMENT_URL!,
      graphId: "sample_agent",
    });
    agent.use(new LoggingMiddleware());
    
    const runtime = new CopilotRuntime({
      agents: { default: agent },
      runner: new InMemoryAgentRunner(),
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;

Send a message in the chat. Your server log prints one `[agent event]` line for each event, such as `RUN_STARTED` and `TEXT_MESSAGE_CONTENT`.

## Built-in MiddlewareCopy Anchor Link

The runtime ships first-class middleware options you can enable directly on `CopilotRuntime` without calling `.use()` on each agent:

  * **`a2ui`** : apply `A2UIMiddleware` to all (or a subset of) registered agents. See [Copilot Runtime → A2UI](https://docs.copilotkit.ai/backend/copilot-runtime#a2ui).
  * **`mcpApps`** : configure MCP servers for all agents from a single place. See [Copilot Runtime → mcpApps](https://docs.copilotkit.ai/backend/copilot-runtime#mcpapps).



How is this guide?

GoodBad

[Previous PageAG-UI](https://docs.copilotkit.ai/agentic-protocols/ag-ui)[Next PageMCP](https://docs.copilotkit.ai/agentic-protocols/mcp)
