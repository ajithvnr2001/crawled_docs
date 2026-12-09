---
url: https://developers.cloudflare.com/browser-run/how-to/deploy-worker/
title: Deploy a Browser Run Worker \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:46.227631+00:00
---

# Deploy a Browser Run Worker · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/how-to/deploy-worker/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Tutorials
  4. /Deploy a Browser Run Worker



# Deploy a Browser Run Worker

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRelated resources

By following this guide, you will create a Worker that uses the Browser Run API to take screenshots from web pages. This is a common use case for browser automation.

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

#### 1\. Create a Worker project

[Cloudflare Workers](https://developers.cloudflare.com/workers/) provides a serverless execution environment that allows you to create new applications or augment existing ones without configuring or maintaining infrastructure. Your Worker application is a container to interact with a headless browser to do actions, such as taking screenshots.

Create a new Worker project named `browser-worker`:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf init browser-worker

Wrangler

npmyarnpnpm
    
    
    npm create cloudflare@latest -- browser-worker
    
    
    yarn create cloudflare browser-worker
    
    
    pnpm create cloudflare@latest browser-worker

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `JavaScript / TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Change into the project directory:
    
    
    cd browser-worker

#### 2\. Install Puppeteer

In your `browser-worker` directory, install Cloudflare’s [fork of Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/):

npmyarnpnpmbun
    
    
    npm i -D @cloudflare/puppeteer
    
    
    yarn add -D @cloudflare/puppeteer
    
    
    pnpm add -D @cloudflare/puppeteer
    
    
    bun add -d @cloudflare/puppeteer

#### 3\. Create a KV namespace

Browser Run can be used with other developer products. You might need a [relational database](https://developers.cloudflare.com/d1/), an [R2 bucket](https://developers.cloudflare.com/r2/) to archive your crawled pages and assets, a [Durable Object](https://developers.cloudflare.com/durable-objects/) to keep your browser instance alive and share it with multiple requests, or [Queues](https://developers.cloudflare.com/queues/) to handle your jobs asynchronously.

For the purpose of this example, we will use a [KV store](https://developers.cloudflare.com/kv/concepts/kv-namespaces/) to cache your screenshots.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

With `cf`, you do not need to create a KV namespace manually. Declare `bindings.kv()` without an `id` in the next step, and `cf deploy` provisions the namespace automatically (while `cf dev` uses local KV storage).

Wrangler

Create a KV namespace:

npmyarnpnpm
    
    
    npx wrangler kv namespace create BROWSER_KV_DEMO
    
    
    yarn wrangler kv namespace create BROWSER_KV_DEMO
    
    
    pnpm wrangler kv namespace create BROWSER_KV_DEMO

Take note of the namespace ID for the next step.

#### 4\. Configure your Worker

Configure your `browser-worker` project by adding a [browser binding](https://developers.cloudflare.com/browser-run/reference/configuration/#bindings), a KV namespace binding, and the [Node.js compatibility flag](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#nodejs-compatibility-flag). Bindings allow your Workers to interact with resources on the Cloudflare developer platform. Your browser binding name is set by you; this guide uses `MYBROWSER`. Browser bindings allow for communication between a Worker and a headless browser which allows you to do actions such as taking a screenshot, generating a PDF, and more.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "browser-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-09",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		MYBROWSER: bindings.browser(),
    		BROWSER_KV_DEMO: bindings.kv(),
    	},
    },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "browser-worker",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"compatibility_flags": ["nodejs_compat"],
    	"browser": {
    		"binding": "MYBROWSER",
    	},
    	"kv_namespaces": [
    		{
    			"binding": "BROWSER_KV_DEMO",
    			"id": "<YOUR_KV_NAMESPACE_ID>",
    		},
    	],
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "browser-worker"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    compatibility_flags = [ "nodejs_compat" ]
    
    [browser]
    binding = "MYBROWSER"
    
    [[kv_namespaces]]
    binding = "BROWSER_KV_DEMO"
    id = "<YOUR_KV_NAMESPACE_ID>"

#### 5\. Code

Update `src/index.ts` with your Worker code:

src/index.jsjs
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    export default {
    	async fetch(request, env) {
    		const { searchParams } = new URL(request.url);
    		let url = searchParams.get("url");
    		let img;
    		if (url) {
    			url = new URL(url).toString(); // normalize
    			img = await env.BROWSER_KV_DEMO.get(url, { type: "arrayBuffer" });
    			if (img === null) {
    				const browser = await puppeteer.launch(env.MYBROWSER);
    				const page = await browser.newPage();
    				await page.goto(url);
    				img = await page.screenshot();
    				await env.BROWSER_KV_DEMO.put(url, img, {
    					expirationTtl: 60 * 60 * 24,
    				});
    				await browser.close();
    			}
    			return new Response(img, {
    				headers: {
    					"content-type": "image/jpeg",
    				},
    			});
    		} else {
    			return new Response("Please add an ?url=https://example.com/ parameter");
    		}
    	},
    };

src/index.tsts
    
    
    import puppeteer from "@cloudflare/puppeteer";
    
    interface Env {
    	MYBROWSER: Fetcher;
    	BROWSER_KV_DEMO: KVNamespace;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const { searchParams } = new URL(request.url);
    		let url = searchParams.get("url");
    		let img: ArrayBuffer | Uint8Array | null;
    		if (url) {
    			url = new URL(url).toString(); // normalize
    			img = await env.BROWSER_KV_DEMO.get(url, { type: "arrayBuffer" });
    			if (img === null) {
    				const browser = await puppeteer.launch(env.MYBROWSER);
    				const page = await browser.newPage();
    				await page.goto(url);
    				img = await page.screenshot();
    				await env.BROWSER_KV_DEMO.put(url, img, {
    					expirationTtl: 60 * 60 * 24,
    				});
    				await browser.close();
    			}
    			return new Response(img, {
    				headers: {
    					"content-type": "image/jpeg",
    				},
    			});
    		} else {
    			return new Response("Please add an ?url=https://example.com/ parameter");
    		}
    	},
    } satisfies ExportedHandler<Env>;

This Worker instantiates a browser using Puppeteer, opens a new page, navigates to the location of the 'url' parameter, takes a screenshot of the page, stores the screenshot in KV, closes the browser, and responds with the JPEG image of the screenshot.

If your Worker is running in production, it will store the screenshot in your production KV namespace. During local development, it stores screenshots in local KV storage.

If the same `url` is requested again, it will use the cached version in KV instead, unless it expired.

#### 6\. Test

Test your Worker locally:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

Wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To test taking your first screenshot, open `http://localhost:5173/?url=https://example.com`.

Wrangler

To test taking your first screenshot, open `http://localhost:8787/?url=https://example.com`.

Connect to remote Browser Run during local development

By default, local development runs Puppeteer, Playwright, CDP, and `.quickAction()` against local Chrome. To connect to Cloudflare's managed Browser Run service instead, set `dev: { remote: true }` on `bindings.browser()` in `cloudflare.config.ts` (or `"remote": true` on the browser binding in Wrangler configuration). For more information, refer to [remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings).

#### 7\. Deploy

Deploy your Worker to the Cloudflare global network:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

To take your first screenshot, open:
    
    
    https://<YOUR_WORKER>.<YOUR_SUBDOMAIN>.workers.dev/?url=https://example.com

## Related resources

  * Other [Puppeteer examples](https://developers.cloudflare.com/browser-run/examples/#browser-automation-examples)



[PreviousExamples](https://developers.cloudflare.com/browser-run/examples/)[NextGenerate PDFs Using HTML and CSS](https://developers.cloudflare.com/browser-run/how-to/pdf-generation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/how-to/deploy-worker.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
