---
url: https://developers.cloudflare.com/workers-ai/get-started/workers-wrangler/
title: Get started - Workers Bindings \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:56.383695+00:00
---

# Get started - Workers Bindings · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/get-started/workers-wrangler/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /[Getting started](https://developers.cloudflare.com/workers-ai/get-started/)
  4. /Workers Bindings



# Workers Bindings

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Create a Worker project2\. Connect your Worker to Workers AI3\. Run an inference task in your Worker4\. Develop locally5\. Deploy your AI WorkerRelated resources

This guide will instruct you through setting up and deploying your first Workers AI project. You will use [Workers](https://developers.cloudflare.com/workers/), a Workers AI binding, and a large language model (LLM) to deploy your first AI-powered application on the Cloudflare global network.

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

If you have not installed the Cloudflare CLI yet, follow [Install `cf`](https://developers.cloudflare.com/cf/get-started/).

Create a new project named `hello-ai` by running:
    
    
    cf init hello-ai

`cf init` prompts for your package manager, creates the project in `hello-ai`, installs dependencies, and generates types for your bindings. Your new `hello-ai` directory includes:

  * A starter [Worker](https://developers.cloudflare.com/cf/get-started/first-worker/) at `src/index.ts`.
  * A [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) configuration file.



Wrangler

You will create a new Worker project using the `create-cloudflare` CLI (C3). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `hello-ai` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- hello-ai
    
    
    yarn create cloudflare hello-ai
    
    
    pnpm create cloudflare@latest hello-ai

Running `npm create cloudflare@latest` will prompt you to install the [`create-cloudflare` package ↗︎](https://www.npmjs.com/package/create-cloudflare), and lead you through setup. C3 will also install [Wrangler](https://developers.cloudflare.com/workers/wrangler/), the Cloudflare Developer Platform CLI.

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



This will create a new `hello-ai` directory. Your new `hello-ai` directory will include:

  * A `"Hello World"` [Worker](https://developers.cloudflare.com/workers/get-started/guide/#3-write-code) at `src/index.ts`.
  * A [`wrangler.jsonc`](https://developers.cloudflare.com/workers/wrangler/configuration/) configuration file.



Go to your application directory:
    
    
    cd hello-ai

## 2\. Connect your Worker to Workers AI

You must create an AI binding for your Worker to connect to Workers AI. [Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Workers to interact with resources, like Workers AI, on the Cloudflare Developer Platform.

To bind Workers AI to your Worker, add the `AI` binding to your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "hello-ai",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI: bindings.ai({ dev: { remote: true } }),
    	},
    },
    });

Wrangler
    
    
    {
    	"ai": {
    		"binding": "AI"
    	}
    }
    
    
    [ai]
    binding = "AI"

Your binding is [available in your Worker code](https://developers.cloudflare.com/workers/reference/migrate-to-module-workers/#bindings-in-es-modules-format) on [`env.AI`](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/).

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

For full-stack applications with static assets, use [Cloudflare Workers with Static Assets](https://developers.cloudflare.com/workers/static-assets/). Everything you can build on Pages is supported on Workers. If you have an existing Pages project, refer to [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/).

Wrangler

You can also bind Workers AI to a Pages Function. For more information, refer to [Functions Bindings](https://developers.cloudflare.com/pages/functions/bindings/#workers-ai).

## 3\. Run an inference task in your Worker

You are now ready to run an inference task in your Worker. In this case, you will use an LLM, [`gemma-4-26b-a4b-it`](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/), to answer a question.

Update `src/index.ts` in your `hello-ai` application directory with the following code:

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const response = await env.AI.run("@cf/google/gemma-4-26b-a4b-it", {
    			messages: [
    				{
    					role: "system",
    					content: "You are a helpful assistant.",
    				},
    				{
    					role: "user",
    					content: "What is the origin of the phrase Hello, World",
    				},
    			],
    			chat_template_kwargs: {
    				enable_thinking: false,
    			},
    		});
    
    		return Response.json(response);
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	// If you set another binding name in your Worker configuration file,
    	// replace "AI" with the variable name you defined.
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const response = await env.AI.run("@cf/google/gemma-4-26b-a4b-it", {
    			messages: [
    				{
    					role: "system",
    					content: "You are a helpful assistant.",
    				},
    				{
    					role: "user",
    					content: "What is the origin of the phrase Hello, World",
    				},
    			],
    			chat_template_kwargs: {
    				enable_thinking: false,
    			},
    		});
    
    		return Response.json(response);
    	},
    } satisfies ExportedHandler<Env>;

Up to this point, you have created an AI binding for your Worker and configured your Worker to execute the Gemma 4 26B A4B model with reasoning disabled. You can now test your project locally before you deploy globally.

## 4\. Develop locally

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Because Workers AI has no local simulation and runs inference on Cloudflare's network during local development (enabled by `dev: { remote: true }` in `cloudflare.config.ts`), sign in before starting the local server:
    
    
    cf auth login

While in your project directory, start the local development server with `cf dev`:
    
    
    cf dev

`cf dev` starts the development server and prints a local URL (by default, `http://localhost:5173`).

Wrangler

While in your project directory, test Workers AI locally by running [`wrangler dev`](https://developers.cloudflare.com/workers/wrangler/commands/general/#dev):
    
    
    npx wrangler dev

You will be prompted to log in after you run `wrangler dev`. When you run `npx wrangler dev`, Wrangler will give you a URL (most likely `http://localhost:8787`) to review your Worker.

Workers AI local development usage charges

Using Workers AI always accesses your Cloudflare account in order to run AI models and will incur usage charges even in local development.

When you open the local URL in your browser, the response has a shape similar to the following example:
    
    
    {
    	"id": "<generated id>",
    	"object": "chat.completion",
    	"created": 0,
    	"model": "@cf/google/gemma-4-26b-a4b-it",
    	"choices": [
    		{
    			"index": 0,
    			"message": {
    				"role": "assistant",
    				"content": "<generated response>",
    				"refusal": null
    			},
    			"finish_reason": "stop",
    			"logprobs": null
    		}
    	]
    }

## 5\. Deploy your AI Worker

Before deploying your AI Worker globally, log in with your Cloudflare account if you have not signed in yet:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf auth login

Wrangler

npmyarnpnpm
    
    
    npx wrangler login
    
    
    yarn wrangler login
    
    
    pnpm wrangler login

You will be directed to a web page asking you to log in to the Cloudflare dashboard. After you have logged in, grant the CLI access to your Cloudflare account to continue.

Finally, deploy your Worker to make your project accessible on the Internet. To deploy your Worker, run:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy
    
    
    https://hello-ai.<YOUR_SUBDOMAIN>.workers.dev

Your Worker will be deployed to your custom [`workers.dev`](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) subdomain. You can now visit the URL to run your AI Worker.

By finishing this tutorial, you have created a Worker, connected it to Workers AI through an AI binding, and run an inference task using the Gemma 4 26B A4B model.

## Related resources

  * [Cloudflare Developers community on Discord ↗︎](https://discord.cloudflare.com) \- Submit feature requests, report bugs, and share your feedback directly with the Cloudflare team by joining the Cloudflare Discord server.
  * [Models](https://developers.cloudflare.com/workers-ai/models/) \- Browse the Workers AI models catalog.
  * [AI SDK](https://developers.cloudflare.com/workers-ai/configuration/ai-sdk/) \- Learn how to integrate with an AI model.



[PreviousOverview](https://developers.cloudflare.com/workers-ai/get-started/)[NextREST API](https://developers.cloudflare.com/workers-ai/get-started/rest-api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/get-started/workers-wrangler.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
