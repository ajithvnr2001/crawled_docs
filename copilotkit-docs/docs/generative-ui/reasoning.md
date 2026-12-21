---
url: https://docs.copilotkit.ai/generative-ui/reasoning/
title: Reasoning
method: scrapling+scrapegraph
fetched_at: 2026-12-21T10:22:18.541436+00:00
---

# Reasoning

> Source: https://docs.copilotkit.ai/generative-ui/reasoning/

Chat

# Reasoning

Surface the agent's thinking chain in the chat, with the default card or a fully custom one.

Copy MarkdownOpen

Reasoning: Custom

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/reasoning-custom "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/reasoning-custom "View the code on GitHub")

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
    
    
    const AGENT_ID = "reasoning-default";
    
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

Reasoning: Default

DemoCode

[](https://showcase-built-in-agent-production.up.railway.app/demos/reasoning-default "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/built-in-agent/src/app/demos/reasoning-default "View the code on GitHub")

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
    
    
    const AGENT_ID = "reasoning-custom";
    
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

The `messageView.reasoningMessage` slot also accepts a sub-slot object, `{ header, contentView, toggle }`. Use it to change parts of the default card. For the props of each sub-slot, see [Customizing the Reasoning Message](https://docs.copilotkit.ai/custom-look-and-feel/reasoning-messages#customizing-the-reasoning-message).

## Choose your AI backendCopy Anchor Link

[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (JavaScript)](https://docs.copilotkit.ai/langgraph-typescript/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/langgraph.png)LangChain (Python, FastAPI)](https://docs.copilotkit.ai/langgraph-fastapi/generative-ui/reasoning)### [Langchain DeepAgents](https://docs.copilotkit.ai/deepagents/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)Google ADK](https://docs.copilotkit.ai/google-adk/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/google-adk.png)ADK JS](https://docs.copilotkit.ai/google-adk-js/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/mastra.svg)Mastra](https://docs.copilotkit.ai/mastra/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/crewai-crews.png)CrewAI Flows](https://docs.copilotkit.ai/crewai-crews/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/pydantic-ai.svg)PydanticAI](https://docs.copilotkit.ai/pydantic-ai/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/google-antigravity.png)Google Antigravity](https://docs.copilotkit.ai/google-antigravity/generative-ui/reasoning)### [OpenAI Agents SDK (Python)](https://docs.copilotkit.ai/openai-agents-python/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/cloudflare-agents.svg)Cloudflare Agents](https://docs.copilotkit.ai/cloudflare-agents/generative-ui/reasoning)### [Claude Agent SDK (Python)](https://docs.copilotkit.ai/claude-sdk-python/generative-ui/reasoning)### [Claude Agent SDK (TypeScript)](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/agno.png)Agno](https://docs.copilotkit.ai/agno/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/ag2-light.svg)![](https://docs.copilotkit.ai/logos/frameworks/ag2-dark.svg)AG2](https://docs.copilotkit.ai/ag2/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/llamaindex.png)LlamaIndex](https://docs.copilotkit.ai/llamaindex/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (Python)](https://docs.copilotkit.ai/strands/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/strands.svg)AWS Strands (TypeScript)](https://docs.copilotkit.ai/strands-typescript/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (Python)](https://docs.copilotkit.ai/ms-agent-python/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Framework (.NET)](https://docs.copilotkit.ai/ms-agent-dotnet/generative-ui/reasoning)[![](https://docs.copilotkit.ai/logos/frameworks/ms-agent-python.svg)MS Agent Harness (.NET)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/generative-ui/reasoning)

How is this guide?

GoodBad

[Previous PageVoice](https://docs.copilotkit.ai/voice)[Next PageThreads Drawer](https://docs.copilotkit.ai/prebuilt-components/copilot-threads-drawer)
