---
url: https://docs.copilotkit.ai/webmcp/
title: WebMCP
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:38.651236+00:00
---

# WebMCP

> Source: https://docs.copilotkit.ai/webmcp/

# WebMCP

Let any browser agent call your frontend tools. It takes one line per tool.

Copy MarkdownOpen

Browser agents that visit your site have to guess which buttons to click. [WebMCP](https://webmachinelearning.github.io/webmcp/) is a browser API that lets your site give them tools to call.

If you have a [frontend tool](https://docs.copilotkit.ai/frontend-tools), add one line:

Copy Text
    
    
    useFrontendTool({
      name: "searchOrders",
      description: "Search the signed-in user's orders by status",
      parameters: z.object({ status: z.enum(["open", "shipped", "delivered"]) }),
      handler: async ({ status }) => JSON.stringify(await searchOrders(status)),
      webmcp: true,
    });

That line is the full integration. Your agent calls the tool as before. Any browser agent that supports WebMCP can now call it too, with the same handler.

WebMCP is experimental. It works in Chrome 149 and later, with a flag or an origin trial. In other browsers, `webmcp: true` does nothing and your tool works as before.

## Start with your coding agentCopy Anchor Link

Copy this prompt into your coding agent. It finds your frontend tools, asks which ones to expose, and makes sure that a browser agent can call them.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## Expose a toolCopy Anchor Link

### Add `webmcp: true`Copy Anchor Link

Add the line to a tool inside your `CopilotKitProvider`.

OrderSearch.tsx

Copy Text
    
    
    "use client";
    
    import { useFrontendTool } from "@copilotkit/react-core/v2";
    import { z } from "zod";
    
    export function OrderSearch() {
      useFrontendTool({
        name: "searchOrders",
        description: "Search the signed-in user's orders by status",
        parameters: z.object({
          status: z.enum(["open", "shipped", "delivered"]),
        }),
        handler: async ({ status }) => {
          const orders = await searchOrders(status);
          return JSON.stringify(orders);
        },
        webmcp: true,
      });
    
      return null;
    }

The tool must have a `description`. WebMCP rejects a tool without one.

### Turn on WebMCP in ChromeCopy Anchor Link

  1. Open Chrome 149 or later.
  2. Go to `chrome://flags/#enable-webmcp-testing` and enable the flag.
  3. Restart Chrome.



### Call your toolCopy Anchor Link

  1. Install Chrome's [Model Context Tool Inspector](https://developer.chrome.com/docs/ai/webmcp#imitate-agent-chat-with-the-inspector-extension).
  2. Open your app, then open the inspector. `searchOrders` is in the list.
  3. Call it with `{ "status": "open" }`.



The inspector shows the result from your handler. Your site now works with any browser agent that supports WebMCP.

## Expose every toolCopy Anchor Link

To skip the line on each tool, set `defaultWebMCPTools` once.

layout.tsx

Copy Text
    
    
    <CopilotKitProvider runtimeUrl="/api/copilotkit" defaultWebMCPTools>
      {children}
    </CopilotKitProvider>

To keep one tool for your agent only, add `webmcp: false` to it:

Copy Text
    
    
    useFrontendTool({
      name: "deleteOrder",
      description: "Delete one of the signed-in user's orders",
      parameters: z.object({ orderId: z.string() }),
      handler: async ({ orderId }) => deleteOrder(orderId),
      webmcp: false,
    });

The `webmcp` value on a tool always wins over `defaultWebMCPTools`.

## Use it with no agentCopy Anchor Link

WebMCP does not need a CopilotKit agent or a Runtime. A browser agent calls your handler directly on the page. To expose a tool from plain browser code, register it with the core:

webmcp.ts

Copy Text
    
    
    import { CopilotKitCore } from "@copilotkit/core";
    import { z } from "zod";
    
    export const copilotkit = new CopilotKitCore({
      tools: [
        {
          name: "searchOrders",
          description: "Search the signed-in user's orders by status",
          parameters: z.object({
            status: z.enum(["open", "shipped", "delivered"]),
          }),
          handler: async ({ status }) => {
            const orders = await searchOrders(status);
            return JSON.stringify(orders);
          },
          webmcp: true,
        },
      ],
    });

Keep the `copilotkit` instance alive for as long as the tool must stay available.

## Protect every handlerCopy Anchor Link

Any browser agent on your page can call an exposed tool. The call goes directly to your handler and skips your chat, so a confirmation step in your chat does not run.

Before you expose a tool, do these in the handler or in the API that it calls:

  * Make sure that the user is signed in and is allowed to do the action.
  * Make sure that the input is valid.
  * Ask the user before an action that deletes or changes data.



Chrome's [tool security guide](https://developer.chrome.com/docs/ai/webmcp/secure-tools) has the full list.

## ReferenceCopy Anchor Link

### Which tools are exposedCopy Anchor Link

Tool| Exposed to browser agents  
---|---  
Sets `webmcp: true`| Yes  
No `webmcp` value, and `defaultWebMCPTools` is on| Yes  
Sets `webmcp: false`| No  
No `description`| No  
`available: false`| No, until it is available again  
No `handler` (render-only)| No  
Human-in-the-loop| No. Do not set `webmcp: true` on one. The browser agent waits for an answer that never comes.  
CopilotKit's built-in tools| Never  
  
### AnnotationsCopy Anchor Link

Annotations tell a browser agent how to treat a tool. Pass them in place of `true`:

Copy Text
    
    
    webmcp: {
      annotations: { readOnlyHint: true },
    },

  * `readOnlyHint`: the handler cannot change state.
  * `untrustedContentHint`: the result can contain content from users or from other sites.



Annotations are hints. They do not protect a handler.

### More detailsCopy Anchor Link

### My tool does not appear in the inspector

Make sure that:

  1. The WebMCP flag is on and `document.modelContext` exists in the console.
  2. The tool has a `description`.
  3. The tool is available.
  4. The tool sets `webmcp: true`, or `defaultWebMCPTools` is on.
  5. The page is an [origin-isolated document](https://developer.chrome.com/docs/ai/webmcp#origin-isolation). A cross-origin iframe also needs `allow="tools"`.



### Turn WebMCP on and off at runtime

On a `CopilotKitCore` instance:

  * `copilotkit.stopWebMCP()` removes every tool from WebMCP.
  * `copilotkit.startWebMCP()` adds them again.
  * `copilotkit.setDefaultWebMCPTools(true)` changes the default. Pass `false` to turn it off.



CopilotKit also removes a tool from WebMCP when the tool unmounts or becomes unavailable.

### Tools with an agentId, or with the same name

WebMCP tools belong to the page. An `agentId` on a tool does not limit which browser agents can call it.

If two tools have the same name under different agent IDs, CopilotKit exposes one of them:

  1. A tool that sets `webmcp: true` or annotations wins over a tool that only follows `defaultWebMCPTools`.
  2. If neither one does, the first tool wins.



`webmcp: false` hides only the tool that sets it.

### React Native

React Native has no `document.modelContext`, so `webmcp` does nothing there. WebMCP works in the React, Vue, and Angular browser integrations and with `CopilotKitCore`.

For tool design advice, see Chrome's [WebMCP best practices](https://developer.chrome.com/docs/ai/webmcp/best-practices).

How is this guide?

GoodBad

[Previous PageGoverned Action Approval UI](https://docs.copilotkit.ai/human-in-the-loop/governed-actions)[Next PageServer Tools](https://docs.copilotkit.ai/server-tools)
