---
url: https://developers.cloudflare.com/browser-run/how-to/browser-run-with-do/
title: Deploy a Browser Run Worker with Durable Objects \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:46.730939+00:00
---

# Deploy a Browser Run Worker with Durable Objects · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/how-to/browser-run-with-do/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Tutorials
  4. /Deploy a Browser Run Worker with Durable Objects



# Deploy a Browser Run Worker with Durable Objects

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Create a Worker project2\. Install Puppeteer3\. Create a R2 bucket4\. Configure your Worker5\. Code6\. Test7\. DeployRelated resources

By following this guide, you will create a Worker that uses the Browser Run API along with [Durable Objects](https://developers.cloudflare.com/durable-objects/) to take screenshots from web pages and store them in [R2](https://developers.cloudflare.com/r2/).

Using Durable Objects to persist browser sessions improves performance by eliminating the time that it takes to spin up a new browser session. Since Durable Objects re-uses sessions, it reduces the number of concurrent sessions needed.

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a Worker project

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

Change into the project directory:
    
    
    cd browser-worker

## 2\. Install Puppeteer

In your `browser-worker` directory, install Cloudflare’s [fork of Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/):

npmyarnpnpmbun
    
    
    npm i -D @cloudflare/puppeteer
    
    
    yarn add -D @cloudflare/puppeteer
    
    
    pnpm add -D @cloudflare/puppeteer
    
    
    bun add -d @cloudflare/puppeteer

## 3\. Create a R2 bucket

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

With `cf`, you do not need to create an R2 bucket manually. Declare `bindings.r2()` without a `name` in the next step, and `cf deploy` provisions the bucket automatically (while `cf dev` uses local R2 storage).

Wrangler

Create an R2 bucket. Note that bucket names must be lowercase and can contain only letters, numbers, and dashes.

npmyarnpnpm
    
    
    npx wrangler r2 bucket create screenshots
    
    
    yarn wrangler r2 bucket create screenshots
    
    
    pnpm wrangler r2 bucket create screenshots

To check that your bucket was created, run:

npmyarnpnpm
    
    
    npx wrangler r2 bucket list
    
    
    yarn wrangler r2 bucket list
    
    
    pnpm wrangler r2 bucket list

After running the `list` command, you will see all bucket names, including the one you have just created.

## 4\. Configure your Worker

Configure your `browser-worker` project by adding a [browser binding](https://developers.cloudflare.com/browser-run/reference/configuration/#bindings), the R2 bucket binding, a Durable Object, and the [Node.js compatibility flag](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#nodejs-compatibility-flag).

Note

Your Worker configuration must include the `nodejs_compat` compatibility flag and a compatibility date of `2025-09-15` or later.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "rendering-api-demo",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	compatibilityFlags: ["nodejs_compat"],
      	exports: {
      		Browser: exports.durableObject({ storage: "sqlite" }),
      	},
      	env: {
      		MYBROWSER: bindings.browser(),
      		BUCKET: bindings.r2(),
      		BROWSER: bindings.durableObject({
      			worker: "rendering-api-demo",
      			exportName: "Browser",
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "rendering-api-demo",
    	"main": "src/index.js",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"compatibility_flags": ["nodejs_compat"],
    	"account_id": "<ACCOUNT_ID>",
    	// Browser Run API binding
    	"browser": {
    		"binding": "MYBROWSER",
    	},
    	// Bind an R2 Bucket
    	"r2_buckets": [
    		{
    			"binding": "BUCKET",
    			"bucket_name": "screenshots",
    		},
    	],
    	// Binding to a Durable Object
    	"durable_objects": {
    		"bindings": [
    			{
    				"name": "BROWSER",
    				"class_name": "Browser",
    			},
    		],
    	},
    	"migrations": [
    		{
    			"tag": "v1", // Should be unique for each entry
    			"new_sqlite_classes": [
    				// Array of new classes
    				"Browser",
    			],
    		},
    	],
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "rendering-api-demo"
    main = "src/index.js"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    compatibility_flags = [ "nodejs_compat" ]
    account_id = "<ACCOUNT_ID>"
    
    [browser]
    binding = "MYBROWSER"
    
    [[r2_buckets]]
    binding = "BUCKET"
    bucket_name = "screenshots"
    
    [[durable_objects.bindings]]
    name = "BROWSER"
    class_name = "Browser"
    
    [[migrations]]
    tag = "v1"
    new_sqlite_classes = [ "Browser" ]

## 5\. Code

The code below uses Durable Object to instantiate a browser using Puppeteer. It then opens a series of web pages with different resolutions, takes a screenshot of each, and uploads it to R2.

The Durable Object keeps a browser session open for 60 seconds after last use. If a browser session is open, any requests will re-use the existing session rather than creating a new one. Update your Worker code by copy and pasting the following:
    
    
    import { DurableObject } from "cloudflare:workers";
    import * as puppeteer from "@cloudflare/puppeteer";
    
    export default {
    	async fetch(request, env) {
    		const obj = env.BROWSER.getByName("browser");
    
    		// Send a request to the Durable Object, then await its response
    		const resp = await obj.fetch(request);
    
    		return resp;
    	},
    };
    
    const KEEP_BROWSER_ALIVE_IN_SECONDS = 60;
    
    export class Browser extends DurableObject {
    	browser;
    	keptAliveInSeconds = 0;
    	storage;
    
    	constructor(state, env) {
    		super(state, env);
    		this.storage = state.storage;
    	}
    
    	async fetch(request) {
    		// Screen resolutions to test out
    		const width = [1920, 1366, 1536, 360, 414];
    		const height = [1080, 768, 864, 640, 896];
    
    		// Use the current date and time to create a folder structure for R2
    		const nowDate = new Date();
    		const coeff = 1000 * 60 * 5;
    		const roundedDate = new Date(
    			Math.round(nowDate.getTime() / coeff) * coeff,
    		).toString();
    		const folder = roundedDate.split(" GMT")[0];
    
    		// If there is a browser session open, re-use it
    		if (!this.browser || !this.browser.connected) {
    			console.log(`Browser DO: Starting new instance`);
    			try {
    				this.browser = await puppeteer.launch(this.env.MYBROWSER);
    			} catch (e) {
    				console.log(
    					`Browser DO: Could not start browser instance. Error: ${e}`,
    				);
    			}
    		}
    
    		// Reset keptAlive after each call to the DO
    		this.keptAliveInSeconds = 0;
    
    		// Check if browser exists before opening page
    		if (!this.browser)
    			return new Response("Browser launch failed", { status: 500 });
    
    		const page = await this.browser.newPage();
    
    		// Take screenshots of each screen size
    		for (let i = 0; i < width.length; i++) {
    			await page.setViewport({ width: width[i], height: height[i] });
    			await page.goto("https://workers.cloudflare.com/");
    			const fileName = `screenshot_${width[i]}x${height[i]}`;
    			const sc = await page.screenshot();
    
    			await this.env.BUCKET.put(`${folder}/${fileName}.jpg`, sc);
    		}
    
    		// Close tab when there is no more work to be done on the page
    		await page.close();
    
    		// Reset keptAlive after performing tasks to the DO
    		this.keptAliveInSeconds = 0;
    
    		// Set the first alarm to keep DO alive
    		const currentAlarm = await this.storage.getAlarm();
    		if (currentAlarm == null) {
    			console.log(`Browser DO: setting alarm`);
    			const TEN_SECONDS = 10 * 1000;
    			await this.storage.setAlarm(Date.now() + TEN_SECONDS);
    		}
    
    		return new Response("success");
    	}
    
    	async alarm() {
    		this.keptAliveInSeconds += 10;
    
    		// Extend browser DO life
    		if (this.keptAliveInSeconds < KEEP_BROWSER_ALIVE_IN_SECONDS) {
    			console.log(
    				`Browser DO: has been kept alive for ${this.keptAliveInSeconds} seconds. Extending lifespan.`,
    			);
    			await this.storage.setAlarm(Date.now() + 10 * 1000);
    			// You can ensure the ws connection is kept alive by requesting something
    			// or just let it close automatically when there is no work to be done
    			// for example, `await this.browser.version()`
    		} else {
    			console.log(
    				`Browser DO: exceeded life of ${KEEP_BROWSER_ALIVE_IN_SECONDS}s.`,
    			);
    			if (this.browser) {
    				console.log(`Closing browser.`);
    				await this.browser.close();
    			}
    		}
    	}
    }

[ Run Worker in Playground ](https://workers.cloudflare.com/playground#LYVwNgLglgDghgJwgegGYHsHALQBM4RwDcABAEbogB2+CAngLzbPYZb6HbW5QDGU2AAzCA7IJEBOAIxSALBIBsALhYs2wDnC40+A4ePHS5igLAAoAMLoqEAKY3sAESgBnGOhdRo1pSXV4CYhIqOGBbBgAiKBpbAA8AOgArFwjSVCgwe1DwqJiE5IjzKxt7CGwAFToYW184GBgwPgIoa2REuAA3OBdeBFgIAGpgdFxwW3NzKGB3JBIAbxJHEAQ4MkyAeTJE214IEgBfPwR0YBII3jBKXFQwRBqAd0wAa1sEFKIzKZm9gCoSbpIMBA9VsdleRxOZwAAhcrjc7sggSCwQhUmYzHFviRcLZUHBwHs5mYAJDdOhUXh+UG8AAWAAoELYAI4gWwuCAAGhI9g6AEp5iTibxrOySOgtiQGNyqB14gAhABK6wA6gBlACiCviAHNQXK6AA5bJ0iJkY73FyvCK8j6C5DIEiq+y4f4kRkstl7CDoEgQGm2RbLVaZEibba7Ll++z-e5wLwkLwuN1s9xUS2C4VpvaMtySmNxvbixLxVDU+nu1nsm3o4nExkQZZUZNuD7E-Ycsz7W2Z0UAaXV6oACgB9RUqjUK4cAQQAMgBJABq6uHc4Nw41FnWBscqrzCkEtsxmD2F26Sbl5stCG5sTsNCTSxWa1sYZ2hJJZvQFterZeMAgU6NB0thzlQTqZrgSZSgeJLspgcC6raQoihACAgLsmB0uyBC2FyPL8kStYuMCrxYYQdh4TK1a1n6rjxHBKy6nm2F2PR3qMbYrb7DWZIUlSEC0gyzKVhABF2g6qq9LY0Y5ugYAgN4aa+j6diipQEAZihJD3FAuB+nmADaUgSAATIIXJSAAzAoCgWQArNZXLWeZJCyHIAC6rbIVmJD+lA2o0nsUpGYIAAcLkiAooVcqFCiyFycUuaFiieTWxL2iQACqlq+v6JC8MsjI2NiOH-DQvpTAG3r5YypVwH4ck4te7JobsywBmwJAKiZmk+VQX6OKVUpULY9yLDhdLUd5orCriqB5lI+gkH8+7LSQdleT22aUDEuCDXYeYjWN+22HSgrEgAsgQNLxMc3B0v19wnTqoLlJVk0kA6s2oKg-J-N9qAdrWvLxN6qqodE2qTZtWkYGATV5ndu3PW4jQQCaJAAOIXeU1oGYIqXiSQc7zVGjIJkm9Wft+zVsp41hitUVBcoyXA5V4gpQPNdIAIS0S48TU1eJAAD4iyQfM0nRQuvPEmYjbsti4GJtbTXJtjxJcUMAAYXl+wuOOsvjg4g0BUNqwSjQmWZwBStja1NxKoXQAqq07UsCzL15SnAsbxki1Qopr+IUvS-PxDy8QXQAmmOaqao7hy8AQtIkHStgq6rPbq5r6BQ+dta65e4KG74VjgC6-V7Nhsxe9b2F2-EJDqggxwIL4AAkcy2Ps2tA6rieCtxRMKmyoIkH+AFAQGcCoHY162HAqfJ2AYDKblAaG4K4eT4BUDAaB4HWJBeYwUTFj+rwTwJvNddxK4EBJmQuKYAG6BM5DgIIbYnPc5L0vFwQLyc69ZGyWzGqPNwIpToRD1jTEgtxqCpzxBkJWEQuQLBYiAFwvg7LCAONWXqop4BMR9n7L0HtBaAPiEdQc39oZpQyuUOALwSA9EZPYFwNJ0CPzFPNReqd2HSSbJ4AAXj-WsnU6SZD2FAU+pA5EAB5tK6T9Jrew2o-QKIGAMTOpJyFf11PRUEC4oCjW+HSBYOk9I0l8NYv0BkoDuS5H5AKEBfCuMCo49yBCvL6ILIYjW2oeHoBNIFCAMAcH2keAgF4bw5aXBANcW4jI5YnGQNaPxW0-CoKNGEPM2shGcO4RAYcXd7E0m8fsWIXdPEQCqdrLJWkeh5l9gEkhGsilphKQw86bT4zh0jnKTKFh+zlHiECdG2su5wyavsZAMzcnZH2EkGA2o+5sN4FNYetYMoWEuDlQgZBtL+ibGTAMrhgg+mGOTGJ19qrP2xNYN+Zy8odMFP0vYHSEkeFOoQ3ZDpIHj13tPf4c9wTVAQOoT+hAXBPCTNVKMix1jb0oSC-eIEwI7GPlBEgZ8AWOnHki9Ibw9hwBSacaqLxbAwGRf8aeRCTyFVKIBRApwyEBPDgxb+L0p5soYbWLmacCqtxZRSyUw1wBgD0dnTIucdZwINkbNhoIzYW3JWyh2TSfLlHVGuDcW4dwLUEGtRawg-GfNynRblRjLR8qwHSZ6j0PoDBILq-V6pNzblVNstKoCEBNiOl1FM0CTTEV4LwOmmSSQ7N4pSDVDrM47xpVPDFh9sX3hIAMKUi0kLpQdOqW8zpyCALpY0Usv807Jv-HvA+WKIJJmUf2Ico4lTx0nLORcy5Vzrk9Yan1rtayyo1lrM6bsi76xLsqmkAJn7RknvSjFDVrxd2ramutR97yHEtA2puha7w8HNggrmKZbbxD7udR2lquXsR5Xa1lDqnVfhdSQRapr9COwytHSg+VbbSmIuTJFFp8rWAVopCmE8U2LuAuQF2FZPSfxcCcUEUtzbnQypgEgiRsF7BkQmE8ByZ4KROM0FeYAXb3FORvcmlz+raWeOvR5uBnnoYdJ1OIoQGi4RINra9lCvbxGAm8FoVBJrayHtyMAOVCJDpFDnUdBcJ3wNLjeSNSslbHtLHwkgXdm0jjjhOac84lwrg9V6nc+wBYXoHn4oVdJw5ez0WrOVo7tb7I8J-ATWqC58YAZOhAPzLQCtrNxELMbOxmHMKoZg6hNDaB4PwIQohDAyHkAoIo1g7xlGcFAzwilfD+E0KQEIYRIhhEIJoVIOTMglZyGscUhRLCZdKBUKoNR-j1EaMnRSbQkNUAmGYOYERgBxioMOYYoxMgRCULkHE+QUj7Ci9F2LgR4u6CSwYSQqXFDMHMEAA)
    
    
    import { DurableObject } from "cloudflare:workers";
    import * as puppeteer from "@cloudflare/puppeteer";
    
    interface Env {
    	MYBROWSER: Fetcher;
    	BUCKET: R2Bucket;
    	BROWSER: DurableObjectNamespace;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const obj = env.BROWSER.getByName("browser");
    
    		// Send a request to the Durable Object, then await its response
    		const resp = await obj.fetch(request);
    
    		return resp;
    	},
    } satisfies ExportedHandler<Env>;
    
    const KEEP_BROWSER_ALIVE_IN_SECONDS = 60;
    
    export class Browser extends DurableObject<Env> {
    	private browser?: puppeteer.Browser;
    	private keptAliveInSeconds: number = 0;
    	private storage: DurableObjectStorage;
    
    	constructor(state: DurableObjectState, env: Env) {
    		super(state, env);
    		this.storage = state.storage;
    	}
    
    	async fetch(request: Request): Promise<Response> {
    		// Screen resolutions to test out
    		const width: number[] = [1920, 1366, 1536, 360, 414];
    		const height: number[] = [1080, 768, 864, 640, 896];
    
    		// Use the current date and time to create a folder structure for R2
    		const nowDate = new Date();
    		const coeff = 1000 * 60 * 5;
    		const roundedDate = new Date(
    			Math.round(nowDate.getTime() / coeff) * coeff,
    		).toString();
    		const folder = roundedDate.split(" GMT")[0];
    
    		// If there is a browser session open, re-use it
    		if (!this.browser || !this.browser.connected) {
    			console.log(`Browser DO: Starting new instance`);
    			try {
    				this.browser = await puppeteer.launch(this.env.MYBROWSER);
    			} catch (e) {
    				console.log(
    					`Browser DO: Could not start browser instance. Error: ${e}`,
    				);
    			}
    		}
    
    		// Reset keptAlive after each call to the DO
    		this.keptAliveInSeconds = 0;
    
    		// Check if browser exists before opening page
    		if (!this.browser)
    			return new Response("Browser launch failed", { status: 500 });
    
    		const page = await this.browser.newPage();
    
    		// Take screenshots of each screen size
    		for (let i = 0; i < width.length; i++) {
    			await page.setViewport({ width: width[i], height: height[i] });
    			await page.goto("https://workers.cloudflare.com/");
    			const fileName = `screenshot_${width[i]}x${height[i]}`;
    			const sc = await page.screenshot();
    
    			await this.env.BUCKET.put(`${folder}/${fileName}.jpg`, sc);
    		}
    
    		// Close tab when there is no more work to be done on the page
    		await page.close();
    
    		// Reset keptAlive after performing tasks to the DO
    		this.keptAliveInSeconds = 0;
    
    		// Set the first alarm to keep DO alive
    		const currentAlarm = await this.storage.getAlarm();
    		if (currentAlarm == null) {
    			console.log(`Browser DO: setting alarm`);
    			const TEN_SECONDS = 10 * 1000;
    			await this.storage.setAlarm(Date.now() + TEN_SECONDS);
    		}
    
    		return new Response("success");
    	}
    
    	async alarm(): Promise<void> {
    		this.keptAliveInSeconds += 10;
    
    		// Extend browser DO life
    		if (this.keptAliveInSeconds < KEEP_BROWSER_ALIVE_IN_SECONDS) {
    			console.log(
    				`Browser DO: has been kept alive for ${this.keptAliveInSeconds} seconds. Extending lifespan.`,
    			);
    			await this.storage.setAlarm(Date.now() + 10 * 1000);
    			// You can ensure the ws connection is kept alive by requesting something
    			// or just let it close automatically when there is no work to be done
    			// for example, `await this.browser.version()`
    		} else {
    			console.log(
    				`Browser DO: exceeded life of ${KEEP_BROWSER_ALIVE_IN_SECONDS}s.`,
    			);
    			if (this.browser) {
    				console.log(`Closing browser.`);
    				await this.browser.close();
    			}
    		}
    	}
    }

## 6\. Test

Test your Worker locally:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf dev

Wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

Connect to remote Browser Run during local development

By default, local development runs Puppeteer, Playwright, CDP, and `.quickAction()` against local Chrome. To connect to Cloudflare's managed Browser Run service instead, set `dev: { remote: true }` on `bindings.browser()` in `cloudflare.config.ts` (or `"remote": true` on the browser binding in Wrangler configuration). For more information, refer to [remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings).

## 7\. Deploy

Deploy your Worker to the Cloudflare global network:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## Related resources

  * Other [Puppeteer examples](https://developers.cloudflare.com/browser-run/examples/#browser-automation-examples)
  * Get started with [Durable Objects](https://developers.cloudflare.com/durable-objects/get-started/)
  * [Using R2 from Workers](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)



[PreviousBuild a web crawler with Queues and Browser Run ↗︎](https://developers.cloudflare.com/queues/tutorials/web-crawler-with-browser-run/)[NextGenerate OG images for Astro sites](https://developers.cloudflare.com/browser-run/how-to/og-images-astro/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/how-to/browser-run-with-do.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
