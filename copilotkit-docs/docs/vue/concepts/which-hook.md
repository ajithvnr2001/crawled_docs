---
url: https://docs.copilotkit.ai/vue/concepts/which-hook/
title: Which Hook for Which Job
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.691538+00:00
---

# Which Hook for Which Job

> Source: https://docs.copilotkit.ai/vue/concepts/which-hook/

Concepts

# Which Hook for Which Job

Choose the right CopilotKit Vue composable for tools, rendering, human review, and custom chat surfaces.

Copy MarkdownOpen

CopilotKit Vue has composables for registering agent behavior and for deciding how agent output appears in chat. Call them from a component rendered below `CopilotKitProvider`, where Vue can inject the CopilotKit context.

## The 30-second versionCopy Anchor Link

Composable| Use it when you want to  
---|---  
`useFrontendTool`| Give the agent a browser-side tool, optionally with inline UI.  
`useRenderTool`| Render a named tool call, or use `name: "*"` as the fallback.  
`useDefaultRenderTool`| Install the built-in or a custom fallback for otherwise-unrendered tool calls.  
`useComponent`| Register a Vue component as a named frontend tool renderer.  
`useHumanInTheLoop`| Pause a frontend tool until a user supplies a response.  
`useInterrupt`| Handle an agent interrupt and resume or cancel it.  
`useRenderActivityMessage`| Resolve a registered activity-message renderer for a custom surface.  
`useRenderCustomMessages`| Resolve registered before/after message renderers for a custom surface.  
  
## How to chooseCopy Anchor Link

  * **The agent should run something in my app.** Use [`useFrontendTool`](https://docs.copilotkit.ai/vue/frontend-tools). Define its schema and handler. Add `render` when the call also needs inline UI.
  * **A tool call should look different.** Use [`useRenderTool`](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering) for one named call, [`useComponent`](https://docs.copilotkit.ai/vue/generative-ui/tool-based) for a component-first frontend tool, or [`useDefaultRenderTool`](https://docs.copilotkit.ai/vue/generative-ui/tool-rendering) for the fallback. In the prebuilt chat, named `tool-call-<toolName>` and `tool-call` [slots](https://docs.copilotkit.ai/vue/custom-look-and-feel/slots) are the idiomatic template customization path.
  * **The agent must stop for user input.** Use [`useHumanInTheLoop`](https://docs.copilotkit.ai/vue/human-in-the-loop) for a tool-level approval or input gate. Use `useInterrupt` for an agent-initiated interrupt that you resolve or cancel.
  * **I am building my own surface.** Use `useAgent` for reactive messages and run state, `useCopilotKit` for the runtime handle, and the activity/custom message composables when you need those registered renderers.



### Tool versus rendererCopy Anchor Link

`useFrontendTool` and `useComponent` register tools that an agent can call. `useRenderTool` and `useDefaultRenderTool` only control presentation, so they can render a backend tool without adding a browser handler. Vue components and templates should use slots for chat composition; composables remain useful for programmatic registration and custom surfaces.

How is this guide?

GoodBad

[Previous PageGenerative UI](https://docs.copilotkit.ai/vue/concepts/generative-ui-overview)[Next PageOpen source vs Intelligence](https://docs.copilotkit.ai/vue/concepts/oss-vs-enterprise)
