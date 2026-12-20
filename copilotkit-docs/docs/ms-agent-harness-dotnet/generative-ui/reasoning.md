---
url: https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui/reasoning/
title: Reasoning
method: scrapling+scrapegraph
fetched_at: 2026-12-20T09:14:01.456587+00:00
---

# Reasoning

> Source: https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui/reasoning/

Chat

# Reasoning

Surface the agent's thinking chain in the chat, with the default card or a fully custom one.

Copy MarkdownOpen

Reasoning (Custom Render)

DemoCode

[](https://showcase-ms-agent-harness-dotnet-production.up.railway.app/demos/reasoning-custom "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/ms-agent-harness-dotnet/src/app/demos/reasoning-custom "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

Some models (`gpt-6-luna`, Anthropic's thinking variants) emit **reasoning tokens** , internal chain-of-thought traces that explain how the model is working toward its answer. CopilotKit surfaces these as first-class messages: when a `REASONING_MESSAGE_*` event arrives from the agent, the chat renders it inline so the user can follow the agent's thinking.

Reasoning is its own message type in the chat. Keep the built-in card, or pass your own component to the `reasoningMessage` slot.

## When should I use this?Copy Anchor Link

Expose reasoning in the UI when you want to:

  * Give users real-time insight into the agent's thought process
  * Show progress on long or multi-step problems
  * Debug prompt behavior during development
  * Brand the reasoning card to match the rest of your product



## Default reasoning rendering (zero-config)Copy Anchor Link

By default, reasoning events render inside CopilotKit's built-in `CopilotChatReasoningMessage` card:

  * A **"Thinking…"** label with a pulsing indicator while the model reasons.
  * Auto-expanded content so users can follow the chain of thought live.
  * Collapses to **"Thought for X seconds"** once reasoning finishes, with a chevron to re-expand.
  * Reasoning text rendered as Markdown.



No configuration is needed; if your model emits reasoning tokens, the card appears automatically:

Missing snippet

Region `default-reasoning-zero-config` not found in `ms-agent-harness-dotnet::reasoning-default`. Tag the source lines with `// @region[default-reasoning-zero-config]` / `// @endregion[default-reasoning-zero-config]`.

Here's what the built-in card looks like while the model thinks through a multi-step problem:

Reasoning (Default Render)

DemoCode

[](https://showcase-ms-agent-harness-dotnet-production.up.railway.app/demos/reasoning-default "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/ms-agent-harness-dotnet/src/app/demos/reasoning-default "View the code on GitHub")

Waking up the demo

## Custom reasoning renderingCopy Anchor Link

For full control over the reasoning card, pass a component to the `reasoningMessage` slot on `messageView`. Your component receives these props:

  * `message`: the `ReasoningMessage`. `message.content` holds the streaming text.
  * `messages`: the full message list.
  * `isRunning`: `true` while the agent runs.
  * `isLatest`: `true` for the last rendered message in the list.



Import the slot type and your component in `page.tsx`:

Copy Text
    
    
    import type { CopilotChatReasoningMessage } from "@copilotkit/react-core/v2";
    import { CopilotKit, CopilotChat } from "@copilotkit/react-core/v2";
    import { ReasoningBlock } from "./reasoning-block";

page.tsxreasoning-block.tsx

Missing snippet

Region `reasoning-block-render` not found in `ms-agent-harness-dotnet::reasoning-custom`. Tag the source lines with `// @region[reasoning-block-render]` / `// @endregion[reasoning-block-render]`.

Replace `ReasoningBlock` with your own component.

The `messageView.reasoningMessage` slot also accepts a sub-slot object, `{ header, contentView, toggle }`. Use it to change parts of the default card. For the props of each sub-slot, see [Customizing the Reasoning Message](https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/reasoning-messages#customizing-the-reasoning-message).

How is this guide?

GoodBad

[Previous PageVoice](https://docs.copilotkit.ai/ms-agent-harness-dotnet/voice)[Next PageThreads Drawer](https://docs.copilotkit.ai/ms-agent-harness-dotnet/prebuilt-components/copilot-threads-drawer)
