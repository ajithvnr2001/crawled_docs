---
url: https://developers.cloudflare.com/ai-search/how-to/bring-your-own-generation-model/
title: Bring your own generation model \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:59.808755+00:00
---

# Bring your own generation model · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/how-to/bring-your-own-generation-model/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /How to
  4. /Bring your own generation model



# Bring your own generation model

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a Worker project2\. Install the AI SDK and OpenAI provider3\. Bind your Worker and set your API key4\. Add the code5\. Run and deployNext steps

By default, AI Search uses a Workers AI model to generate responses. To use a model outside of Workers AI, use AI Search for `search` and pass the retrieved content to a different model for generation. This guide uses an OpenAI model.

Note

AI Search supports [bringing your own models natively](https://developers.cloudflare.com/ai-search/configuration/models/). You can attach provider keys through AI Gateway and select third-party models directly in your AI Search settings. The example below still works, but the recommended approach is to configure your external model through AI Gateway.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

You also need:

  * An AI Search instance that already contains indexed content. To create one and add content, refer to [Get started](https://developers.cloudflare.com/ai-search/get-started/).
  * An [OpenAI API key ↗︎](https://platform.openai.com/api-keys).



## 1\. Create a Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a new Worker project named `byo-model` using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/first-worker/):
    
    
    cf init byo-model

Wrangler

Create a new Worker project using the `create-cloudflare` CLI (C3). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `byo-model` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- byo-model
    
    
    yarn create cloudflare byo-model
    
    
    pnpm create cloudflare@latest byo-model

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Go to your application directory:
    
    
    cd byo-model

## 2\. Install the AI SDK and OpenAI provider

Install the [AI SDK ↗︎](https://sdk.vercel.ai/) and its OpenAI provider:

npmyarnpnpmbun
    
    
    npm i ai @ai-sdk/openai
    
    
    yarn add ai @ai-sdk/openai
    
    
    pnpm add ai @ai-sdk/openai
    
    
    bun add ai @ai-sdk/openai

## 3\. Bind your Worker and set your API key

Add the AI Search binding to your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "byo-model",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	env: {
      		AI_SEARCH: bindings.aiSearchNamespace({
      			namespace: "default",
      			dev: { remote: true },
      		}),
      		OPENAI_API_KEY: bindings.secret(),
      	},
      },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "ai_search_namespaces": [
        {
          "binding": "AI_SEARCH",
          "namespace": "default",
          "remote": true
        }
      ]
    }
    
    
    [[ai_search_namespaces]]
    binding = "AI_SEARCH"
    namespace = "default"
    remote = true

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

In `cloudflare.config.ts`, declaring `OPENAI_API_KEY: bindings.secret()` exposes the secret to both `cf dev` and `cf deploy`. Add your key to an uncommitted `.dev.vars` file in your project root for local development:

.dev.varstxt
    
    
    OPENAI_API_KEY="<YOUR_OPENAI_API_KEY>"

You will upload this file when deploying with `cf deploy --secrets-file .dev.vars`.

Wrangler

Store your OpenAI API key as a [secret](https://developers.cloudflare.com/workers/configuration/secrets/):
    
    
    npx wrangler secret put OPENAI_API_KEY

For local development, add the key to a `.dev.vars` file in your project root instead:

.dev.varstxt
    
    
    OPENAI_API_KEY="<YOUR_OPENAI_API_KEY>"

## 4\. Add the code

Update `src/index.ts`. This Worker searches your instance, formats the retrieved chunks, and passes them to OpenAI to generate an answer. Replace `my-instance` with the name of your instance.

src/index.jsjs
    
    
    import { createOpenAI } from "@ai-sdk/openai";
    import { generateText } from "ai";
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		const userQuery = url.searchParams.get("query") ?? "What is Cloudflare?";
    
    		// Search for documents in AI Search.
    		const searchResult = await env.AI_SEARCH.get("my-instance").search({
    			messages: [{ role: "user", content: userQuery }],
    		});
    
    		if (searchResult.chunks.length === 0) {
    			return Response.json({ text: `No data found for query "${userQuery}"` });
    		}
    
    		// Join the retrieved chunks into a single string.
    		const chunks = searchResult.chunks
    			.map((chunk) => `<file name="${chunk.item.key}">${chunk.text}</file>`)
    			.join("\n\n");
    
    		// Send the query and retrieved content to OpenAI for the answer.
    		const openai = createOpenAI({ apiKey: env.OPENAI_API_KEY });
    		const generateResult = await generateText({
    			model: openai("gpt-4o-mini"),
    			messages: [
    				{
    					role: "system",
    					content:
    						"You are a helpful assistant. Answer the user question using the provided files.",
    				},
    				{ role: "user", content: chunks },
    				{ role: "user", content: userQuery },
    			],
    		});
    
    		return Response.json({ text: generateResult.text });
    	},
    };

src/index.tsts
    
    
    import { createOpenAI } from "@ai-sdk/openai";
    import { generateText } from "ai";
    
    export interface Env {
    	AI_SEARCH: AiSearchNamespace;
    	OPENAI_API_KEY: string;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const url = new URL(request.url);
    		const userQuery = url.searchParams.get("query") ?? "What is Cloudflare?";
    
    		// Search for documents in AI Search.
    		const searchResult = await env.AI_SEARCH.get("my-instance").search({
    			messages: [{ role: "user", content: userQuery }],
    		});
    
    		if (searchResult.chunks.length === 0) {
    			return Response.json({ text: `No data found for query "${userQuery}"` });
    		}
    
    		// Join the retrieved chunks into a single string.
    		const chunks = searchResult.chunks
    			.map((chunk) => `<file name="${chunk.item.key}">${chunk.text}</file>`)
    			.join("\n\n");
    
    		// Send the query and retrieved content to OpenAI for the answer.
    		const openai = createOpenAI({ apiKey: env.OPENAI_API_KEY });
    		const generateResult = await generateText({
    			model: openai("gpt-4o-mini"),
    			messages: [
    				{
    					role: "system",
    					content:
    						"You are a helpful assistant. Answer the user question using the provided files.",
    				},
    				{ role: "user", content: chunks },
    				{ role: "user", content: userQuery },
    			],
    		});
    
    		return Response.json({ text: generateResult.text });
    	},
    } satisfies ExportedHandler<Env>;

## 5\. Run and deploy

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Start a local development server, then query it at `http://localhost:5173/?query=your+search+terms`:
    
    
    cf dev

Authenticate with your Cloudflare account, then deploy your Worker with your secrets file:
    
    
    cf auth login
    cf deploy --secrets-file .dev.vars

Wrangler

Start a local development server, then query it at `http://localhost:8787/?query=your+search+terms`:
    
    
    npx wrangler dev

Log in with your Cloudflare account, then deploy your Worker to make it accessible on the Internet:
    
    
    npx wrangler login
    npx wrangler deploy

## Next steps

### [Models](https://developers.cloudflare.com/ai-search/configuration/models/)

Use third-party models natively through AI Gateway.

### [Search Workers binding](https://developers.cloudflare.com/ai-search/api/search/workers-binding/)

Full reference for searching and chatting from a Worker.

[PreviousFetch and index single web pages](https://developers.cloudflare.com/ai-search/how-to/fetch-and-index-web-pages/)[NextTalk to your knowledge base](https://developers.cloudflare.com/ai-search/how-to/talk-to-your-knowledge-base/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/how-to/bring-your-own-generation-model.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
