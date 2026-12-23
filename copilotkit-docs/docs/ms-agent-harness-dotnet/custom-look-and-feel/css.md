---
url: https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/css/
title: CSS Customization
method: scrapling+scrapegraph
fetched_at: 2026-12-23T09:47:44.961516+00:00
---

# CSS Customization

> Source: https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/css/

Chat/Custom Look and Feel

# CSS Customization

Theme CopilotKit components via CSS variables and class overrides.

Copy MarkdownOpen

Chat Customization (CSS)

DemoCode

[](https://showcase-ms-agent-harness-dotnet-production.up.railway.app/demos/chat-customization-css "Open in a new tab")[](https://github.com/CopilotKit/CopilotKit/tree/main/showcase/integrations/ms-agent-harness-dotnet/src/app/demos/chat-customization-css "View the code on GitHub")

Waking up the demo

## What is this?Copy Anchor Link

CopilotKit has a variety of ways to customize the colors and structure of the Copilot UI components via plain CSS. You can:

  * Override CopilotKit CSS variables to re-tint the whole UI
  * Target the built-in class names (`.copilotKit...`) for structural tweaks
  * Swap fonts per surface (messages, input, bubbles)
  * Replace icons and labels via component props



This page is for the v2 components from `@copilotkit/react-core/v2`. Parts marked v1 apply only to the deprecated v1 package, `@copilotkit/react-ui`.

If you need to change behavior, not just look, see [slots](https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/slots) or [fully headless UI](https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/headless-ui).

## Scoping the themeCopy Anchor Link

The demo keeps all of its styling in a sibling `theme.css` file and applies it only to the wrapper div holding `<CopilotChat>`. Importing the stylesheet from the page module is enough; Next.js bundles it with the route:

page.tsx

Copy Text
    
    
    import "./theme.css";

Scoping every selector under a wrapper class keeps the overrides from leaking into the rest of the app.

## CSS Variables (Easiest)Copy Anchor Link

The v2 components that the demo uses read the shadcn tokens listed in v2 design tokens. The demo overrides these tokens on the `[data-copilotkit]` element inside its scope wrapper:

theme.css

Copy Text
    
    
    /* CopilotKit v2 reads these on the [data-copilotkit] root inside the chat.
     * Re-pointing them under our scope retints every Tailwind utility the
     * runtime renders (user message bubble, prose, borders, focus rings, …)
     * without us having to touch any individual class. */
    .chat-css-demo-scope [data-copilotkit] {
      --background: var(--halcyon-paper);
      --foreground: var(--halcyon-ink);
      --card: var(--halcyon-card);
      --card-foreground: var(--halcyon-ink);
      --popover: var(--halcyon-paper-elevated);
      --popover-foreground: var(--halcyon-ink);
      --primary: var(--halcyon-ember);
      --primary-foreground: var(--halcyon-paper-elevated);
      --secondary: var(--halcyon-paper-soft);
      --secondary-foreground: var(--halcyon-ink);
      --muted: var(--halcyon-paper-soft);
      --muted-foreground: var(--halcyon-ink-mute);
      --accent: var(--halcyon-ember-soft);
      --accent-foreground: var(--halcyon-ember);
      --destructive: #b3361b;
      --destructive-foreground: var(--halcyon-paper-elevated);
      --border: var(--halcyon-rule);
      --input: var(--halcyon-rule);
      --ring: var(--halcyon-ember);
      --radius: 0px;
    }

The v1 components (`@copilotkit/react-ui`) read the `--copilot-kit-*` variables below instead. For v1 only, you can also apply the overrides inline via the `CopilotKitCSSProperties` helper:

Copy Text
    
    
    import { CopilotKitCSSProperties } from "@copilotkit/react-ui";
    
    <div
      style={
        {
          "--copilot-kit-primary-color": "#222222",
        } as CopilotKitCSSProperties
      }
    >
      <CopilotSidebar />
    </div>

In v2, set the same color with a CSS rule on the `[data-copilotkit]` element:

globals.css

Copy Text
    
    
    .my-chat [data-copilotkit] {
      --primary: #222222;
    }

### ReferenceCopy Anchor Link

CSS Variable| Description  
---|---  
`--copilot-kit-primary-color`| Main brand/action color for buttons and interactive elements  
`--copilot-kit-contrast-color`| Color that contrasts with primary, used for text on primary elements  
`--copilot-kit-background-color`| Main page/container background color  
`--copilot-kit-secondary-color`| Secondary background for cards, panels, and elevated surfaces  
`--copilot-kit-secondary-contrast-color`| Primary text color for main content  
`--copilot-kit-separator-color`| Border color for dividers and containers  
`--copilot-kit-muted-color`| Muted color for disabled/inactive states  
`--copilot-kit-shadow-sm` / `-md` / `-lg`| Elevation shadows for subtle surfaces, cards, and modals  
  
Two token systems

The `--copilot-kit-*` variables above style the **v1** component CSS (`@copilotkit/react-ui`). The **v2** components (`@copilotkit/react-core/v2`) are Tailwind + shadcn-based and use a separate set of design tokens. See v2 design tokens below.

## v2 Design Tokens (shadcn)Copy Anchor Link

The v2 components (`@copilotkit/react-core/v2`) ship a Tailwind v4 theme built on the standard shadcn/ui token set. Instead of the `--copilot-kit-*` variables, they read [oklch](https://oklch.com) color tokens that are scoped to the `[data-copilotkit]` root and wired into Tailwind utilities through an `@theme inline` block. This means you can re-skin the entire v2 UI by overriding a handful of CSS custom properties. Every component uses the new values.

Override them with a selector that matches the `[data-copilotkit]` element, the same way you would in a shadcn project. A value set only on an ancestor has no effect, because CopilotKit declares each token on that element:

globals.css

Copy Text
    
    
    [data-copilotkit] {
      --primary: oklch(0.55 0.22 264); /* accent / action color */
      --primary-foreground: oklch(0.99 0 0); /* text on primary */
      --background: oklch(1 0 0); /* surface background */
      --foreground: oklch(0.145 0 0); /* primary text */
      --muted: oklch(0.97 0 0); /* subtle backgrounds */
      --border: oklch(0.922 0 0); /* dividers, outlines */
      --radius: 0.625rem; /* global corner radius */
    }
    
    /* Dark mode is keyed off a `.dark` ancestor */
    .dark [data-copilotkit] {
      --background: oklch(0.145 0 0);
      --foreground: oklch(0.985 0 0);
      --border: oklch(0.269 0 0);
    }

### ReferenceCopy Anchor Link

These are the most commonly overridden v2 tokens. Each light value has a matching dark-mode value under `.dark [data-copilotkit]`. The full set (popover, accent, destructive, chart, and sidebar variants) lives in `@copilotkit/react-core/v2/styles.css`.

Token| Description  
---|---  
`--background` / `--foreground`| Base surface background and primary text color  
`--primary` / `--primary-foreground`| Accent/action color and the text rendered on top of it  
`--secondary` / `--secondary-foreground`| Secondary surfaces (cards, panels) and their text  
`--muted` / `--muted-foreground`| Subtle backgrounds and de-emphasized text  
`--accent` / `--accent-foreground`| Hover/active states and their text  
`--border` / `--input` / `--ring`| Divider/outline color, input borders, focus ring  
`--destructive` / `--destructive-foreground`| Error/danger color and its text  
`--card` / `--popover` (+ `-foreground`)| Elevated surface backgrounds and their text  
`--sidebar-*`| The sidebar's own background/foreground/border/ring set  
`--radius`| Base corner radius; `--radius-sm/md/lg/xl` derive from it  
  
oklch values

v2 tokens use the `oklch()` color space, which keeps perceived lightness consistent across hues. You can still pass `hsl()`, `rgb()`, or hex; any valid CSS color works.

## Custom CSSCopy Anchor Link

The CopilotKit CSS is structured to allow customization via CSS classes. You can target specific pieces of the UI from your own stylesheet:

globals.css

Copy Text
    
    
    .copilotKitButton {
      border-radius: 0;
    }
    
    .copilotKitMessages {
      padding: 2rem;
    }
    
    .copilotKitUserMessage {
      background: #007AFF;
    }

The demo's `theme.css` wraps every selector under `.chat-css-demo-scope` so the overrides don't leak out. Here's the user message bubble block from that file:

theme.css

Copy Text
    
    
    /* User message — a "transmission" in JetBrains Mono on a paper card. The
     * outer wrapper is the right-aligning flex column; we leave it transparent
     * and style the inner bubble (which uses cpk:bg-muted, hence we also
     * target the substring class as a stable hook). */
    .chat-css-demo-scope .copilotKitMessage.copilotKitUserMessage {
      background: transparent;
      padding: 0;
      border: none;
      box-shadow: none;
    }
    
    .chat-css-demo-scope
      .copilotKitMessage.copilotKitUserMessage
      > [class*="bg-muted"] {
      font-family: var(--halcyon-mono);
      font-size: 0.875rem;
      font-weight: 400;
      color: var(--halcyon-ink);
      background: var(--halcyon-paper-elevated);
      border: 1px solid var(--halcyon-rule);
      border-left: 2px solid var(--halcyon-ember);
      border-radius: 0;
      padding: 12px 16px 12px 18px;
      letter-spacing: -0.005em;
      line-height: 1.55;
      box-shadow: 0 1px 0 rgba(26, 23, 20, 0.03);
      position: relative;
    }
    
    /* A mono "→" marker before the user's text to read like a CLI prompt. */
    .chat-css-demo-scope
      .copilotKitMessage.copilotKitUserMessage
      > [class*="bg-muted"]::before {
      content: "→";
      display: inline-block;
      margin-right: 10px;
      color: var(--halcyon-ember);
      font-weight: 500;
    }

### ReferenceCopy Anchor Link

CSS Class| Description  
---|---  
`.copilotKitMessages`| Main container for all chat messages  
`.copilotKitMessage`| Base class applied to every message bubble (user and assistant)  
`.copilotKitInput`| Text input container with typing area and send button  
`.copilotKitUserMessage`| Styling for user messages  
`.copilotKitAssistantMessage`| Styling for AI responses  
`.copilotKitHeader`| Top bar of chat window containing title and controls  
`.copilotKitButton`| Primary chat toggle button  
`.copilotKitWindow`| Root container defining overall chat window dimensions  
`.copilotKitMarkdown`| Styles for rendered markdown content (v1 only)  
`.copilotKitCodeBlock`| Code snippet container with syntax highlighting (v1 only)  
`.copilotKitSidebar`| Styles for sidebar chat mode  
`.copilotKitPopup`| Styles for popup chat mode  
  
## Custom FontsCopy Anchor Link

You can customize the fonts by updating the `font-family` property on the relevant CopilotKit classes:

globals.css

Copy Text
    
    
    .copilotKitMessages {
      font-family: Arial, sans-serif;
    }
    
    .copilotKitInput {
      font-family: Arial, sans-serif;
    }

## Custom IconsCopy Anchor Link

In the v1 components (`@copilotkit/react-ui`), pass the `icons` prop to `CopilotSidebar`, `CopilotPopup`, or `CopilotChat`. The v2 components have no `icons` prop. To replace their toggle button or header, use [slots](https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/slots).

Copy Text
    
    
    <CopilotChat
      icons={{
        openIcon: <YourOpenIconComponent />,
        closeIcon: <YourCloseIconComponent />,
      }}
    />

## Custom LabelsCopy Anchor Link

Customize all user-facing copy via the `labels` prop:

Copy Text
    
    
    <CopilotChat
      labels={{
        welcomeMessageText: "Hello! How can I help you today?",
        modalHeaderTitle: "My Copilot",
        chatInputPlaceholder: "Ask me anything!",
      }}
    />

How is this guide?

GoodBad

[Previous PageOpen, close, and feedback](https://docs.copilotkit.ai/ms-agent-harness-dotnet/prebuilt-components/chat-controls)[Next PageSlots (Subcomponents)](https://docs.copilotkit.ai/ms-agent-harness-dotnet/custom-look-and-feel/slots)
