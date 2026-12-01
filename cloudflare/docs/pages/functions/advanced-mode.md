---
url: https://developers.cloudflare.com/pages/functions/advanced-mode/
title: Advanced mode \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:48.422833+00:00
---

# Advanced mode · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/advanced-mode/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Advanced mode



# Advanced mode

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up a FunctionUse an existing Worker with static assetsDeploy your Function

Advanced mode allows you to develop your Pages Functions with a `_worker.js` file rather than the `/functions` directory.

In some cases, Pages Functions' built-in file path based routing and middleware system is not desirable for existing applications. You may have a Worker that is complex and difficult to splice up into Pages' file-based routing system. For these cases, Pages offers the ability to define a `_worker.js` file in the output directory of your Pages project.

When using a `_worker.js` file, the entire `/functions` directory is ignored, including its routing and middleware characteristics. Instead, the `_worker.js` file is deployed and must be written using the [Module Worker syntax](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/). If you have never used Module syntax, refer to the [JavaScript modules blog post ↗︎](https://blog.cloudflare.com/workers-javascript-modules/) to learn more. Using Module syntax enables JavaScript frameworks to generate a Worker as part of the Pages output directory contents.

## Set up a Function

In advanced mode, your Function will assume full control of all incoming HTTP requests to your domain. Your Function is required to make or forward requests to your project's static assets. Failure to do so will result in broken or unwanted behavior. Your Function must be written in Module syntax.

After making a `_worker.js` file in your output directory, add the following code snippet:
    
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		if (url.pathname.startsWith("/api/")) {
    			// TODO: Add your custom /api/* logic here.
    			return new Response("Ok");
    		}
    		// Otherwise, serve the static assets.
    		// Without this, the Worker will error and no assets will be served.
    		return env.ASSETS.fetch(request);
    	},
    };
    
    
    // Note: You would need to compile your TS into JS and output it as a `_worker.js` file. We do not read `_worker.ts`
    
    interface Env {
    	ASSETS: Fetcher;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const url = new URL(request.url);
    		if (url.pathname.startsWith("/api/")) {
    			// TODO: Add your custom /api/* logic here.
    			return new Response("Ok");
    		}
    		// Otherwise, serve the static assets.
    		// Without this, the Worker will error and no assets will be served.
    		return env.ASSETS.fetch(request);
    	},
    } satisfies ExportedHandler<Env>;

In the above code, you have configured your Function to return a response under all requests headed for `/api/`. Otherwise, your Function will fallback to returning static assets.

  * The `env.ASSETS.fetch()` function will allow you to return assets on a given request.
  * `env` is the object that contains your environment variables and bindings.
  * `ASSETS` is a default Function binding that allows communication between your Function and Pages' asset serving resource.
  * `fetch()` calls to Pages' asset-serving resource and serves the requested asset.



## Use an existing Worker with static assets

If you already have a Worker and want to serve static assets alongside it, add [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/binding/) directly to your Worker instead of moving it to Pages. To move an existing Pages project to Workers, refer to [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/).

Unlike Pages, Workers do not provide a default `ASSETS` binding. To call `env.ASSETS.fetch(request)` from your Worker, configure the binding in your Wrangler configuration file. Without it, `env.ASSETS` is `undefined` and requests that reach your Worker return a `500` error.
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "my-worker",
    	"main": "./src/index.js",
    	// Set this to today's date
    	"compatibility_date": "2026-12-01",
    	"assets": {
    		"directory": "./public/",
    		"binding": "ASSETS",
    	},
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "my-worker"
    main = "./src/index.js"
    # Set this to today's date
    compatibility_date = "2026-12-01"
    
    [assets]
    directory = "./public/"
    binding = "ASSETS"

A Pages `_worker.js` runs on every request. By default, a Worker serves a matching static asset without running your Worker code. If your code must run before static assets are served, such as middleware or authentication, set [`run_worker_first`](https://developers.cloudflare.com/workers/static-assets/binding/#run_worker_first) to `true`, or to an array of route patterns such as `["/admin/*"]`.

If you need to run a `_worker.js` script inside an existing Pages project, place your Module Worker script in `_worker.js` inside your output directory and forward asset requests with:
    
    
    return env.ASSETS.fetch(request);

## Deploy your Function

After you have set up your Function in `_worker.js`, make sure your `_worker.js` file is placed in your Pages' project output directory. Deploy your project through your Git integration for advanced mode to take effect.

[PreviousTypeScript](https://developers.cloudflare.com/pages/functions/typescript/)[NextOverview](https://developers.cloudflare.com/pages/functions/plugins/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/advanced-mode.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
