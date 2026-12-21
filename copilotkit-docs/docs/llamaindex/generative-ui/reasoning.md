---
url: https://docs.copilotkit.ai/llamaindex/generative-ui/reasoning/
title: Reasoning
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:03.946122+00:00
---

# Reasoning

> Source: https://docs.copilotkit.ai/llamaindex/generative-ui/reasoning/

Chat

# Reasoning

Surface the agent's thinking chain in the chat, with the default card or a fully custom one.

Copy MarkdownOpen

Agentic Chat (Reasoning)

DemoCode

[](https://showcase-llamaindex-production.up.railway.app/demos/reasoning-custom "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/llamaindex/src/app/demos/reasoning-custom "View the code on GitHub")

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

page.tsx

Copy Text
    
    
    // Functional agent-registration key (matches the /api/copilotkit route's
    // specializedAgents map and the backend /reasoning router). The manifest
    // demo id is `reasoning-default`; the agent key stays
    // `reasoning-default-render` to mirror built-in-agent / claude-sdk-python.
    const AGENT_ID = "reasoning-default-render";
    
    export default function ReasoningDefaultDemo() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent={AGENT_ID}>
          <div className="flex justify-center items-center h-screen w-full">
            <div className="h-full w-full max-w-4xl">
              <Chat />
            </div>
          </div>
        </CopilotKit>
      );
    }
    
    function Chat() {
      useReasoningDefaultSuggestions();
      return <CopilotChat agentId={AGENT_ID} className="h-full rounded-2xl" />;
    }

Here's what the built-in card looks like while the model thinks through a multi-step problem:

Reasoning (Default Render)

DemoCode

[](https://showcase-llamaindex-production.up.railway.app/demos/reasoning-default "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/llamaindex/src/app/demos/reasoning-default "View the code on GitHub")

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

Copy Text
    
    
    // Functional agent-registration key (matches the /api/copilotkit route's
    // specializedAgents map and the backend /reasoning router). The manifest
    // demo id is `reasoning-custom`; the agent key stays `agentic-chat-reasoning`
    // to mirror built-in-agent / claude-sdk-python.
    const AGENT_ID = "agentic-chat-reasoning";
    
    export default function ReasoningCustomDemo() {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent={AGENT_ID}>
          <div className="flex justify-center items-center h-screen w-full">
            <div className="h-full w-full max-w-4xl">
              <Chat />
            </div>
          </div>
        </CopilotKit>
      );
    }
    
    function Chat() {
      useReasoningCustomSuggestions();
      return (
        <CopilotChat
          agentId={AGENT_ID}
          className="h-full rounded-2xl"
          messageView={{
            reasoningMessage:
              ReasoningBlock as unknown as typeof CopilotChatReasoningMessage,
          }}
        />
      );
    }

Replace `ReasoningBlock` with your own component.

The `messageView.reasoningMessage` slot also accepts a sub-slot object, `{ header, contentView, toggle }`. Use it to change parts of the default card. For the props of each sub-slot, see [Customizing the Reasoning Message](https://docs.copilotkit.ai/llamaindex/custom-look-and-feel/reasoning-messages#customizing-the-reasoning-message).

How is this guide?

GoodBad

[Previous PageVoice](https://docs.copilotkit.ai/llamaindex/voice)[Next PageThreads Drawer](https://docs.copilotkit.ai/llamaindex/prebuilt-components/copilot-threads-drawer)
