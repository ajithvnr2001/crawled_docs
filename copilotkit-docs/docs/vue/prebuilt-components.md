---
url: https://docs.copilotkit.ai/vue/prebuilt-components/
title: Prebuilt Components
method: scrapling+scrapegraph
fetched_at: 2026-11-30T13:19:56.365590+00:00
---

# Prebuilt Components

> Source: https://docs.copilotkit.ai/vue/prebuilt-components/

Chat

# Prebuilt Components

Drop-in Vue chat components with a customization path from CSS to headless composition.

Copy MarkdownOpen

## Prebuilt components for agentic chatCopy Anchor Link

`@copilotkit/vue/v2` ships three chat surfaces:

  * **CopilotChat** : an inline pane that fills the container you give it.
  * **CopilotSidebar** : a collapsible, docked surface.
  * **CopilotPopup** : a floating launcher and overlay chat.



They share the same chat primitives while choosing different layouts. Pick the surface that fits the product; each handles streaming messages, tool rendering, suggestions, and Vue slot customization.

Use `CopilotThreadsDrawer` beside a supported surface when you need a conversation-history drawer, or use `useThreads` to build your own switcher.

## The customization ladderCopy Anchor Link

  1. **Drop in a surface.** Render `CopilotChat`, `CopilotSidebar`, or `CopilotPopup` below `CopilotKitProvider`.
  2. **Re-skin with CSS.** Import the Vue stylesheet and override the `[data-copilotkit]` design tokens.
  3. **Recompose with slots.** Replace an empty state, message list, composer, header, or launcher using Vue named and scoped slots.
  4. **Go headless.** Build your layout from `useAgent`, `useCopilotKit`, and the public chat leaf components where needed.



These layers are incremental. A custom welcome-screen slot and CSS token overrides can coexist; moving to a custom surface does not require copying the runtime connection logic.

## Drop-in chatCopy Anchor Link

Import the Vue CSS once, wrap the application in `CopilotKitProvider`, and put the chat surface in the provider's default slot:

App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotChat, CopilotKitProvider } from "@copilotkit/vue/v2";
    import "@copilotkit/vue/styles.css";
    </script>
    
    <template>
      <CopilotKitProvider runtime-url="/api/copilotkit">
        <CopilotChat agent-id="my-agent" />
      </CopilotKitProvider>
    </template>

## Starter suggestionsCopy Anchor Link

Call [`useConfigureSuggestions`](https://docs.copilotkit.ai/reference/vue/hooks/useConfigureSuggestions) inside a child component of `CopilotKitProvider`. Its reactive configuration is then available to the nearest chat surface:

Copy Text
    
    
    useConfigureSuggestions({
      suggestions: [{ title: "Summarize", message: "Summarize this page" }],
    });

How is this guide?

GoodBad

[Previous PageIntelligence](https://docs.copilotkit.ai/vue/intelligence/overview)[Next PageSlots (Subcomponents)](https://docs.copilotkit.ai/vue/custom-look-and-feel/slots)
