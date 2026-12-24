---
url: https://docs.copilotkit.ai/concepts/which-hook/
title: Which Hook for Which Job
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:38.401616+00:00
---

# Which Hook for Which Job

> Source: https://docs.copilotkit.ai/concepts/which-hook/

Concepts

# Which Hook for Which Job

Choose the right CopilotKit v2 hook for tools, rendering, human review, and custom chat surfaces.

Copy MarkdownOpen

CopilotKit v2 has a focused set of hooks for letting the agent _do things_ in your app and for _rendering_ what it does. They split into two groups: hooks that register behavior, and hooks that register how a tool call looks in the chat. Use this page as the quick map, then follow each hook to its entry in the [hooks reference](https://docs.copilotkit.ai/reference/v2).

## The 30-second versionCopy Anchor Link

Hook| Use it when you want to  
---|---  
[`useFrontendTool`](https://docs.copilotkit.ai/reference/hooks/useFrontendTool)| Give the agent a client-side tool to call (run logic in the browser), with optional inline UI.  
[`useRenderTool`](https://docs.copilotkit.ai/reference/hooks/useRenderTool)| Render the UI for a specific tool call by name (typed), without defining the tool's handler.  
[`useDefaultRenderTool`](https://docs.copilotkit.ai/reference/hooks/useDefaultRenderTool)| Provide one wildcard renderer for any tool call that has no specific renderer.  
[`useComponent`](https://docs.copilotkit.ai/reference/hooks/useComponent)| Register a React component as a frontend tool that the agent calls to show it.  
[`useHumanInTheLoop`](https://docs.copilotkit.ai/reference/hooks/useHumanInTheLoop)| Pause the agent on a tool call and wait for the user to approve, edit, or supply input.  
[`useInterrupt`](https://docs.copilotkit.ai/reference/hooks/useInterrupt)| Handle an agent-initiated interrupt and resume execution once the user responds.  
[`useRenderToolCall`](https://docs.copilotkit.ai/reference/hooks/useRenderToolCall)| Get a render function for tool calls to drive your own custom chat surface (headless).  
  
## How to chooseCopy Anchor Link

Start with the verb.

  * **"The agent should _run_ something in my app."** Use [`useFrontendTool`](https://docs.copilotkit.ai/reference/hooks/useFrontendTool). You define the tool's schema and handler; the agent calls it. Add a `render` to also show inline UI for the call. If the tool only shows a React component, use [`useComponent`](https://docs.copilotkit.ai/reference/hooks/useComponent).
  * **"The agent's tool call should _look_ like something."** Use a render hook. Use [`useRenderTool`](https://docs.copilotkit.ai/reference/hooks/useRenderTool) to render one named tool, or [`useDefaultRenderTool`](https://docs.copilotkit.ai/reference/hooks/useDefaultRenderTool) as the catch-all for anything you didn't render explicitly.
  * **"The agent should _stop and ask me_ before continuing."** Use [`useHumanInTheLoop`](https://docs.copilotkit.ai/reference/hooks/useHumanInTheLoop) for tool-level approval/edit gates, or [`useInterrupt`](https://docs.copilotkit.ai/reference/hooks/useInterrupt) for agent-driven interrupts you resume with user input. See [Human in the Loop](https://docs.copilotkit.ai/human-in-the-loop) for both patterns.
  * **"I'm building my _own_ chat UI."** Use [`useRenderToolCall`](https://docs.copilotkit.ai/reference/hooks/useRenderToolCall). It returns the renderer function so you can place tool-call output anywhere in a headless layout.



### Tool vs. rendererCopy Anchor Link

Two hooks in this set _register a tool_ the agent can call:

  * `useFrontendTool`: you give the schema and the handler.
  * `useComponent`: a tool that renders your component. It wraps `useFrontendTool`.



The render-only hooks do not define a tool. They only _render_ tool calls:

  * `useRenderTool`
  * `useDefaultRenderTool`
  * `useRenderToolCall`



The tool call can come from your frontend or from the agent. So you can pair a backend tool with `useRenderTool` and never write a handler on the client.

How is this guide?

GoodBad

[Previous PageGenerative UI](https://docs.copilotkit.ai/concepts/generative-ui-overview)[Next PageOpen source vs Intelligence](https://docs.copilotkit.ai/concepts/oss-vs-enterprise)
