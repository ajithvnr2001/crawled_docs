---
url: https://docs.copilotkit.ai/agentic-protocols/ag-ui/
title: AG-UI
method: scrapling+scrapegraph
fetched_at: 2026-12-25T10:10:00.237070+00:00
---

# AG-UI

> Source: https://docs.copilotkit.ai/agentic-protocols/ag-ui/

Concepts/[Agentic Protocols](https://docs.copilotkit.ai/agentic-protocols)

# AG-UI

Bring your agents from any framework to your users through AG-UI and CopilotKit.

Copy MarkdownOpen

## What is the AG-UI Protocol?Copy Anchor Link

Build your agent with LangChain, Mastra, Pydantic AI, or another framework, and CopilotKit's UI talks to it the same way. That shared language is AG-UI, an open event protocol. For the protocol itself, see [docs.ag-ui.com](https://docs.ag-ui.com). AG-UI is an open standard, developed by the CopilotKit team and several agent framework partners.

![AG-UI Ecosystem Diagram](https://docs.copilotkit.ai/images/agui-ecosystem-light.png)![AG-UI Ecosystem Diagram](https://docs.copilotkit.ai/images/agui-ecosystem-dark.png)

## How CopilotKit uses AG-UICopy Anchor Link

CopilotKit uses AG-UI to abstract the connection between your applications and the AI Agents that power your copilots. Your agents can be built using any agent framework that supports AG-UI, including LangChain, Mastra, and Pydantic AI. [Pick yours](https://docs.copilotkit.ai/) to open its quickstart.

  * **Flexibility and Interoperability** : CopilotKit components work with any AG-UI agent. You can change the backend model and keep the UI.
  * **Unified Communication** : CopilotKit uses the AG-UI protocol to manage all the back-and-forth communication between the frontend and the AI agent.
  * **Frontend Tool Calls** : When an agent needs to use a tool that's integrated into the frontend application, AG-UI events handle this interaction.


  * **UI Components** : CopilotKit provides React components that are built for the AG-UI protocol. These components use AG-UI events to receive and display streaming AI responses and other data from the agent.


  * **State Management** : The AG-UI protocol includes events for managing shared state between the frontend and the agent. CopilotKit can then use these events to keep the application's UI and the agent's state synchronized in real-time.



To learn more, check out the [AG-UI](https://ag-ui.com) website.

How is this guide?

GoodBad

[Previous PageOverview](https://docs.copilotkit.ai/agentic-protocols)[Next PageAG-UI Middleware](https://docs.copilotkit.ai/agentic-protocols/ag-ui-middleware)
