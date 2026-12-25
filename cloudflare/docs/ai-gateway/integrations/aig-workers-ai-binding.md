---
url: https://developers.cloudflare.com/ai-gateway/integrations/aig-workers-ai-binding/
title: Set up Workers AI with AI Gateway \u00b7 Cloudflare AI Gateway docs
method: scrapling+scrapegraph
fetched_at: 2026-12-25T08:45:47.241101+00:00
---

# Set up Workers AI with AI Gateway · Cloudflare AI Gateway docs

> Source: https://developers.cloudflare.com/ai-gateway/integrations/aig-workers-ai-binding/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Gateway](https://developers.cloudflare.com/ai-gateway/)
  3. /Integrations
  4. /Set up Workers AI with AI Gateway



# Set up Workers AI with AI Gateway

Last updated Dec 24, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a Worker Project2\. Connect your Worker to Workers AI3\. Run an inference task containing AI Gateway in your Worker4\. Develop locally with Wrangler5\. Deploy your AI WorkerNext steps

This guide will walk you through setting up and deploying a Workers AI project. You will use [Workers](https://developers.cloudflare.com/workers/), an AI Gateway binding, and a large language model (LLM), to deploy your first AI-powered application on the Cloudflare global network.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a Worker Project

You will create a new Worker project using the create-Cloudflare CLI (C3). C3 is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `hello-ai` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- hello-ai
    
    
    yarn create cloudflare hello-ai
    
    
    pnpm create cloudflare@latest hello-ai

Running `npm create cloudflare@latest` will prompt you to install the create-cloudflare package and lead you through setup. C3 will also install [Wrangler](https://developers.cloudflare.com/workers/wrangler/), the Cloudflare Developer Platform CLI.

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



This will create a new `hello-ai` directory. Your new `hello-ai` directory will include:

  * A "Hello World" Worker at `src/index.ts`.
  * A [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)



Go to your application directory:
    
    
    cd hello-ai

## 2\. Connect your Worker to Workers AI

You must create an AI binding for your Worker to connect to Workers AI. Bindings allow your Workers to interact with resources, like Workers AI, on the Cloudflare Developer Platform.

To bind Workers AI to your Worker, add the following to the end of your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/):
    
    
    {
    	"ai": {
    		"binding": "AI",
    	},
    }
    
    
    [ai]
    binding = "AI"

Your binding is [available in your Worker code](https://developers.cloudflare.com/workers/reference/migrate-to-module-workers/#bindings-in-es-modules-format) on [`env.AI`](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/).

You can use `"default"` as the gateway ID in the next step. AI Gateway automatically creates a default gateway on the first authenticated request. Alternatively, you can [create a gateway manually](https://developers.cloudflare.com/ai-gateway/get-started/) and use its ID.

## 3\. Run an inference task containing AI Gateway in your Worker

You are now ready to run an inference task in your Worker. In this case, you will use an LLM, [`gemma-4-26b-a4b-it`](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/), to answer a question.

Update the `index.ts` file in your `hello-ai` application directory with the following code:

src/index.tstypescript
    
    
    export interface Env {
    	// If you set another name in the [Wrangler configuration file](/workers/wrangler/configuration/) as the value for 'binding',
    	// replace "AI" with the variable name you defined.
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		// Specify the gateway label and other options here
    		const response = await env.AI.run(
    			"@cf/google/gemma-4-26b-a4b-it",
    			{
    				prompt: "What is the origin of the phrase Hello, World",
    			},
    			{
    				gateway: {
    					id: "default", // Uses the default gateway, or replace with your gateway ID
    					skipCache: true, // Optional: Skip cache if needed
    				},
    			},
    		);
    
    		// Return the AI response as a JSON object
    		return new Response(JSON.stringify(response), {
    			headers: { "Content-Type": "application/json" },
    		});
    	},
    } satisfies ExportedHandler<Env>;

Up to this point, you have created an AI binding for your Worker and configured your Worker to be able to execute the Gemma 4 26B A4B model. You can now test your project locally before you deploy globally.

## 4\. Develop locally with Wrangler

While in your project directory, test Workers AI locally by running [`wrangler dev`](https://developers.cloudflare.com/workers/wrangler/commands/general/#dev):
    
    
    npx wrangler dev

Workers AI local development usage charges

Using Workers AI always accesses your Cloudflare account in order to run AI models and will incur usage charges even in local development.

You will be prompted to log in after you run `wrangler dev`. When you run `npx wrangler dev`, Wrangler will give you a URL (most likely `localhost:8787`) to review your Worker. After you go to the URL Wrangler provides, you will see a message that resembles the following example:
    
    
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
    				"content": "The phrase \"Hello, World!\" originates from a simple computer program written in the early days of programming, popularized by Brian Kernighan in the 1970s.",
    				"refusal": null
    			},
    			"finish_reason": "stop",
    			"logprobs": null
    		}
    	]
    }

## 5\. Deploy your AI Worker

Before deploying your AI Worker globally, log in with your Cloudflare account by running:
    
    
    npx wrangler login

You will be directed to a web page asking you to log in to the Cloudflare dashboard. After you have logged in, you will be asked if Wrangler can make changes to your Cloudflare account. Scroll down and select **Allow** to continue.

Finally, deploy your Worker to make your project accessible on the Internet. To deploy your Worker, run:
    
    
    npx wrangler deploy

Once deployed, your Worker will be available at a URL like:
    
    
    https://hello-ai.<YOUR_SUBDOMAIN>.workers.dev

Your Worker will be deployed to your custom [`workers.dev`](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/) subdomain. You can now visit the URL to run your AI Worker.

By completing this tutorial, you have created a Worker, connected it to Workers AI through an AI Gateway binding, and successfully ran an inference task using the Gemma 4 26B A4B model.

## Next steps

  * [Workers bindings](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/) — Call third-party models, access gateway methods, and integrate with AI SDKs.



[PreviousAgents ↗︎](https://developers.cloudflare.com/agents/)[NextOverview](https://developers.cloudflare.com/ai-gateway/integrations/coding-agents/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-gateway/integrations/aig-workers-ai-binding.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
