---
url: https://docs.copilotkit.ai/vue/
title: Vue
method: scrapling+scrapegraph
fetched_at: 2026-12-22T10:00:57.504526+00:00
---

# Vue

> Source: https://docs.copilotkit.ai/vue/

# Vue

Connect a Vue app to Copilot Runtime with CopilotKit.

Copy MarkdownOpen

`@copilotkit/vue` provides Vue 3 components and composables for CopilotKit. This guide gets you to a working Vue app with a chat UI backed by a local [Copilot Runtime](https://docs.copilotkit.ai/vue/backend/copilot-runtime) and `BuiltInAgent`.

The runtime runs on your server, keeps model credentials out of the browser, and exposes the `default` agent that `CopilotChat` uses automatically.

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Vue app to Copilot Runtime with the selected agent backend, then verify a working conversation. You can also follow the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

  * An OpenAI API key (or another model provider supported by [Model Selection](https://docs.copilotkit.ai/vue/model-selection))
  * Vue 3.3+
  * Node.js 20+



## Getting startedCopy Anchor Link

### Create your Vue appCopy Anchor Link

If you don't have one already:

Copy Text
    
    
    npm create vue@latest my-copilot-app
    cd my-copilot-app
    npm install

### Install CopilotKitCopy Anchor Link

Install the Vue frontend package and `@copilotkit/runtime` for your local Copilot Runtime server:

npmpnpmyarn

Copy Text
    
    
    npm install @copilotkit/vue @copilotkit/runtime
    npm install -D tsx typescript @types/node

### Create the Copilot RuntimeCopy Anchor Link

Add a small runtime server that hosts Copilot Runtime at `/api/copilotkit` and registers a `default` built-in agent:

Already have an agent? Do not use BuiltInAgent

`BuiltInAgent` is CopilotKit's own agent. It calls the model directly. Registering it as `default` means chat talks to it, not to an agent you already wrote. It replaces your agent rather than connecting to it.

If you already have a LangChain, CrewAI, Mastra, ADK, Pydantic AI, or other agent, use your framework's quickstart for the runtime wiring so it registers your agent instead. You can still use the Vue frontend steps on this page.

server.ts

Copy Text
    
    
    import { createServer } from "node:http";
    import { BuiltInAgent, CopilotRuntime } from "@copilotkit/runtime/v2";
    import { createCopilotNodeListener } from "@copilotkit/runtime/v2/node";
    
    const runtime = new CopilotRuntime({
      agents: {
        default: new BuiltInAgent({
          model: "openai:gpt-6-luna",
          prompt: "You are a helpful assistant for a Vue app.",
        }),
      },
    });
    
    const port = Number(process.env.PORT ?? 8200);
    
    createServer(
      createCopilotNodeListener({
        runtime,
        basePath: "/api/copilotkit",
        cors: true,
      }),
    ).listen(port, () => {
      console.log(
        `Copilot Runtime listening at http://localhost:${port}/api/copilotkit`,
      );
    });

Vite and Copilot Runtime run on separate origins

Vite serves the Vue app (usually on `http://localhost:5173`) while the runtime server runs on `http://localhost:8200`. Because the browser calls across those origins, `cors: true` is required for local development. `createCopilotNodeListener` does not enable CORS by default.

### Import the stylesCopy Anchor Link

Import the package stylesheet once in your app entry. It's self-contained, so the chat renders without any other CSS.

src/main.ts

Copy Text
    
    
    import { createApp } from "vue";
    import App from "./App.vue";
    import "@copilotkit/vue/styles.css";
    
    createApp(App).mount("#app");

### Connect to Copilot RuntimeCopy Anchor Link

Point `CopilotKitProvider` at the runtime endpoint and drop in `CopilotChat`. Because the runtime registers an agent named `default`, the chat picks it up automatically.

src/App.vue

Copy Text
    
    
    <script setup lang="ts">
    import { CopilotKitProvider, CopilotChat } from "@copilotkit/vue/v2";
    </script>
    
    <template>
      <CopilotKitProvider
        runtime-url="http://localhost:8200/api/copilotkit"
      >
        <div style="height: 100vh">
          <CopilotChat />
        </div>
      </CopilotKitProvider>
    </template>

Pick your chat layout

`CopilotChat` is the full-height chat surface. Use `CopilotSidebar` for a fixed side panel with open/close behavior, or `CopilotPopup` for a floating panel with a toggle button. They share core agent and chat wiring, but each surface also has layout-specific props and behavior.

### Run the runtime and appCopy Anchor Link

Start Copilot Runtime in one terminal:

Copy Text
    
    
    export OPENAI_API_KEY=sk-...
    npx tsx server.ts

Start the Vue app in another terminal:

Copy Text
    
    
    npm run dev

Open the dev server URL (Vite prints it, usually `http://localhost:5173`), send a message, and you'll see it stream back through Copilot Runtime.

### Troubleshooting

  * **Chat renders unstyled** : Make sure you imported `@copilotkit/vue/styles.css` in your app entry.
  * **No response from the agent** : Confirm the runtime server is running and `http://localhost:8200/api/copilotkit/info` returns agent information.
  * **CORS errors** : The Vite app and the runtime server use different origins. Keep `cors: true` in `createCopilotNodeListener` for local development. It is CORS-disabled by default. Configure an explicit allowed origin before deploying.
  * **Model auth errors** : Confirm `OPENAI_API_KEY` is set in the terminal running `npx tsx server.ts`.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/vue/inspector).

## Where to go nextCopy Anchor Link

  * [Copilot Runtime](https://docs.copilotkit.ai/vue/backend/copilot-runtime): the backend layer this frontend connects to.
  * [Generative UI](https://docs.copilotkit.ai/vue/generative-ui/tool-based): render a tool result as a card or another interactive surface instead of plain text.
  * [AG-UI Streams](https://docs.copilotkit.ai/vue/AG-UI-Streams): persist conversations and work with the thread API directly.
  * [Threads Drawer](https://docs.copilotkit.ai/vue/prebuilt-components/copilot-threads-drawer): add a ready-made thread switcher beside the chat.
  * [Vue API reference](https://docs.copilotkit.ai/reference/vue): find the current `@copilotkit/vue/v2` component and composable APIs.



The Vue reference also covers slot-based customization, thread management, interrupts, and lazy-loaded custom elements for SSR.

How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/vue/build-with-agents)
