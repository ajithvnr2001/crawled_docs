---
url: https://developers.cloudflare.com/ai-search/how-to/simple-search-engine/
title: Create a simple search engine \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:59.241026+00:00
---

# Create a simple search engine · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/how-to/simple-search-engine/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /How to
  4. /Create a simple search engine



# Create a simple search engine

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a Worker project2\. Bind your Worker to AI Search3\. Add the search code4\. Run and deployNext steps

This guide builds a search engine that returns the file names matching a query, using the `search()` method on the [Workers binding](https://developers.cloudflare.com/ai-search/api/search/workers-binding/). You can adapt it to use the [REST API](https://developers.cloudflare.com/ai-search/api/search/rest-api/) instead.

For the best results with this pattern:

  * Disable query rewriting so the original user query is matched directly.
  * Configure your AI Search instance with small chunk sizes (256 tokens is usually enough).



## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

You also need an AI Search instance that already contains indexed content. To create one and add content, refer to [Get started](https://developers.cloudflare.com/ai-search/get-started/).

## 1\. Create a Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a new Worker project named `search-engine` using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/first-worker/):
    
    
    cf init search-engine

Wrangler

Create a new Worker project using the `create-cloudflare` CLI (C3). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `search-engine` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- search-engine
    
    
    yarn create cloudflare search-engine
    
    
    pnpm create cloudflare@latest search-engine

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Go to your application directory:
    
    
    cd search-engine

## 2\. Bind your Worker to AI Search

Add the following to your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "search-engine",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI_SEARCH: bindings.aiSearchNamespace({
    			namespace: "default",
    			dev: { remote: true },
    		}),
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

This binds the `default` [namespace](https://developers.cloudflare.com/ai-search/concepts/namespaces/) to `env.AI_SEARCH`. Enabling the remote option lets your local development server proxy requests to your deployed instance, since AI Search does not run locally.

## 3\. Add the search code

Update `src/index.ts`. This Worker reads a query from the URL, searches your instance, and returns the file name of each matching chunk. Replace `my-instance` with the name of your instance.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		const userQuery = url.searchParams.get("query") ?? "What is Cloudflare?";
    
    		const searchResult = await env.AI_SEARCH.get("my-instance").search({
    			messages: [{ role: "user", content: userQuery }],
    		});
    
    		return Response.json({
    			files: searchResult.chunks.map((chunk) => chunk.item.key),
    		});
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	AI_SEARCH: AiSearchNamespace;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const url = new URL(request.url);
    		const userQuery = url.searchParams.get("query") ?? "What is Cloudflare?";
    
    		const searchResult = await env.AI_SEARCH.get("my-instance").search({
    			messages: [{ role: "user", content: userQuery }],
    		});
    
    		return Response.json({
    			files: searchResult.chunks.map((chunk) => chunk.item.key),
    		});
    	},
    } satisfies ExportedHandler<Env>;

## 4\. Run and deploy

Start a local development server:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

Wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

Query the local server at the URL printed in your terminal, for example `http://localhost:8787/?query=your+search+terms` (Wrangler) or `http://localhost:5173/?query=your+search+terms` (`cf`).

Log in with your Cloudflare account:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf auth login

Wrangler

npmyarnpnpm
    
    
    npx wrangler login
    
    
    yarn wrangler login
    
    
    pnpm wrangler login

Deploy your Worker to make it accessible on the Internet:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## Next steps

### [Search Workers binding](https://developers.cloudflare.com/ai-search/api/search/workers-binding/)

Full reference for searching and chatting from a Worker.

### [Query rewriting](https://developers.cloudflare.com/ai-search/configuration/retrieval/query-rewriting/)

Control whether AI Search rewrites the query before searching.

[PreviousShow source citations in responses](https://developers.cloudflare.com/ai-search/how-to/chunk-citations/)[NextFetch and index single web pages](https://developers.cloudflare.com/ai-search/how-to/fetch-and-index-web-pages/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/how-to/simple-search-engine.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
