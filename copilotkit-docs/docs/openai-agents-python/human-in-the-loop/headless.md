---
url: https://docs.copilotkit.ai/openai-agents-python/human-in-the-loop/headless/
title: Headless Interrupts
method: scrapling+scrapegraph
fetched_at: 2026-12-08T14:11:46.830475+00:00
---

# Headless Interrupts

> Source: https://docs.copilotkit.ai/openai-agents-python/human-in-the-loop/headless/

Human-in-the-loop

# Headless Interrupts

Resolve agent interrupts from any UI, without a useInterrupt render slot.

Copy MarkdownOpen

Human in the Loop: Headless Interrupts

DemoCode

[](https://showcase-openai-agents-python-production.up.railway.app/demos/interrupt-headless "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/openai-agents-python/src/app/demos/interrupt-headless "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

Sometimes the agent's question belongs outside the chat, in a dashboard, a side panel, or a modal. A headless interrupt lets any component show the question and resume the run with the answer. No chat needs to be mounted.

This page shows how to resolve an interrupt without the chat. You build the resolver from the same hooks that `useInterrupt` uses. It can be a button grid, a form, a modal, or a keyboard shortcut.

Use useHumanInTheLoop on this framework

Headless interrupts need an agent that emits an AG-UI interrupt (`RUN_FINISHED` with `outcome.type === "interrupt"`) or an `on_interrupt` custom event, and a working resume path. On the Built-in Agent, interrupts are temporarily unavailable. [`useHumanInTheLoop`](https://docs.copilotkit.ai/human-in-the-loop) pauses on a tool call instead. It works on every framework that supports tool calls.

## When should I use this?Copy Anchor Link

  * **Testing / Playwright fixtures** : a deterministic, chat-less button grid is easier to drive than a chat surface where the picker only appears after an LLM call.
  * **Non-chat UIs** : dashboards, side panels, inspector surfaces, or any place where you want the _agent's interrupt_ without the _chat transcript_.
  * **Custom flow control** : when you need to know exactly when the interrupt arrived (e.g. to gate other UI) and when it was resolved.
  * **Research / debugging** : when you want to observe the raw AG-UI custom events without the abstraction layer.



If you just want "a picker in chat", just use [`useInterrupt`](https://docs.copilotkit.ai/useInterrupt). For pauses that the model decides on, use [`useHumanInTheLoop`](https://docs.copilotkit.ai/human-in-the-loop).

How is this guide?

GoodBad

[Previous PagePausing the Agent for Input](https://docs.copilotkit.ai/openai-agents-python/human-in-the-loop/useInterrupt)[Next PageGoverned Action Approval UI](https://docs.copilotkit.ai/openai-agents-python/human-in-the-loop/governed-actions)
