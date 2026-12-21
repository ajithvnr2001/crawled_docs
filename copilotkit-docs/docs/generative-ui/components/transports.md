---
url: https://docs.copilotkit.ai/generative-ui/components/transports/
title: Transports
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:18.681413+00:00
---

# Transports

> Source: https://docs.copilotkit.ai/generative-ui/components/transports/

Declarative/[Components and surfaces](https://docs.copilotkit.ai/generative-ui/components)

# Transports

Choose how the agent sends generated UI: with the render_ui tool, or inside its markdown reply.

Copy MarkdownOpen

## What is this?Copy Anchor Link

The agent must send the UI to the app somehow: the browser, or a React Native app. Some agents are good at tool calls. Others only stream text, or you build their prompt yourself. A **transport** is the way the UI travels:

  * **Tool** (the default): the agent calls a `render_ui` tool.
  * **Markdown** : the agent writes the UI in `a2ui` code blocks inside its reply.



Both transports use the same catalogs, surfaces, and components. Only the path between the agent and the app changes.

## Which one to useCopy Anchor Link

| Tool| Markdown  
---|---|---  
The agent writes UI| as `render_ui` tool calls| in `a2ui` code blocks in its reply  
Checked before the app gets it| yes, by the runtime, and again in the app| in the app  
Text around the UI| a separate message| the same reply, before and after the UI  
Works with| agents that use the run's tools and context| any agent that streams text  
  
Start with the tool transport. If your agent cannot call client tools, or you want the UI inside the text of the reply, use markdown.

## Tool transportCopy Anchor Link

This is the default, so the provider needs only the catalog:

ReactAngularReact NativeVue

Copy Text
    
    
    import { standardUI } from "@copilotkit/react-core/v2/generative-ui";
    
    <CopilotKitProvider runtimeUrl="/api/copilotkit" generativeUI={{ ui: standardUI }}>

When a run carries the catalog, the runtime adds the `render_ui` tool and a short guide on how to call it. The runtime checks every operation while it streams, and the browser (on React Native, the app) renders the valid ones at once.

The runtime option `generativeUI` controls when the tool is added:

  * Left out: for every run that carries a tool-transport catalog.
  * `true`: for every run.
  * `{ agents: ["shop"] }`: for every run of those agents.
  * `false`: never.



app/api/copilotkit/route.ts

Copy Text
    
    
    const runtime = new CopilotRuntime({
      agents: { default: agent },
      generativeUI: true,
    });

Your agent must use the tools and the context entries of the run. The built-in agent does this. For a LangChain Python agent, add `CopilotKitMiddleware`.

## Markdown transportCopy Anchor Link

Set `transport: "markdown"`:

ReactAngularReact NativeVue

Copy Text
    
    
    <CopilotKitProvider runtimeUrl="/api/copilotkit" generativeUI={{ ui: standardUI, transport: "markdown" }}>

The provider sends the component schemas and a writing guide as context, and the agent writes the UI in its reply. See [Markdown mode](https://docs.copilotkit.ai/generative-ui/components/markdown-mode) for what the agent writes, how it streams, and how to build your own prompt.

## Only some agentsCopy Anchor Link

By default every agent gets generative UI. To give it only to some of them, list their ids:

ReactAngularReact NativeVue

Copy Text
    
    
    <CopilotKitProvider
      runtimeUrl="/api/copilotkit"
      generativeUI={{ ui: standardUI, agentIds: ["shop"] }}
    >

The other agents get no catalog, no guide, and no `render_ui` tool.

## Cost in tokensCopy Anchor Link

Each run carries the catalog and a guide. The guide has only the rules that your catalog needs, so a small catalog gets a short guide. The full standard catalog is the largest part. To keep runs small, drop the components that you do not need with [`omit`](https://docs.copilotkit.ai/generative-ui/components/standard-catalog#drop-components).

Your agent now gets the UI tools it needs, in the transport that fits it.

How is this guide?

GoodBad

[Previous PageTheming](https://docs.copilotkit.ai/generative-ui/components/theming)[Next PageMarkdown mode](https://docs.copilotkit.ai/generative-ui/components/markdown-mode)
