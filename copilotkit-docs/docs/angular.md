---
url: https://docs.copilotkit.ai/angular/
title: Angular
method: scrapling+scrapegraph
fetched_at: 2026-12-23T09:47:33.515284+00:00
---

# Angular

> Source: https://docs.copilotkit.ai/angular/

# Angular

Connect an Angular app to Copilot Runtime with CopilotKit.

Copy MarkdownOpen

This guide takes an Angular app to a working chat UI backed by [Copilot Runtime](https://docs.copilotkit.ai/angular/backend/copilot-runtime). When you select an agent backend in the sidebar, the backend step below changes with it. Without a selection, the guide uses CopilotKit's `BuiltInAgent`.

The runtime runs on your server, keeps model credentials out of the browser, and exposes the `default` agent that `CopilotChat` uses automatically.

[Take your Angular copilot from local to productionAdd threads, inspection, and cloud-hosted or self-hosted CopilotKit Intelligence without changing the Angular frontend APIs in this guide.Get CopilotKit Intelligence free](https://dashboard.operations.copilotkit.ai/sign-in?post_auth_redirect=ready&utm_source=docs&utm_medium=cta&utm_campaign=intelligence&utm_content=docs%3Aangular%2Fquickstart%3Aproduction&utm_frontend=angular)

## Start with your coding agentCopy Anchor Link

Use this prompt to connect your Angular app to Copilot Runtime with the selected agent backend, then verify a working conversation. You can also follow the manual steps below.

Copy prompt![](https://docs.copilotkit.ai/images/prompt-claude.webp)![](https://docs.copilotkit.ai/images/prompt-codex.webp)View prompt

Open your coding agent in your project's folder, or in an empty folder for a new app.This runs in a coding agent on your computer.

## PrerequisitesCopy Anchor Link

  * An OpenAI API key (or another model provider supported by [Model Selection](https://docs.copilotkit.ai/angular/model-selection))
  * Angular 22
  * Node.js 22



## Getting startedCopy Anchor Link

### Create your Angular appCopy Anchor Link

If you don't have one already, pin the CLI to the supported major:

Copy Text
    
    
    npx @angular/cli@22 new my-copilot-app
    cd my-copilot-app

### Install CopilotKitCopy Anchor Link

`@copilotkit/angular` gives you Angular components, directives, and services for CopilotKit. It supports zoneless applications. Install it with `@angular/cdk`, and install `@copilotkit/runtime` for your local Copilot Runtime server:

npmpnpmyarn

Copy Text
    
    
    npm install @copilotkit/angular @angular/cdk @copilotkit/runtime
    npm install -D tsx typescript @types/node

Match @angular/cdk to your Angular version

`@angular/cdk` must share your Angular major version. Most package managers resolve this for you, but if you hit a peer-dependency error, pin it explicitly (for example `@angular/cdk@^22`).

### Create the Copilot RuntimeCopy Anchor Link

Add a small Node server that hosts Copilot Runtime at `/api/copilotkit` and registers a `default` built-in agent:

server.ts

Copy Text
    
    
    import { createServer } from "node:http";
    import { BuiltInAgent, CopilotRuntime } from "@copilotkit/runtime/v2";
    import { createCopilotNodeListener } from "@copilotkit/runtime/v2/node";
    
    const runtime = new CopilotRuntime({
      agents: {
        default: new BuiltInAgent({
          model: "openai:gpt-6-luna",
          prompt: "You are a helpful assistant for an Angular app.",
        }),
      },
    });
    
    const port = Number(process.env['PORT'] ?? 8200);
    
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

Angular runs the runtime as its own process

Copilot Runtime runs as its own process, so `runtimeUrl` is an absolute URL. To use another port, run `PORT=8250 npx tsx server.ts` and set `runtimeUrl` to match.

### Import the stylesCopy Anchor Link

Add the package stylesheet to your global styles. It's self-contained, so the chat renders without any other CSS.

src/styles.css

Copy Text
    
    
    @import "@copilotkit/angular/styles.css";

### Connect to Copilot RuntimeCopy Anchor Link

Point `provideCopilotKit` at the runtime endpoint. The chat uses the agent that your runtime registers as `default`.

src/app/app.config.ts

Copy Text
    
    
    import { ApplicationConfig } from "@angular/core";
    import { provideCopilotKit } from "@copilotkit/angular";
    
    export const appConfig: ApplicationConfig = {
      providers: [
        provideCopilotKit({
          runtimeUrl: "http://localhost:8200/api/copilotkit",
        }),
      ],
    };

### Add the chat UICopy Anchor Link

Import the `CopilotChat` component into your root component and drop it into the template.

src/app/app.ts

Copy Text
    
    
    import { Component } from "@angular/core";
    import { CopilotChat } from "@copilotkit/angular";
    
    @Component({
      selector: "app-root",
      imports: [CopilotChat],
      template: `
        <div style="height: 100vh">
          <copilot-chat />
        </div>
      `,
    })
    export class App {}

### Run the runtime and appCopy Anchor Link

Start Copilot Runtime in one terminal:

Copy Text
    
    
    export OPENAI_API_KEY=sk-...
    npx tsx server.ts

Start the Angular app in another terminal:

Copy Text
    
    
    npm start

Open the dev server URL (the Angular CLI prints it, usually `http://localhost:4200`), send a message, and you'll see it stream back through Copilot Runtime.

### Troubleshooting

  * **Chat renders unstyled** : Make sure you imported `@copilotkit/angular/styles.css` in `src/styles.css`.
  * **No response from the agent** : Confirm the runtime server is running and `http://localhost:8200/api/copilotkit/info` returns agent information.
  * **CORS errors** : Keep `cors: true` in `createCopilotNodeListener` for local development, or configure CORS to allow your Angular app's origin in production.
  * **Model auth errors** : Confirm `OPENAI_API_KEY` is set in the terminal running `npx tsx server.ts`.
  * **Peer-dependency error on install** : `@angular/cdk` must match your Angular major version. Install the matching major, for example `@angular/cdk@^22` on Angular 22.
  * **Production build exceeds the bundle budget** : CopilotKit pulls in markdown and syntax-highlighting dependencies, so a fresh app can exceed Angular's default 1 MB budget. Raise `budgets` in `angular.json` if your production build fails on size.



### Open Inspector and confirm setupCopy Anchor Link

On localhost, click the Inspector button in the corner of the app.

  1. Open **Inspect** , then **Agent**. Your agent is listed.
  2. Send a chat message. Open **Inspect** , then **AG-UI Events**. Events are moving.
  3. Open **Rich Threads**. The list is unlocked (Intelligence is on), or locked with **Copy setup prompt** (Intelligence is off).



More detail: [Inspector](https://docs.copilotkit.ai/angular/inspector).

## Next stepsCopy Anchor Link

  1. [Prebuilt Components](https://docs.copilotkit.ai/angular/prebuilt-components): choose a chat surface, then follow the sidebar to frontend tools, generative UI, human-in-the-loop, shared state, threads, attachments, and headless UI.
  2. [Runtime and backend docs](https://docs.copilotkit.ai/angular/backend/copilot-runtime): configure the server, secure requests, and deploy without leaving the selected Angular surface.



Later:

  * [CopilotKit Intelligence](https://docs.copilotkit.ai/angular/intelligence/overview): add threads, inspection, and cloud-hosted or self-hosted operations.
  * [Angular API reference](https://docs.copilotkit.ai/reference/angular): use components, signals, tools, context, and runtime services.
  * [Production and lifecycle](https://docs.copilotkit.ai/reference/angular/production-lifecycle): handle cleanup, errors, server rendering, hydration, zoneless Angular, and browser-only features.



How is this guide?

GoodBad

[Next PageBuild with agents](https://docs.copilotkit.ai/angular/build-with-agents)
