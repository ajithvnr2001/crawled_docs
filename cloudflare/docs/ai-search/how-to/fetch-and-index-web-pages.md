---
url: https://developers.cloudflare.com/ai-search/how-to/fetch-and-index-web-pages/
title: Fetch and index single web pages \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:47.054689+00:00
---

# Fetch and index single web pages · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/how-to/fetch-and-index-web-pages/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /How to
  4. /Fetch and index single web pages



# Fetch and index single web pages

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhen to use this patternPrerequisites1\. Create a Worker project2\. Configure bindings3\. Add the Worker code4\. Attach metadata for filtering5\. Run and deployNext steps

This guide builds a Worker that fetches a single web page's rendered HTML with the [Browser Run](https://developers.cloudflare.com/browser-run/) [`/content` endpoint](https://developers.cloudflare.com/browser-run/quick-actions/content-endpoint/) and uploads it to an [AI Search](https://developers.cloudflare.com/ai-search/) instance's [built-in storage](https://developers.cloudflare.com/ai-search/configuration/data-source/built-in-storage/) using the [Items API](https://developers.cloudflare.com/ai-search/api/items/workers-binding/). AI Search then indexes the page so it is searchable, the same as any other uploaded document. The Worker also exposes a `/search` endpoint that queries the indexed pages, so one service both indexes and searches.

## When to use this pattern

Use this pattern to index one page, or a small hand-picked set of pages, on demand. To crawl and continuously index an entire site, use the AI Search [website data source](https://developers.cloudflare.com/ai-search/configuration/data-source/website/) instead.

Both Browser Run and the AI Search instance are reached through bindings, so a single Worker can fetch a page and index it without a public endpoint in between.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

You also need an AI Search instance to upload to. To create one, refer to [Get started](https://developers.cloudflare.com/ai-search/get-started/). This guide uploads to the instance's built-in storage, so the instance does not need an external data source.

## 1\. Create a Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a new Worker project named `fetch-and-index` using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/first-worker/):
    
    
    cf init fetch-and-index

Wrangler

Create a new Worker project using the `create-cloudflare` CLI (C3). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications to Cloudflare.

Create a new project named `fetch-and-index` by running:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- fetch-and-index
    
    
    yarn create cloudflare fetch-and-index
    
    
    pnpm create cloudflare@latest fetch-and-index

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Go to your application directory:
    
    
    cd fetch-and-index

## 2\. Configure bindings

Add both bindings to your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)): a [browser binding](https://developers.cloudflare.com/browser-run/reference/configuration/#bindings) for Browser Run and an [AI Search namespace binding](https://developers.cloudflare.com/ai-search/api/items/workers-binding/) for uploads. The `/content` endpoint runs through the browser binding, so you do not need to install Puppeteer or any other package.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "fetch-and-index",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	env: {
      		BROWSER: bindings.browser({ dev: { remote: true } }),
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
      "name": "fetch-and-index",
      "main": "src/index.ts",
      "upload_source_maps": true,
      // Set this to today's date
      "compatibility_date": "2026-12-09",
      "browser": {
        "binding": "BROWSER",
        "remote": true
      },
      "ai_search_namespaces": [
        {
          "binding": "AI_SEARCH",
          "namespace": "default",
          "remote": true
        }
      ]
    }
    
    
    name = "fetch-and-index"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    
    [browser]
    binding = "BROWSER"
    remote = true
    
    [[ai_search_namespaces]]
    binding = "AI_SEARCH"
    namespace = "default"
    remote = true

The browser binding's `quickAction` method requires a compatibility date of `2026-03-24` or later, and is not supported in local development without remote mode. Enabling remote mode (`dev: { remote: true }` in `cloudflare.config.ts`, or `remote = true` in Wrangler) on both bindings proxies Browser Run and AI Search requests to Cloudflare during local development.

## 3\. Add the Worker code

Update `src/index.ts`. This Worker has two routes: a request with a `?url=` parameter fetches that page's rendered HTML and indexes it, and a request to `/search?q=` queries the indexed content. Replace `my-instance` with the name of your instance.

src/index.jsjs
    
    
    // The instance that indexes the fetched page.
    const INSTANCE_NAME = "my-instance";
    
    // Build a stable item key that ends in .html, so AI Search converts the HTML
    // to Markdown before indexing it.
    function itemKey(pageUrl) {
    	const slug = `${pageUrl.hostname}${pageUrl.pathname}`
    		.replace(/[^a-zA-Z0-9]+/g, "-")
    		.replace(/^-+|-+$/g, "");
    	return `${slug || "index"}.html`;
    }
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    
    		// Search route: query the indexed content and return the matching chunks.
    		if (url.pathname === "/search") {
    			const query = url.searchParams.get("q");
    			if (!query) {
    				return new Response("Add a ?q= query parameter", { status: 400 });
    			}
    			const results = await env.AI_SEARCH.get(INSTANCE_NAME).search({ query });
    			return Response.json({
    				query: results.search_query,
    				results: results.chunks.map((chunk) => ({
    					key: chunk.item.key,
    					score: chunk.score,
    					text: chunk.text,
    				})),
    			});
    		}
    
    		// Index route: fetch a URL's rendered HTML and index it.
    		const target = url.searchParams.get("url");
    		if (!target) {
    			return new Response(
    				"Add a ?url= parameter to index a page, or use /search?q= to search",
    				{ status: 400 },
    			);
    		}
    
    		const pageUrl = new URL(target);
    
    		// Fetch the fully rendered HTML with the Browser Run /content endpoint.
    		// networkidle2 waits until the page has no more than two network
    		// connections for at least 500 ms, giving client-side JavaScript time
    		// to render the content.
    		const response = await env.BROWSER.quickAction("content", {
    			url: pageUrl.toString(),
    			gotoOptions: {
    				waitUntil: "networkidle2",
    				timeout: 30000,
    			},
    		});
    
    		if (!response.ok) {
    			const detail = (await response.text()).slice(0, 500);
    			return new Response(
    				`Browser Run failed with ${response.status}: ${detail}`,
    				{ status: 502 },
    			);
    		}
    
    		// The /content endpoint returns a JSON envelope with the rendered HTML
    		// in the result field.
    		const data = await response.json();
    
    		if (!data.success || typeof data.result !== "string") {
    			return new Response("Browser Run returned an unsuccessful response", {
    				status: 502,
    			});
    		}
    
    		const html = data.result;
    
    		// Upload the rendered HTML to built-in storage. uploadAndPoll waits until
    		// the page is indexed and searchable.
    		const item = await env.AI_SEARCH.get(INSTANCE_NAME).items.uploadAndPoll(
    			itemKey(pageUrl),
    			html,
    			{ timeoutMs: 60_000 },
    		);
    
    		return Response.json({ key: item.key, status: item.status });
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	BROWSER: BrowserRun;
    	AI_SEARCH: AiSearchNamespace;
    }
    
    // The instance that indexes the fetched page.
    const INSTANCE_NAME = "my-instance";
    
    // Build a stable item key that ends in .html, so AI Search converts the HTML
    // to Markdown before indexing it.
    function itemKey(pageUrl: URL): string {
    	const slug = `${pageUrl.hostname}${pageUrl.pathname}`
    		.replace(/[^a-zA-Z0-9]+/g, "-")
    		.replace(/^-+|-+$/g, "");
    	return `${slug || "index"}.html`;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const url = new URL(request.url);
    
    		// Search route: query the indexed content and return the matching chunks.
    		if (url.pathname === "/search") {
    			const query = url.searchParams.get("q");
    			if (!query) {
    				return new Response("Add a ?q= query parameter", { status: 400 });
    			}
    			const results = await env.AI_SEARCH.get(INSTANCE_NAME).search({ query });
    			return Response.json({
    				query: results.search_query,
    				results: results.chunks.map((chunk) => ({
    					key: chunk.item.key,
    					score: chunk.score,
    					text: chunk.text,
    				})),
    			});
    		}
    
    		// Index route: fetch a URL's rendered HTML and index it.
    		const target = url.searchParams.get("url");
    		if (!target) {
    			return new Response(
    				"Add a ?url= parameter to index a page, or use /search?q= to search",
    				{ status: 400 },
    			);
    		}
    
    		const pageUrl = new URL(target);
    
    		// Fetch the fully rendered HTML with the Browser Run /content endpoint.
    		// networkidle2 waits until the page has no more than two network
    		// connections for at least 500 ms, giving client-side JavaScript time
    		// to render the content.
    		const response = await env.BROWSER.quickAction("content", {
    			url: pageUrl.toString(),
    			gotoOptions: {
    				waitUntil: "networkidle2",
    				timeout: 30000,
    			},
    		});
    
    		if (!response.ok) {
    			const detail = (await response.text()).slice(0, 500);
    			return new Response(
    				`Browser Run failed with ${response.status}: ${detail}`,
    				{ status: 502 },
    			);
    		}
    
    		// The /content endpoint returns a JSON envelope with the rendered HTML
    		// in the result field.
    		const data = (await response.json()) as {
    			success: boolean;
    			result?: string;
    		};
    
    		if (!data.success || typeof data.result !== "string") {
    			return new Response("Browser Run returned an unsuccessful response", {
    				status: 502,
    			});
    		}
    
    		const html = data.result;
    
    		// Upload the rendered HTML to built-in storage. uploadAndPoll waits until
    		// the page is indexed and searchable.
    		const item = await env.AI_SEARCH.get(INSTANCE_NAME).items.uploadAndPoll(
    			itemKey(pageUrl),
    			html,
    			{ timeoutMs: 60_000 },
    		);
    
    		return Response.json({ key: item.key, status: item.status });
    	},
    } satisfies ExportedHandler<Env>;

The `.html` item key tells AI Search to run the content through [Markdown conversion](https://developers.cloudflare.com/workers-ai/features/markdown-conversion/), which strips boilerplate such as the header and footer before indexing.

Caution

Fetch only URLs you trust. A Worker that fetches arbitrary user-supplied URLs can become an open proxy. Consider restricting the accepted hostnames to an allowlist. Uploaded content is also limited to 4 MB per item.

## 4\. Attach metadata for filtering

This step is optional. Because this Worker controls the upload, you can enrich each page with structured [metadata](https://developers.cloudflare.com/ai-search/configuration/indexing/metadata/), such as its title and section, and then [filter searches](https://developers.cloudflare.com/ai-search/configuration/retrieval/filtering/) by those fields. This is something the built-in crawler cannot do on its own.

First, define the custom metadata fields on your instance. If you are creating the instance now, pass them to `create`:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create my-instance --custom-metadata '[{"field_name":"title","data_type":"text"},{"field_name":"section","data_type":"text"}]'

Wrangler
    
    
    npx wrangler ai-search create my-instance --type builtin --custom-metadata title:text --custom-metadata section:text

To add fields to an existing instance, use the dashboard under **Settings** , or the [`update()`](https://developers.cloudflare.com/ai-search/api/instances/workers-binding/#update) binding method. An instance supports up to five custom fields, and each field can be a `text`, `number`, `boolean`, or `datetime` type. Changing the schema re-indexes existing documents.

Next, use the Browser Run [`/json` endpoint](https://developers.cloudflare.com/browser-run/quick-actions/json-endpoint/) to extract those fields from the same page. It runs through the same browser binding and returns structured JSON that matches a schema you provide. In the `fetch` handler from step 3, after you have the rendered `html` and before the upload, add:
    
    
    // Extract structured metadata from the page with the /json endpoint.
    // response_format constrains the model to the fields you defined above.
    // Treat extraction as best-effort: if it fails, index the page without metadata.
    const metadata: Record<string, string> = {};
    try {
    	const jsonResponse = await env.BROWSER.quickAction("json", {
    		url: pageUrl.toString(),
    		prompt: "Extract the page title and its top-level section.",
    		response_format: {
    			type: "json_schema",
    			json_schema: {
    				type: "object",
    				properties: {
    					title: { type: "string" },
    					section: { type: "string" },
    				},
    				required: ["title"],
    			},
    		},
    	});
    
    	const extracted = (await jsonResponse.json()) as {
    		result?: Record<string, unknown>;
    	};
    
    	// Metadata values must be strings, so coerce each value and drop empty ones.
    	for (const [key, value] of Object.entries(extracted.result ?? {})) {
    		if (value) metadata[key] = String(value);
    	}
    } catch {
    	// Ignore extraction errors and index the page without metadata.
    }

Then pass `metadata` in the upload options:
    
    
    const item = await env.AI_SEARCH.get(INSTANCE_NAME).items.uploadAndPoll(
    	itemKey(pageUrl),
    	html,
    	{ timeoutMs: 60_000, metadata },
    );

Once indexed, you can restrict queries to pages in a given section, for example. Refer to [Filtering](https://developers.cloudflare.com/ai-search/configuration/retrieval/filtering/) for the query syntax.

## 5\. Run and deploy

Start a local development server. With remote mode enabled on both bindings, the `/content` endpoint and AI Search run against Cloudflare during local development:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

Wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

Index a page by passing its URL:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    curl "http://localhost:5173/?url=https://example.com/"

Wrangler
    
    
    curl "http://localhost:8787/?url=https://example.com/"

The response contains the item key and its status (`completed` once indexed):
    
    
    { "key": "example-com.html", "status": "completed" }

Then query the indexed content through the same Worker's `/search` endpoint:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    curl "http://localhost:5173/search?q=what+is+this+domain+for"

Wrangler
    
    
    curl "http://localhost:8787/search?q=what+is+this+domain+for"
    
    
    {
    	"query": "what is this domain for",
    	"results": [
    		{
    			"key": "example-com.html",
    			"score": 0.75,
    			"text": "# Example Domain\nThis domain is for use in documentation examples..."
    		}
    	]
    }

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

### [Browser Run /content endpoint](https://developers.cloudflare.com/browser-run/quick-actions/content-endpoint/)

Fetch the fully rendered HTML of a page after JavaScript runs, with options for load behavior and blocking.

### [Items Workers binding](https://developers.cloudflare.com/ai-search/api/items/workers-binding/)

Full reference for uploading, listing, and deleting documents in built-in storage.

### [Website data source](https://developers.cloudflare.com/ai-search/configuration/data-source/website/)

Crawl and index a domain you own automatically, following its sitemap.

[PreviousCreate a simple search engine](https://developers.cloudflare.com/ai-search/how-to/simple-search-engine/)[NextBring your own generation model](https://developers.cloudflare.com/ai-search/how-to/bring-your-own-generation-model/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/how-to/fetch-and-index-web-pages.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
