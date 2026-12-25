---
url: https://developers.cloudflare.com/ai-search/agent-sdks/ai-sdk/
title: AI SDK \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-25T08:45:45.924340+00:00
---

# AI SDK · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/agent-sdks/ai-sdk/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /Agents
  4. /AI SDK



# AI SDK

Last updated Dec 24, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a Worker project2\. Install the AI SDK and provider3\. Bind your Worker to AI Search4\. Create an instance and index content5\. Query your instance Generate a response Stream a response Search as a tool6\. Test it locally7\. DeployConsiderationsNext steps

The [Vercel AI SDK ↗︎](https://sdk.vercel.ai/) is a TypeScript toolkit for building applications with large language models. The [`ai-search-provider` ↗︎](https://www.npmjs.com/package/ai-search-provider) package connects AI Search to the AI SDK, so you can generate responses grounded in your indexed content, retrieve chunks, and manage documents from the same API.

This guide builds a Worker that creates an AI Search instance, uploads and indexes a document, and then queries it with the AI SDK.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a new Worker project named `ai-search-ai-sdk` using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/first-worker/):
    
    
    cf init ai-search-ai-sdk

Wrangler

Create a new Worker project using the `create-cloudflare` CLI (C3). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `ai-search-ai-sdk` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- ai-search-ai-sdk
    
    
    yarn create cloudflare ai-search-ai-sdk
    
    
    pnpm create cloudflare@latest ai-search-ai-sdk

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Go to your application directory:
    
    
    cd ai-search-ai-sdk

## 2\. Install the AI SDK and provider

Install the AI SDK and the AI Search provider. The provider requires AI SDK v6 (`ai@^6`):

npmyarnpnpmbun
    
    
    npm i ai ai-search-provider
    
    
    yarn add ai ai-search-provider
    
    
    pnpm add ai ai-search-provider
    
    
    bun add ai ai-search-provider

## 3\. Bind your Worker to AI Search

Create a binding between your Worker and AI Search. [Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Worker to interact with resources on the Cloudflare Developer Platform.

Add the following to your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "ai-search-ai-sdk",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-24",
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

This binds the `default` [namespace](https://developers.cloudflare.com/ai-search/concepts/namespaces/) to `env.AI_SEARCH`. Enabling the remote option lets your local development server proxy requests to your deployed instance, since AI Search does not run locally. The namespace binding requires a compatibility date of `2026-03-27` or later, which new projects already satisfy.

## 4\. Create an instance and index content

Add a `/setup` route that creates an instance and uploads a document. New instances use [hybrid search](https://developers.cloudflare.com/ai-search/configuration/indexing/hybrid-search/) by default.

The `create()` method is on the namespace binding (`env.AI_SEARCH`), not on the provider client. Creating an instance that already exists throws, so the following code ignores that error on subsequent runs.

src/index.jsjs
    
    
    import { createAISearchNamespace } from "ai-search-provider";
    import { generateText, streamText } from "ai";
    
    const INSTANCE_NAME = "knowledge-base";
    
    const SAMPLE_DOC = `# Caching on Cloudflare
    Cloudflare caches static assets at the edge. Use Cache Rules to control what is
    cached, set an Edge Cache TTL to control how long objects stay in cache, and
    purge the cache after a deploy.`;
    
    async function ensureInstance(env) {
    	try {
    		await env.AI_SEARCH.create({ id: INSTANCE_NAME });
    	} catch {
    		// intentional fallback, nothing to handle
    	}
    }
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		// createAISearchNamespace adapts the binding to the AI SDK provider API.
    		const aiSearch = createAISearchNamespace({ binding: env.AI_SEARCH });
    
    		// Visit /setup once to create the instance and index a document.
    		if (url.pathname === "/setup") {
    			await ensureInstance(env);
    
    			const instance = aiSearch.get(INSTANCE_NAME);
    
    			// upload() queues the file and returns immediately. Indexing runs in
    			// the background, so poll the item's status until it is searchable.
    			const { id, key } = await instance.items.upload("caching.md", SAMPLE_DOC);
    
    			let info = await instance.items.get(id).info();
    			while (info.status === "queued" || info.status === "running") {
    				await new Promise((resolve) => setTimeout(resolve, 2_000));
    				info = await instance.items.get(id).info();
    			}
    
    			return Response.json({ key, status: info.status });
    		}
    
    		// Query the instance (see the next step).
    		return new Response("Visit /setup first, then query with ?q=");
    	},
    };

src/index.tsts
    
    
    import { createAISearchNamespace } from "ai-search-provider";
    import { generateText, streamText } from "ai";
    
    interface Env {
    	AI_SEARCH: AiSearchNamespace;
    }
    
    const INSTANCE_NAME = "knowledge-base";
    
    const SAMPLE_DOC = `# Caching on Cloudflare
    Cloudflare caches static assets at the edge. Use Cache Rules to control what is
    cached, set an Edge Cache TTL to control how long objects stay in cache, and
    purge the cache after a deploy.`;
    
    async function ensureInstance(env: Env) {
    	try {
    		await env.AI_SEARCH.create({ id: INSTANCE_NAME });
    	} catch {
    		// intentional fallback, nothing to handle
    	}
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const url = new URL(request.url);
    		// createAISearchNamespace adapts the binding to the AI SDK provider API.
    		const aiSearch = createAISearchNamespace({ binding: env.AI_SEARCH });
    
    		// Visit /setup once to create the instance and index a document.
    		if (url.pathname === "/setup") {
    			await ensureInstance(env);
    
    			const instance = aiSearch.get(INSTANCE_NAME);
    
    			// upload() queues the file and returns immediately. Indexing runs in
    			// the background, so poll the item's status until it is searchable.
    			const { id, key } = await instance.items.upload("caching.md", SAMPLE_DOC);
    
    			let info = await instance.items.get(id).info();
    			while (info.status === "queued" || info.status === "running") {
    				await new Promise((resolve) => setTimeout(resolve, 2_000));
    				info = await instance.items.get(id).info();
    			}
    
    			return Response.json({ key, status: info.status });
    		}
    
    		// Query the instance (see the next step).
    		return new Response("Visit /setup first, then query with ?q=");
    	},
    } satisfies ExportedHandler<Env>;

`AiSearchNamespace` is an ambient type available after you run `cf workers types` (or `wrangler types`).

## 5\. Query your instance

There are three ways to query your instance from the AI SDK. Pick the one that fits your application:

  * Generate a response returns the complete answer in one call.
  * Stream a response sends tokens as they are generated, which suits long answers and chat interfaces.
  * Search as a tool lets the model decide when to search, which is what you want in an agent.



### Generate a response

Pass `instance.chat()` to `generateText`, and AI Search retrieves relevant content and generates a response in one call.

Replace the query placeholder in your `fetch` handler with the following:

src/index.jsjs
    
    
    const query = url.searchParams.get("q") ?? "How does caching work?";
    
    // chat() returns an AI SDK model that retrieves matching chunks and generates
    // a grounded answer in one call, so there is no separate search step.
    const { text, sources } = await generateText({
    	model: aiSearch.get(INSTANCE_NAME).chat({
    		ai_search_options: {
    			// "hybrid" ranks results from both the vector and keyword indexes.
    			retrieval: { retrieval_type: "hybrid", max_num_results: 5 },
    		},
    	}),
    	messages: [{ role: "user", content: query }],
    });
    
    // `sources` holds the retrieved chunks, so you can cite them alongside `text`.
    return Response.json({ text, sources });

src/index.tsts
    
    
    const query = url.searchParams.get("q") ?? "How does caching work?";
    
    // chat() returns an AI SDK model that retrieves matching chunks and generates
    // a grounded answer in one call, so there is no separate search step.
    const { text, sources } = await generateText({
    	model: aiSearch.get(INSTANCE_NAME).chat({
    		ai_search_options: {
    			// "hybrid" ranks results from both the vector and keyword indexes.
    			retrieval: { retrieval_type: "hybrid", max_num_results: 5 },
    		},
    	}),
    	messages: [{ role: "user", content: query }],
    });
    
    // `sources` holds the retrieved chunks, so you can cite them alongside `text`.
    return Response.json({ text, sources });

AI Search returns the retrieved chunks as AI SDK source parts in `sources`, so you can cite them alongside the generated text. Because the instance indexes both vectors and keywords, `retrieval_type: "hybrid"` uses both.

### Stream a response

For longer responses, use `streamText` instead of `generateText`. AI Search emits the retrieved chunks as source parts before the first text part.
    
    
    // streamText returns right away; tokens stream in as they are generated.
    const result = streamText({
    	model: aiSearch.get(INSTANCE_NAME).chat(),
    	messages: [{ role: "user", content: query }],
    });
    
    // toTextStreamResponse() streams the generated text only.
    return result.toTextStreamResponse();
    
    
    // streamText returns right away; tokens stream in as they are generated.
    const result = streamText({
    	model: aiSearch.get(INSTANCE_NAME).chat(),
    	messages: [{ role: "user", content: query }],
    });
    
    // toTextStreamResponse() streams the generated text only.
    return result.toTextStreamResponse();

`toTextStreamResponse()` sends the generated text and drops the sources. To stream the retrieved chunks as well, return a UI message stream with `sendSources` enabled, or read `result.fullStream` directly:
    
    
    // sendSources forwards each retrieved chunk as a source-url part. They arrive
    // before the first text part, so you can render citations as the answer streams.
    return result.toUIMessageStreamResponse({ sendSources: true });
    
    
    // sendSources forwards each retrieved chunk as a source-url part. They arrive
    // before the first text part, so you can render citations as the answer streams.
    return result.toUIMessageStreamResponse({ sendSources: true });

### Search as a tool

With `chat()`, AI Search searches your instance on every request. To let the model decide when to search instead, expose `instance.search()` as an AI SDK [tool ↗︎](https://sdk.vercel.ai/docs/foundations/tools) and pass it to a model that supports function calling, such as a [Workers AI](https://developers.cloudflare.com/workers-ai/) model. This is the pattern to use in an agent, where the model chooses between searching and other tools.

Install the Workers AI provider and Zod. Use version 3 of `workers-ai-provider`: the latest version 4 requires AI SDK v7, but `ai-search-provider` requires v6, so npm fails to install them together.

npmyarnpnpmbun
    
    
    npm i workers-ai-provider@^3 zod
    
    
    yarn add workers-ai-provider@^3 zod
    
    
    pnpm add workers-ai-provider@^3 zod
    
    
    bun add workers-ai-provider@^3 zod

Add a Workers AI binding to your Worker configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "ai-search-ai-sdk",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-24",
    	env: {
    		AI: bindings.ai({ dev: { remote: true } }),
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
      "ai": {
        "binding": "AI"
      }
    }
    
    
    [ai]
    binding = "AI"

Then define a search tool. The model calls it when it needs to retrieve content:
    
    
    import { createWorkersAI } from "workers-ai-provider";
    import { generateText, tool, stepCountIs } from "ai";
    import { z } from "zod";
    
    const instance = aiSearch.get(INSTANCE_NAME);
    // The tool-caller must support function calling. Use a dedicated model here
    // rather than the AI Search chat model, which retrieves on every request.
    const workersai = createWorkersAI({ binding: env.AI });
    
    const { text } = await generateText({
    	model: workersai("@cf/zai-org/glm-4.7-flash"),
    	messages: [{ role: "user", content: query }],
    	tools: {
    		search_knowledge_base: tool({
    			description: "Search the indexed knowledge base for relevant content.",
    			inputSchema: z.object({
    				query: z.string().describe("The search query"),
    			}),
    			// The model decides when to call this; it searches the instance.
    			execute: async ({ query }) =>
    				instance.search({
    					query,
    					ai_search_options: { retrieval: { max_num_results: 5 } },
    				}),
    		}),
    	},
    	// Cap the tool-call loop so the model cannot invoke tools indefinitely.
    	stopWhen: stepCountIs(5),
    });
    
    
    import { createWorkersAI } from "workers-ai-provider";
    import { generateText, tool, stepCountIs } from "ai";
    import { z } from "zod";
    
    const instance = aiSearch.get(INSTANCE_NAME);
    // The tool-caller must support function calling. Use a dedicated model here
    // rather than the AI Search chat model, which retrieves on every request.
    const workersai = createWorkersAI({ binding: env.AI });
    
    const { text } = await generateText({
    	model: workersai("@cf/zai-org/glm-4.7-flash"),
    	messages: [{ role: "user", content: query }],
    	tools: {
    		search_knowledge_base: tool({
    			description: "Search the indexed knowledge base for relevant content.",
    			inputSchema: z.object({
    				query: z.string().describe("The search query"),
    			}),
    			// The model decides when to call this; it searches the instance.
    			execute: async ({ query }) =>
    				instance.search({
    					query,
    					ai_search_options: { retrieval: { max_num_results: 5 } },
    				}),
    		}),
    	},
    	// Cap the tool-call loop so the model cannot invoke tools indefinitely.
    	stopWhen: stepCountIs(5),
    });

## 6\. Test it locally

Before you deploy, confirm the flow works against your instance locally, proxying the remote AI Search binding. The following output is from the generate a response option.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Start a local development server:
    
    
    cf dev

First, index the sample document by visiting `/setup`:
    
    
    curl http://localhost:5173/setup

The first `/setup` can take a minute or two while the document indexes. When it finishes, you get back the item key and a `completed` status:
    
    
    { "key": "caching.md", "status": "completed" }

Then query the instance:
    
    
    curl "http://localhost:5173/?q=How+does+caching+work%3F"

Wrangler

Start a local development server:
    
    
    npx wrangler dev

First, index the sample document by visiting `/setup`:
    
    
    curl http://localhost:8787/setup

The first `/setup` can take a minute or two while the document indexes. When it finishes, you get back the item key and a `completed` status:
    
    
    { "key": "caching.md", "status": "completed" }

Then query the instance:
    
    
    curl "http://localhost:8787/?q=How+does+caching+work%3F"

A working integration returns generated `text` grounded in your document, along with a `sources` array referencing the file it retrieved (fields trimmed):
    
    
    {
    	"text": "Cloudflare caches static assets at the edge...",
    	"sources": [{ "sourceType": "url", "url": "caching.md" }]
    }

If `sources` comes back empty, the document has not finished indexing yet. Run `/setup` again, then retry the query.

## 7\. Deploy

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

## Considerations

  * The chat model is text-only. File and image message parts are not supported.
  * Generation options such as `temperature` and `maxOutputTokens` are passed through to the instance's generation model. `maxOutputTokens` truncates the response and sets `finishReason` to `"length"`. If a model ignores an option, the result's `warnings` array stays empty, so an unsupported option fails silently.
  * AI Search uses the generation model configured on the instance by default. Pass `instance.chat({ model: "..." })` to override it per request.



## Next steps

### [Hybrid search](https://developers.cloudflare.com/ai-search/configuration/indexing/hybrid-search/)

Combine vector and keyword search with configurable fusion.

### [Instances Workers binding](https://developers.cloudflare.com/ai-search/api/instances/workers-binding/)

Full reference for create, update, list, and delete.

### [Search Workers binding](https://developers.cloudflare.com/ai-search/api/search/workers-binding/)

Full reference for searching and chatting from a Worker.

### [Agents SDK](https://developers.cloudflare.com/ai-search/agent-sdks/agents-sdk/)

Build a stateful chat agent that searches your instance.

[PreviousAgents SDK](https://developers.cloudflare.com/ai-search/agent-sdks/agents-sdk/)[NextLangChain](https://developers.cloudflare.com/ai-search/agent-sdks/langchain/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/agent-sdks/ai-sdk.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
