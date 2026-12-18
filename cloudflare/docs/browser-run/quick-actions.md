---
url: https://developers.cloudflare.com/browser-run/quick-actions/
title: Quick Actions \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:57.183769+00:00
---

# Quick Actions · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/quick-actions/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Quick Actions



# Quick Actions

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you begin REST API Workers binding Test Quick Actions locally

Quick Actions provide simple interfaces for common browser tasks like capturing screenshots, extracting HTML content, generating PDFs, and more. You can use Quick Actions in three ways:

  * **REST API** : HTTP endpoints for one-off requests or external integration.
  * **Workers Bindings** : Call Quick Actions directly from a [Cloudflare Worker](https://developers.cloudflare.com/workers/) using `env.BROWSER.quickAction()`.
  * **Cloudflare CLI (`cf`)**: Run Quick Actions from your terminal with [`cf browser-run quick-action`](https://developers.cloudflare.com/browser-run/reference/cli-commands/#browser-run-quick-action).



The following are the available options:

  * [/content - Fetch HTML](https://developers.cloudflare.com/browser-run/quick-actions/content-endpoint/)
  * [/screenshot - Capture screenshot](https://developers.cloudflare.com/browser-run/quick-actions/screenshot-endpoint/)
  * [/pdf - Render PDF](https://developers.cloudflare.com/browser-run/quick-actions/pdf-endpoint/)
  * [/markdown - Extract Markdown from a webpage](https://developers.cloudflare.com/browser-run/quick-actions/markdown-endpoint/)
  * [/snapshot - Capture multiple page formats](https://developers.cloudflare.com/browser-run/quick-actions/snapshot/)
  * [/accessibilityTree - Capture accessibility tree](https://developers.cloudflare.com/browser-run/quick-actions/accessibility-tree-endpoint/)
  * [/scrape - Scrape HTML elements](https://developers.cloudflare.com/browser-run/quick-actions/scrape-endpoint/)
  * [/json - Capture structured data using AI](https://developers.cloudflare.com/browser-run/quick-actions/json-endpoint/)
  * [/links - Retrieve links from a webpage](https://developers.cloudflare.com/browser-run/quick-actions/links-endpoint/)
  * [/crawl - Crawl web content](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/)
  * [Reference](https://developers.cloudflare.com/api/browser-run/)



[`/crawl`](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/) is available via the REST API and [`cf browser-run crawl`](https://developers.cloudflare.com/browser-run/reference/cli-commands/#browser-run-crawl), not the Workers browser binding.

Use Quick Actions when you need a fast, simple way to perform common browser tasks such as capturing screenshots, extracting HTML, or generating PDFs without writing complex scripts. For more advanced automation, custom workflows, or persistent browser sessions, use [Puppeteer](https://developers.cloudflare.com/browser-run/puppeteer/), [Playwright](https://developers.cloudflare.com/browser-run/playwright/), or [CDP](https://developers.cloudflare.com/browser-run/cdp/).

## Before you begin

### REST API

To use Quick Actions via the REST API, [create a custom API Token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with the following permissions:

  * `Browser Run - Edit`



Browser Rendering names and paths

Browser Run was previously called Browser Rendering. The rename did not change permissions or endpoints:

  * `Browser Run - Edit` is the same permission as `Browser Rendering - Edit`. The [API reference](https://developers.cloudflare.com/api/resources/browser_rendering/) lists it as `Browser Rendering Write`. Existing tokens with the old name keep working.
  * Both `/accounts/{account_id}/browser-run/` and `/accounts/{account_id}/browser-rendering/` accept requests. Use `/browser-run/` for new code. The API reference still shows `/browser-rendering/`.



### Workers binding

To use Quick Actions from a [Worker](https://developers.cloudflare.com/workers/), configure a [browser binding](https://developers.cloudflare.com/browser-run/reference/configuration/#bindings) in your Worker configuration. No API token is needed when using the Workers binding.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "my-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-18",
      	env: {
      		BROWSER: bindings.browser(),
      	},
      },
    });

Wrangler
    
    
    {
    	"name": "my-worker",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-18",
    	"browser": {
    		"binding": "BROWSER"
    	}
    }
    
    
    name = "my-worker"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-18"
    
    [browser]
    binding = "BROWSER"

Caution

The `.quickAction()` method requires a compatibility date of `2026-03-24` or later (`compatibilityDate` in `cloudflare.config.ts`, or `compatibility_date` in Wrangler configuration).

### Test Quick Actions locally

During local development (`cf dev` or `npx wrangler dev`), `.quickAction()` uses a Chrome instance on your machine. It returns the same responses and errors as Browser Run, with two exceptions:

  * The `json` action returns placeholder data, because [Workers AI](https://developers.cloudflare.com/workers-ai/) is not available locally. If a field in `response_format.json_schema` sets `const`, `enum`, or `default`, it gets that value, or the first `enum` entry. Other fields get an empty value, such as `""`, `0`, `false`, or `[]`. The development server also logs a warning.
  * The [Kitesurf](https://developers.cloudflare.com/browser-run/kitesurf/) browser is not available. If you pass `browser: "kitesurf"`, `.quickAction()` throws an error.



To get real `json` results or use Kitesurf during local development, connect the browser binding to Cloudflare's managed Browser Run service:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "my-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-18",
      	env: {
      		BROWSER: bindings.browser({ dev: { remote: true } }),
      	},
      },
    });

Wrangler
    
    
    {
    	"name": "my-worker",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-18",
    	"browser": {
    		"binding": "BROWSER",
    		"remote": true
    	}
    }
    
    
    name = "my-worker"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-18"
    
    [browser]
    binding = "BROWSER"
    remote = true

Note

You can monitor Browser Run (formerly Browser Rendering) usage in two ways:

  * In the Cloudflare dashboard, go to the **Browser Run** page to view aggregate metrics, including total Quick Actions requests and total browser hours used. [ Go to **Browser Run** ↗ ](https://dash.cloudflare.com/?to=/:account/workers/browser-run)
  * `X-Browser-Ms-Used` header: Returned in every Quick Actions response, reporting browser time used for that request (in milliseconds).



[PreviousGet started](https://developers.cloudflare.com/browser-run/get-started/)[Next/content - Fetch HTML](https://developers.cloudflare.com/browser-run/quick-actions/content-endpoint/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/quick-actions/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
