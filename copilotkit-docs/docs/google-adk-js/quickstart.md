---
url: https://docs.copilotkit.ai/google-adk-js/quickstart/
title: Quickstart
method: scrapling+scrapegraph
fetched_at: 2026-12-09T16:20:04.898011+00:00
---

# Quickstart

> Source: https://docs.copilotkit.ai/google-adk-js/quickstart/

# Quickstart

Turn your ADK JS agents into an agent-native application in 10 minutes.

Copy MarkdownOpen

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your ADK JS agent to CopilotKit and verify a working conversation. Your coding agent will follow this guide in your project, or you can work through the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

Before you begin, you'll need the following:

  * A Google Gemini API key
  * Node.js 20.19 or later (`@ag-ui/adk-js` requires it)
  * Your favorite package manager



## Getting startedCopy Anchor Link

ADK JS is the TypeScript edition of Google's Agent Development Kit ([`@google/adk`](https://www.npmjs.com/package/@google/adk)). The `@ag-ui/adk-js` adapter runs your ADK agent inside the CopilotKit runtime, so your Next.js app is the only server you start. Using ADK in Python? See the [ADK quickstart](https://docs.copilotkit.ai/google-adk/quickstart).

### Set up CopilotKit IntelligenceCopy Anchor Link

[Sign in to cloud-hosted Intelligence](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs_adk_js_quickstart_step1&utm_frontend=react&utm_backend=google-adk-js). Cloud-hosted setup uses a server-side project API key and does not issue `COPILOTKIT_LICENSE_TOKEN`. You will connect the app after you create it below.

### Create your frontendCopy Anchor Link

CopilotKit works with any React-based frontend. We'll use Next.js for this example.

Copy Text
    
    
    npx create-next-app@latest my-copilot-app
    cd my-copilot-app

### Install CopilotKit and ADKCopy Anchor Link

npm

pnpm

yarn

bun

Copy Text
    
    
    npm install @copilotkit/react-core @copilotkit/runtime @ag-ui/adk-js @google/adk

What is AG-UI?

AG-UI is an open protocol for frontend-agent communication. The `@ag-ui/adk-js` package turns an ADK JS agent into an AG-UI agent that CopilotKit can run.

### Keep ADK out of the Next.js bundleCopy Anchor Link

`@google/adk` depends on Node-only packages with native add-ons, which Next.js can't bundle. Add it to `serverExternalPackages` in `next.config.ts` so Next.js loads it from `node_modules`, and keep the options already there:

next.config.ts

Copy Text
    
    
    import type { NextConfig } from "next";
    
    const nextConfig: NextConfig = {
      // ...your existing options
      // ADK uses Node-only packages that Next.js can't bundle.
      serverExternalPackages: ["@google/adk"],
    };
    
    export default nextConfig;

### Configure your environmentCopy Anchor Link

Add your Google API key to `.env.local`:

.env.local

Copy Text
    
    
    GOOGLE_API_KEY=your_google_api_key

What about other models?

This example uses Gemini 3.8 Flash, but you can modify it to use any language model supported by ADK.

### Setup Copilot RuntimeCopy Anchor Link

Create an API route that defines your ADK agent and registers it with CopilotKit:

app/api/copilotkit/[[...slug]]/route.ts

Copy Text
    
    
    import {
      CopilotKitIntelligence,
      CopilotRuntime,
      createCopilotRuntimeHandler,
    } from "@copilotkit/runtime/v2";
    import { ADKJSAgent } from "@ag-ui/adk-js";
    import { Agent, InMemorySessionService } from "@google/adk";
    
    const agent = new Agent({
      name: "assistant",
      model: "gemini-3.8-flash",
      instruction: "Be helpful and fun!",
    });
    
    const runtime = new CopilotRuntime({
      agents: {
        my_agent: new ADKJSAgent({
          appName: "demo_app",
          agent,
          sessionService: new InMemorySessionService(),
          // ADK keeps sessions per user. Resolve the id from your own auth.
          userId: "demo_user",
        }),
      },
      intelligence: new CopilotKitIntelligence({
        apiKey: process.env.CPK_INTELLIGENCE_API_KEY!,
      }),
      // Demo only: the browser sends no x-user-id header, so all visitors share
      // one "anonymous" history. Before you deploy, return the verified session user.
      identifyUser: (request) => ({
        id: request.headers.get("x-user-id") ?? "anonymous",
        name: request.headers.get("x-user-name") ?? "Anonymous",
      }),
    });
    
    const handler = createCopilotRuntimeHandler({
      runtime,
      basePath: "/api/copilotkit",
    });
    
    export const GET = handler;
    export const POST = handler;
    export const PATCH = handler;
    export const DELETE = handler;

ADK stores each conversation as a session under the CopilotKit thread id. `InMemorySessionService` forgets them when the server restarts; use a durable ADK session service, such as `DatabaseSessionService`, to keep them.

A local, single-user sample

`identifyUser` trusts the `x-user-id` header, and the app in this guide never sends one, so every visitor shares the `anonymous` thread history. Before you deploy, resolve the user from a verified session or token, and reject requests without one on every runtime route. See [Connect your runtime](https://docs.copilotkit.ai/google-adk-js/intelligence/quickstart#connect-your-runtime) and [Thread authorization](https://docs.copilotkit.ai/google-adk-js/auth#thread-authorization).

From this frontend app directory, connect the runtime to an Intelligence project:

Terminal

Copy Text
    
    
    npx copilotkit@latest project select

The command writes the server-side project API key to `.env`. The runtime reads it here:

.env

Copy Text
    
    
    CPK_INTELLIGENCE_API_KEY=cpk-...

Running without the Intelligence Platform?

Drop the `intelligence` and `identifyUser` options and the runtime falls back to SSE mode with an in-memory runner. Chat and the Inspector still work, but Rich Threads stay locked and the key is never read. See [Connect your runtime to Intelligence](https://docs.copilotkit.ai/google-adk-js/intelligence/quickstart) for the full constructor and how to confirm the key is in use.

### Configure CopilotKit ProviderCopy Anchor Link

Wrap your application with the CopilotKit provider:

app/providers.tsx

Copy Text
    
    
    "use client";
    
    import { CopilotKit } from "@copilotkit/react-core/v2";
    
    export function Providers({ children }: { children: React.ReactNode }) {
      return (
        <CopilotKit runtimeUrl="/api/copilotkit" agent="my_agent" useSingleEndpoint={false}>
          {children}
        </CopilotKit>
      );
    }

Render `Providers` in `app/layout.tsx`:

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

Not using Next.js? See [React SPA](https://docs.copilotkit.ai/google-adk-js/react-spa), [Vue](https://docs.copilotkit.ai/vue), [Angular](https://docs.copilotkit.ai/angular), or [React Native](https://docs.copilotkit.ai/react-native).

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

### Start your appCopy Anchor Link

The agent runs inside the Next.js server, so there is no separate agent process to start:

npmpnpmyarnbun

Copy Text
    
    
    npm run dev

### Start chattingCopy Anchor Link

Your AI agent is now ready to use. Navigate to `localhost:3000` and try asking it some questions:

Copy Text
    
    
    Can you tell me a joke?

Copy Text
    
    
    Can you help me understand AI?

Copy Text
    
    
    What do you think about React?

### Troubleshooting

  * If the dev server fails with `non-ecmascript placeable asset` or an error about an `ssh2` `.node` file, check that `next.config.ts` lists `@google/adk` in `serverExternalPackages`
  * Check that your Google API key is set in `.env.local`. ADK also reads `GOOGLE_GENAI_API_KEY` and `GEMINI_API_KEY`
  * Check that `agent="my_agent"` in `providers.tsx` matches the key under `agents` in the runtime route



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/google-adk-js/inspector).

## What's next?Copy Anchor Link

Now that you have your basic agent setup, explore these advanced features:

### [Implement Human in the LoopAllow your users and agents to collaborate together on tasks.](https://docs.copilotkit.ai/google-adk-js/human-in-the-loop)### [Utilize the Shared StateLearn how to synchronize your agent's state with your UI's state, and vice versa.](https://docs.copilotkit.ai/google-adk-js/shared-state)### [Add some generative UIRender your agent's progress and output in the UI.](https://docs.copilotkit.ai/google-adk-js/generative-ui/tool-rendering)### [Setup frontend actionsGive your agent the ability to call frontend tools, directly updating your application.](https://docs.copilotkit.ai/google-adk-js/frontend-tools)

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/google-adk-js/build-with-agents)
