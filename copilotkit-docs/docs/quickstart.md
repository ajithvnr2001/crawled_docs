---
url: https://docs.copilotkit.ai/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-12-07T13:02:33.000698+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/quickstart/

# Quickstart

Build a working AI chat with CopilotKit in minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to build a working chat with CopilotKit's built-in agent. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * An OpenAI API key (or Anthropic/Google, see [Model Selection](https://docs.copilotkit.ai/model-selection))
  * Node.js 20+
  * Your favorite package manager



## Getting startedCopy Anchor Link

### Create your frontendCopy Anchor Link

CopilotKit's React components work with Next.js, React Router, Remix, TanStack Start, Vite, and other React apps. This walkthrough uses Next.js because it can host the frontend and runtime in one project.

Copy Text
    
    
    npx create-next-app@latest my-copilot-app
    cd my-copilot-app

Already have an app?

Keep your current setup and install CopilotKit there. The CopilotKit CLI (`npx copilotkit@latest create`, aliased as `init`) creates a separate project; it does not modify an existing app.

Use the [React SPA guide](https://docs.copilotkit.ai/react-spa) for a client-only Vite app, or [deploy the runtime to your server framework](https://docs.copilotkit.ai/runtime-server-adapter) with the React Router or TanStack Start examples.

### Install CopilotKit packagesCopy Anchor Link

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install @copilotkit/react-core @copilotkit/runtime

The components used below (`CopilotKitProvider`, `CopilotSidebar`) and the stylesheet all come from `@copilotkit/react-core/v2`, so `@copilotkit/react-ui` is not needed for this setup.

TypeScript: use bundler module resolution

CopilotKit's `/v2` subpaths are published through the package `exports` map, which TypeScript's `"moduleResolution": "node"` (`node10`) setting ignores. Under that setting, type checking fails with `Cannot find module '@copilotkit/react-core/v2'` even though the app runs. Set `"moduleResolution": "bundler"` in `tsconfig.json`; if `module` is `commonjs` or unset, also set `"module": "esnext"`. `create-next-app` already uses `bundler`.

### Configure your environmentCopy Anchor Link

Create a `.env` file and add your OpenAI API key:

.env

Copy Text
    
    
    OPENAI_API_KEY=your_openai_api_key

What about other models?

This example uses an OpenAI model. See [Model Selection](https://docs.copilotkit.ai/model-selection) for Anthropic, Google, or custom model setup.

### Add the Copilot Runtime routeCopy Anchor Link

Create an API route with the `BuiltInAgent` and `CopilotRuntime`:

Already have an agent? Do not use BuiltInAgent

`BuiltInAgent` is CopilotKit's _own_ agent. It calls the model directly. Registering it as `default` means chat talks to it, not to any agent you already wrote. It replaces your agent rather than connecting to it.

If you already have an agent, keep the frontend steps from this page. Take the runtime step from **your framework's** quickstart, for example [LangChain (Python)](https://docs.copilotkit.ai/langgraph-python/quickstart). Pick yours from [the docs landing](https://docs.copilotkit.ai/).

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    import { BuiltInAgent } from "@copilotkit/runtime/v2";
    
    const builtInAgent = new BuiltInAgent({
      model: "openai:gpt-6-luna",
    });
    
    const runtime = new CopilotRuntime({
      agents: { default: builtInAgent },
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;
    export const PATCH = handler;
    export const DELETE = handler;

### Configure CopilotKit ProviderCopy Anchor Link

Wrap your application with the CopilotKit provider:

app/providers.tsx

Copy Text
    
    
    "use client";
    
    import { CopilotKitProvider } from "@copilotkit/react-core/v2";
    
    export function Providers({ children }: { children: React.ReactNode }) {
      return (
        <CopilotKitProvider runtimeUrl="/api/copilotkit">
          {children}
        </CopilotKitProvider>
      );
    }

Render `Providers` around your app in `app/layout.tsx`:

app/layout.tsx

Copy Text
    
    
    import { Providers } from "./providers";
    import "@copilotkit/react-core/v2/styles.css";
    import './globals.css';
    
    // ...
    
    export default function RootLayout({ children }: {children: React.ReactNode}) {
      return (
        <html lang="en">
          <body>
            <Providers>
              {children}
            </Providers>
          </body>
        </html>
      );
    }

This relative runtimeUrl assumes Next.js serves the runtime

`/api/copilotkit` resolves only because Next.js serves your app and the runtime from the same origin. A client-only frontend has no shared origin, so it needs a standalone runtime server of its own and an absolute `runtimeUrl` such as `http://localhost:8200/api/copilotkit`. See the [React SPA](https://docs.copilotkit.ai/react-spa), [Vue](https://docs.copilotkit.ai/vue), [Angular](https://docs.copilotkit.ai/angular), and [React Native](https://docs.copilotkit.ai/react-native) guides for that setup.

### Add the chat interfaceCopy Anchor Link

Add the CopilotSidebar component to your page:

app/page.tsx

Copy Text
    
    
    "use client";
    
    import { CopilotSidebar } from "@copilotkit/react-core/v2";
    
    export default function Page() {
      return (
        <main>
          <h1>Your App</h1>
          <CopilotSidebar />
        </main>
      );
    }

### Start the development serverCopy Anchor Link

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

### Start chattingCopy Anchor Link

Open <http://localhost:3000> and open the sidebar. Send one of these messages, and the agent replies in the sidebar:

  * Can you tell me a joke?
  * Can you help me understand AI?
  * What do you think about React?



### Troubleshooting

  * **The browser cannot reach`localhost:3000`:** open `http://127.0.0.1:3000` instead.
  * **The agent does not reply, and the dev server log shows an OpenAI authentication error:** set `OPENAI_API_KEY` in `.env`, then restart the dev server.
  * **Requests to`/api/copilotkit` return 404:** make sure that the route file is at `app/api/copilotkit/[[...slug]]/route.ts` and that `runtimeUrl` in the provider is `/api/copilotkit`.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/inspector).

## Keep conversations between visitsCopy Anchor Link

Your sample chat is running. When you need production conversation history, CopilotKit Intelligence can keep each user's messages, generated interfaces, and tool activity available across sessions and devices.

[Your sample chat is runningAdd persistent threads, analytics, inspection, and learning when your app is ready for them.Explore Intelligence](https://docs.copilotkit.ai/intelligence/overview)

## What's next?Copy Anchor Link

Now that your basic chat is running, explore these advanced features:

### [Server ToolsGive your agent backend capabilities with custom tools.](https://docs.copilotkit.ai/server-tools)### [MCP ServersConnect MCP servers for extended tool support.](https://docs.copilotkit.ai/mcp-servers)### [Model SelectionSwitch to Anthropic, Google, or a custom model.](https://docs.copilotkit.ai/model-selection)### [Frontend ToolsLet the agent interact with your UI.](https://docs.copilotkit.ai/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/build-with-agents)
