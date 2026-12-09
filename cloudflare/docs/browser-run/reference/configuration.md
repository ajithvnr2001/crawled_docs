---
url: https://developers.cloudflare.com/browser-run/reference/configuration/
title: Configuration \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:11.846032+00:00
---

# Configuration · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/reference/configuration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /Reference
  4. /Configuration



# Configuration

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstallBindingsLocal development Remote mode Headful mode (experimental)

Use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) or [Wrangler](https://developers.cloudflare.com/workers/wrangler/) to configure, test locally, and deploy projects that use the Workers Browser Run API.

## Install

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To install `cf`, refer to [Get started with cf](https://developers.cloudflare.com/cf/get-started/).

Wrangler

To install Wrangler, refer to [Install and update Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

## Bindings

[Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Workers to interact with resources on the Cloudflare developer platform. A browser binding provides your Worker with an authenticated endpoint to interact with a dedicated Chromium browser instance.

To deploy a Browser Run Worker, declare a [browser binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/) in your Worker configuration file.

Note

For compatibility dates of `2026-08-04` or later, Workers enables both `nodejs_compat` and `nodejs_compat_v2` by default. These flags are not used for these compatibility dates. Existing projects do not need to remove them when updating their compatibility date. For earlier dates, add `nodejs_compat` to your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/) to opt in. For instructions to turn off Node.js compatibility, refer to the [Node.js compatibility flag](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#nodejs-compatibility-flag).

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "browser-rendering",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	compatibilityFlags: ["nodejs_compat"],
      	workersDev: true,
      	env: {
      		MYBROWSER: bindings.browser(),
      	},
      },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	// Top-level configuration
    	"name": "browser-rendering",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"upload_source_maps": true,
    	"workers_dev": true,
    	"compatibility_flags": ["nodejs_compat"],
    	"browser": {
    		"binding": "MYBROWSER",
    	},
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "browser-rendering"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-09"
    upload_source_maps = true
    workers_dev = true
    compatibility_flags = [ "nodejs_compat" ]
    
    [browser]
    binding = "MYBROWSER"

After the binding is declared, access the DevTools endpoint using `env.MYBROWSER` in your Worker code:
    
    
    const browser = await puppeteer.launch(env.MYBROWSER);

Browser bindings also provide typed methods for [session management, outbound Worker routing, and DevTools operations](https://developers.cloudflare.com/browser-run/reference/browser-binding-api/).

Quick Actions compatibility

The browser binding's `.quickAction()` method requires a compatibility date of `2026-03-24` or later (`compatibilityDate` in `cloudflare.config.ts`, or `compatibility_date` in Wrangler configuration).

## Local development

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To test a Worker locally, run `cf dev`. Local development runs Puppeteer, Playwright, CDP, and `.quickAction()` calls against Chrome on your machine.

Wrangler

To test a Worker locally, run `npx wrangler dev`. Wrangler runs Puppeteer, Playwright, CDP, and `.quickAction()` calls against Chrome on your machine.

### Remote mode

[Workers AI](https://developers.cloudflare.com/workers-ai/) is not available locally, so the `json` Quick Action returns placeholder data shaped like `response_format.json_schema`. The [Kitesurf](https://developers.cloudflare.com/browser-run/kitesurf/) browser is not available locally either. To get real `json` results or use Kitesurf during local development, connect the browser binding to Cloudflare's managed Browser Run service:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "browser-rendering",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-09",
      	env: {
      		MYBROWSER: bindings.browser({ dev: { remote: true } }),
      	},
      },
    });

Wrangler
    
    
    {
    	"name": "browser-rendering",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"browser": {
    		"binding": "MYBROWSER",
    		"remote": true
    	}
    }
    
    
    name = "browser-rendering"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-09"
    
    [browser]
    binding = "MYBROWSER"
    remote = true

For details, refer to [Test Quick Actions locally](https://developers.cloudflare.com/browser-run/quick-actions/#test-quick-actions-locally).

### Headful mode (experimental)

By default, local development runs Chrome in headless mode. To launch Chrome in visible (headful) mode for debugging, set the `X_BROWSER_HEADFUL` environment variable:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    X_BROWSER_HEADFUL=true cf dev

Wrangler
    
    
    X_BROWSER_HEADFUL=true npx wrangler dev

This opens a browser window on screen so you can watch navigations, interactions, and rendering in real time. Headful mode is for local development only and does not affect deployed Workers. This feature is experimental and may change without notice.

Note

When using [`@cloudflare/playwright`](https://developers.cloudflare.com/browser-run/playwright/), two Chrome windows may appear. This is expected behavior due to how Playwright handles browser contexts via CDP.

[PreviousBrowser close reasons](https://developers.cloudflare.com/browser-run/reference/browser-close-reasons/)[NextCLI commands](https://developers.cloudflare.com/browser-run/reference/cli-commands/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/reference/configuration.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
