---
url: https://developers.cloudflare.com/pages/how-to/add-custom-http-headers/
title: Add custom HTTP headers \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:43.748778+00:00
---

# Add custom HTTP headers · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/how-to/add-custom-http-headers/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /How to
  4. /Add custom HTTP headers



# Add custom HTTP headers

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWriting a Workers functionDeploying a Workers function in the dashboardDeploying a Workers function using the CLI

Note

Cloudflare provides HTTP header customization for Pages projects by adding a `_headers` file to your project. Refer to the [documentation](https://developers.cloudflare.com/pages/configuration/headers/) for more information.

More advanced customization of HTTP headers is available through Cloudflare Workers [serverless functions ↗︎](https://www.cloudflare.com/learning/serverless/what-is-serverless/). You can also use [Pages Functions middleware](https://developers.cloudflare.com/pages/functions/middleware/) or, for new projects, serve assets directly with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/).

If you have not deployed a Worker before, follow the [Workers Get started guide](https://developers.cloudflare.com/workers/get-started/guide/) to set up your environment before returning to this page.

Before continuing, ensure that your Cloudflare Pages project is connected to a [custom domain](https://developers.cloudflare.com/pages/configuration/custom-domains/#add-a-custom-domain).

## Writing a Workers function

Workers functions are written in [JavaScript ↗︎](https://www.cloudflare.com/learning/serverless/serverless-javascript/). When a Worker makes a request to a Cloudflare Pages application, it receives a response. The response a Worker receives is immutable, meaning it cannot be changed. In order to add, delete, or alter headers, clone the response and modify the headers on a new `Response` instance. Return the new response to the browser with your desired header changes. An example of this is shown below:

Setting custom headers with a Workers functionjs
    
    
    export default {
    	async fetch(request) {
    		// This proxies your Pages application under the condition that your Worker script is deployed on the same custom domain as your Pages project
    		const response = await fetch(request);
    
    		// Clone the response so that it is no longer immutable
    		const newResponse = new Response(response.body, response);
    
    		// Add a custom header with a value
    		newResponse.headers.append(
    			"x-workers-hello",
    			"Hello from Cloudflare Workers",
    		);
    
    		// Delete headers
    		newResponse.headers.delete("x-header-to-delete");
    		newResponse.headers.delete("x-header2-to-delete");
    
    		// Adjust the value for an existing header
    		newResponse.headers.set("x-header-to-change", "NewValue");
    
    		return newResponse;
    	},
    };

## Deploying a Workers function in the dashboard

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Create a new Worker and paste your header-modification code (or use one of the [examples from the Workers documentation](https://developers.cloudflare.com/workers/examples/)).

  3. Select **Deploy** , then configure a [route](https://developers.cloudflare.com/workers/configuration/routing/routes/) in your domain's zone settings matching your Pages custom domain.




For example, the [security headers Worker example](https://developers.cloudflare.com/workers/examples/security-headers/) sets common security headers whenever a request hits your URL, such as `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, and `Content-Security-Policy`.

## Deploying a Workers function using the CLI

To deploy a header-modifying Worker with [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/), create a new Worker project:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- custom-headers-worker
    
    
    yarn create cloudflare custom-headers-worker
    
    
    pnpm create cloudflare@latest custom-headers-worker

Replace the contents of `src/index.ts` (or `src/index.js` if you selected JavaScript) with the Worker code from the previous example. In TypeScript, type the handler parameter as `async fetch(request: Request)`.

To operate your Worker alongside your Pages application, deploy it on a route matching your Pages custom domain. Update your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/) with your route and zone details:
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "custom-headers-worker",
    	"main": "src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-04",
    	"workers_dev": false,
    	"routes": [
    		{
    			"pattern": "example.com/*",
    			"zone_name": "example.com"
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "custom-headers-worker"
    main = "src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-04"
    workers_dev = false
    
    [[routes]]
    pattern = "example.com/*"
    zone_name = "example.com"

Once you have configured your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/), run `npx wrangler deploy` in your terminal to deploy your Worker:
    
    
    npx wrangler deploy

After you have deployed your Worker, your desired HTTP header adjustments will take effect. While the Worker is deployed, you should continue to see the content from your Pages application as normal.

[PreviousAdd a custom domain to a branch](https://developers.cloudflare.com/pages/how-to/custom-branch-aliases/)[NextDeploy a static WordPress site](https://developers.cloudflare.com/pages/how-to/deploy-a-wordpress-site/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/how-to/add-custom-http-headers.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
