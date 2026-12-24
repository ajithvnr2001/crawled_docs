---
url: https://docs.copilotkit.ai/claude-sdk-typescript/custom-look-and-feel/slots/
title: Slots (Subcomponents)
method: scrapling+scrapegraph
fetched_at: 2026-12-24T10:03:31.401818+00:00
---

# Slots (Subcomponents)

> Source: https://docs.copilotkit.ai/claude-sdk-typescript/custom-look-and-feel/slots/

Chat/Custom Look and Feel

# Slots (Subcomponents)

Customize any part of the chat UI by overriding individual sub-components via slots.

Copy MarkdownOpen

Chat Customization (Slots)

DemoCode

[](https://showcase-claude-sdk-typescript-production.up.railway.app/demos/chat-slots "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/claude-sdk-typescript/src/app/demos/chat-slots "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

Every CopilotKit chat component is built from composable **slots** , named sub-components you can override individually. The slot system gives you three levels of customization without needing to rebuild the entire UI:

  1. **Tailwind classes** : pass a string to add/override CSS classes
  2. **Props override** : pass an object to override specific props on the default component
  3. **Custom component** : pass your own React component to fully replace a slot



Slots are recursive: you can drill into nested sub-components at any depth.

## What it looks like in codeCopy Anchor Link

The demo above overrides many slots on `<CopilotChat>` and outlines each one. The three examples below show the welcome screen, the assistant message, and the input disclaimer. Each slot is just a prop; the demo extracts them into locals so the override points are easy to see.

### Welcome screen slotCopy Anchor Link

The `welcomeScreen` prop replaces the empty-state view shown before the first message is sent. The demo swaps in a gradient card that still renders the default input and suggestions:

slot-overrides.tsx

Copy Text
    
    
    import type { ComponentType } from "react";
    import type {
      CopilotChatAssistantMessage,
      CopilotChatInput,
      CopilotChatView,
    } from "@copilotkit/react-core/v2";
    
    declare const CustomWelcomeScreen: ComponentType;
    declare const CustomAssistantMessage: ComponentType;
    declare const CustomDisclaimer: ComponentType;
    
    export function ChatSlotsTeachingExtracts() {
      const welcomeScreen =
        CustomWelcomeScreen as unknown as typeof CopilotChatView.WelcomeScreen;

### Assistant message slotCopy Anchor Link

Drill into `messageView={{ assistantMessage: ... }}` to wrap every assistant response. The demo wraps the default component with a tinted card and a small "slot" badge so you can see the override is active during the message flow:

slot-overrides.tsx

Copy Text
    
    
    import type { ComponentType } from "react";
    import type {
      CopilotChatAssistantMessage,
      CopilotChatInput,
      CopilotChatView,
    } from "@copilotkit/react-core/v2";
    
    declare const CustomWelcomeScreen: ComponentType;
    declare const CustomAssistantMessage: ComponentType;
    declare const CustomDisclaimer: ComponentType;
    
    export function ChatSlotsTeachingExtracts() {
      const welcomeScreen =
        CustomWelcomeScreen as unknown as typeof CopilotChatView.WelcomeScreen;
    
      const messageView = {
        assistantMessage:
          CustomAssistantMessage as unknown as typeof CopilotChatAssistantMessage,
      };

### Disclaimer slotCopy Anchor Link

The `input={{ disclaimer: ... }}` sub-slot lets you replace the small text shown below the input. The demo tags its disclaimer, so you can see that the override stays after the first message:

slot-overrides.tsx

Copy Text
    
    
    import type { ComponentType } from "react";
    import type {
      CopilotChatAssistantMessage,
      CopilotChatInput,
      CopilotChatView,
    } from "@copilotkit/react-core/v2";
    
    declare const CustomWelcomeScreen: ComponentType;
    declare const CustomAssistantMessage: ComponentType;
    declare const CustomDisclaimer: ComponentType;
    
    export function ChatSlotsTeachingExtracts() {
      const welcomeScreen =
        CustomWelcomeScreen as unknown as typeof CopilotChatView.WelcomeScreen;
    
      const messageView = {
        assistantMessage:
          CustomAssistantMessage as unknown as typeof CopilotChatAssistantMessage,
      };
    
      const input = {
        disclaimer:
          CustomDisclaimer as unknown as typeof CopilotChatInput.Disclaimer,
      };

## Tailwind ClassesCopy Anchor Link

Pass a Tailwind class string. CopilotKit merges it with the classes of the default component.

page.tsx

Copy Text
    
    
    import { CopilotChat } from "@copilotkit/react-core/v2";
    
    export function Chat() {
      return (
        <CopilotChat
          messageView="bg-gray-50 dark:bg-gray-900 p-4"
          input="border-2 border-blue-400 rounded-xl"
        />
      );
    }

Reload the page. The message list has a gray background and the input has a blue border.

## Props OverrideCopy Anchor Link

Pass an object to override specific props on the default component. This is useful for adding `className`, event handlers, data attributes, or any other prop the default component accepts.

page.tsx

Copy Text
    
    
    <CopilotChat
      messageView={{
        className: "my-custom-messages",
        "data-testid": "message-view",
      }}
      input={{ autoFocus: true }}
    />

## Custom ComponentsCopy Anchor Link

For full control, pass your own React component. It receives all the same props as the default component. The slot type is the default component, so cast your component to that type.

page.tsx

Copy Text
    
    
    import {
      CopilotChat,
      CopilotChatMessageView,
      type CopilotChatMessageViewProps,
    } from "@copilotkit/react-core/v2";
    
    const CustomMessageView = ({ messages, isRunning }: CopilotChatMessageViewProps) => (
      <div className="space-y-4 p-6">
        {messages?.map((msg) => (
          <div key={msg.id} className={msg.role === "user" ? "text-right" : "text-left"}>
            {typeof msg.content === "string" ? msg.content : null}
          </div>
        ))}
        {isRunning && <div className="animate-pulse">Thinking...</div>}
      </div>
    );
    
    export function Chat() {
      return <CopilotChat messageView={CustomMessageView as typeof CopilotChatMessageView} />;
    }

## Nested Slots (Drill-Down)Copy Anchor Link

Slots are recursive. You can customize sub-components at any depth by nesting objects.

### Two levels deepCopy Anchor Link

Override the assistant message's toolbar within the message view:

page.tsx

Copy Text
    
    
    <CopilotChat
      messageView={{
        assistantMessage: {
          toolbar: CustomToolbar,
          copyButton: CustomCopyButton,
        },
        userMessage: CustomUserMessage,
      }}
    />

### One toolbar buttonCopy Anchor Link

Override a specific button inside the assistant message toolbar:

page.tsx

Copy Text
    
    
    <CopilotChat
      messageView={{
        assistantMessage: {
          copyButton: ({ onClick }) => (
            <button onClick={onClick}>Copy</button>
          ),
        },
      }}
    />

### Tool callsCopy Anchor Link

The `assistantMessage` slot holds `toolCallsView`, which renders the tool calls of one assistant message. Wrap the default `CopilotChatToolCallsView` to change the container while keeping your registered tool renderers:

page.tsx

Copy Text
    
    
    import {
      CopilotChat,
      CopilotChatToolCallsView,
      type CopilotChatToolCallsViewProps,
    } from "@copilotkit/react-core/v2";
    
    const CustomToolCallsView = (props: CopilotChatToolCallsViewProps) => (
      <div className="rounded-lg border border-dashed p-2">
        <CopilotChatToolCallsView {...props} />
      </div>
    );
    
    export function Chat() {
      return (
        <CopilotChat
          messageView={{
            assistantMessage: { toolCallsView: CustomToolCallsView },
          }}
        />
      );
    }

To see `CopilotChatToolCallsView` in progress, complete, expanded, and failed states, open the [`CopilotChatToolCallsView` stories](https://github.com/CopilotKit/CopilotKit/blob/main/examples/v2/react/storybook/stories/CopilotChatToolCallsView.stories.tsx) in the React Storybook.

To change how calls are grouped (a card, a line of text, a stack, or one summary per turn) without writing a component, set `toolCallDisplay` on the message view. See [Grouping tool calls](https://docs.copilotkit.ai/claude-sdk-typescript/generative-ui/tool-rendering#grouping-tool-calls).

The `assistantMessage` slot also holds `markdownRenderer`, which controls how assistant markdown is rendered. It has its own guide: [Markdown Rendering](https://docs.copilotkit.ai/claude-sdk-typescript/custom-look-and-feel/markdown).

## LabelsCopy Anchor Link

Customize any text string in the UI via the `labels` prop. This is a separate convenience prop on `CopilotChat`, `CopilotSidebar`, and `CopilotPopup`, not part of the slot system.

page.tsx

Copy Text
    
    
    <CopilotChat
      labels={{
        chatInputPlaceholder: "Ask your agent anything...",
        welcomeMessageText: "How can I help you today?",
        chatDisclaimerText: "AI responses may be inaccurate.",
      }}
    />

## Available SlotsCopy Anchor Link

### `CopilotChat` / `CopilotSidebar` / `CopilotPopup`Copy Anchor Link

These are the root-level slot props available on all chat components:

Slot| Description  
---|---  
`messageView`| The message list container.  
`scrollView`| The scroll container with auto-scroll behavior.  
`input`| The text input area with send/transcribe controls.  
`suggestionView`| The suggestion pills shown below messages.  
`welcomeScreen`| The initial empty-state screen (pass `false` to disable).  
  
`CopilotSidebar` and `CopilotPopup` also have:

Slot| Description  
---|---  
`header`| The modal header bar.  
`toggleButton`| The open/close toggle button.  
  
How is this guide?

GoodBad

[Previous PageCSS Customization](https://docs.copilotkit.ai/claude-sdk-typescript/custom-look-and-feel/css)[Next PageMarkdown Rendering](https://docs.copilotkit.ai/claude-sdk-typescript/custom-look-and-feel/markdown)
