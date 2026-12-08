---
url: https://developers.cloudflare.com/flagship/get-started/
title: Get started \u00b7 Cloudflare Flagship docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:44.405588+00:00
---

# Get started · Cloudflare Flagship docs

> Source: https://developers.cloudflare.com/flagship/get-started/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Flagship](https://developers.cloudflare.com/flagship/)
  3. /Get started



# Get started

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCreate an app and a flagAdd the Flagship binding to your WorkerEvaluate the flag in your WorkerTest locallyDeploy and test(Optional) Use the OpenFeature SDKNext steps

In this guide, you will create a feature flag in Flagship and evaluate it inside a Cloudflare Worker.

## Create an app and a flag

In this example, you will create a boolean flag called `new-checkout` that controls whether users see a new checkout experience.

  1. Log in to the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) and select your account.
  2. Go to **Compute** > **Flagship**.
  3. Select **Create app**. Give the app a name that matches your project or service (for example, `checkout-service`).
  4. Inside the app, select **Create flag**.
  5. Create a boolean flag with the key `new-checkout`. Optionally, add [targeting rules](https://developers.cloudflare.com/flagship/targeting/) to control who sees the flag.
  6. Turn on the flag and select **Save**.



## Add the Flagship binding to your Worker

Add the Flagship binding in your Worker configuration file so your Worker can evaluate flags through a binding.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	entrypoint,
    	env: {
    		FLAGS: bindings.flagship({
    			id: "<APP_ID>",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
    	"flagship": [
    		{
    			"binding": "FLAGS",
    			"app_id": "<APP_ID>",
    		},
    	],
    }
    
    
    [[flagship]]
    binding = "FLAGS"
    app_id = "<APP_ID>"

Replace `<APP_ID>` with the app ID shown in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/flagship). In this example, the binding is available as `env.FLAGS` in your Worker code.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

The key under `worker.env` sets the variable name used on `env`. If you have not created an app yet, you can omit `id` to let `cf deploy` automatically provision a new Flagship app on deployment.

Wrangler

The `binding` field sets the variable name used on `env`.

After updating your configuration, generate TypeScript types for the binding:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf workers types

Wrangler

npmyarnpnpm
    
    
    npx wrangler types
    
    
    yarn wrangler types
    
    
    pnpm wrangler types

## Evaluate the flag in your Worker

Use the `env.FLAGS` binding to evaluate the flag. The binding provides type-safe methods that return the flag value and fall back to the default you provide if evaluation fails.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const url = new URL(request.url);
    		const userId = url.searchParams.get("userId") ?? "anonymous";
    
    		const showNewCheckout = await env.FLAGS.getBooleanValue(
    			"new-checkout",
    			false,
    			{ userId },
    		);
    
    		if (showNewCheckout) {
    			return new Response("Welcome to the new checkout experience!");
    		}
    
    		return new Response("Standard checkout.");
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const url = new URL(request.url);
    		const userId = url.searchParams.get("userId") ?? "anonymous";
    
    		const showNewCheckout = await env.FLAGS.getBooleanValue(
    			"new-checkout",
    			false,
    			{ userId },
    		);
    
    		if (showNewCheckout) {
    			return new Response("Welcome to the new checkout experience!");
    		}
    
    		return new Response("Standard checkout.");
    	},
    };

The third argument to `getBooleanValue` is the [evaluation context](https://developers.cloudflare.com/flagship/concepts/#evaluation-context). Flagship uses the context attributes to match targeting rules. In this example, the `userId` attribute is passed so that percentage rollouts and user-specific targeting work correctly.

## Test locally

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

`cf dev` evaluates Flagship bindings against a local flag store in `.cloudflare/state`. The store starts empty, so evaluations return the default value you pass in code until you add flags locally.

Create the flag in the local store, then start a local development session:
    
    
    cf flagship apps flags create <APP_ID> \
    	--key new-checkout \
    	--variations '{"on":true,"off":false}' \
    	--default-variation on \
    	--enabled true \
    	--rules '[]' \
    	--local
    
    cf dev

`cf dev` starts a local server and prints the local URL in your terminal.

To copy existing flags from your remote app into `.cloudflare/state` instead, run `npx wrangler flagship flags pull <APP_ID> --persist-to .cloudflare/state` before starting `cf dev` (`cf` does not currently have a `pull` command).

Wrangler

Copy the flag into the local store, then start a local session:
    
    
    npx wrangler flagship flags pull <APP_ID>
    npx wrangler dev

To use the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/) instead, start your Vite dev server. If your dev server stores local state in `.cloudflare/state`, add `--persist-to .cloudflare/state` to the `pull` command.

Without `pull`, the local store is empty, so evaluations return the default value you pass in code.

For other ways to manage local flags, or to evaluate against your remote app instead, refer to [Local development](https://developers.cloudflare.com/flagship/configuration/#local-development).

## Deploy and test

Deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Test flag evaluation by sending a request:
    
    
    curl "https://<YOUR_WORKER>.<YOUR_SUBDOMAIN>.workers.dev/?userId=user-42"

Change the flag value or targeting rules in the dashboard and observe the updated response. Flag changes propagate globally within seconds.

## (Optional) Use the OpenFeature SDK

If you prefer the [OpenFeature ↗︎](https://openfeature.dev/) standard interface, or if you are running outside of a Cloudflare Worker, you can use the [`@cloudflare/flagship` ↗︎](https://www.npmjs.com/package/@cloudflare/flagship) SDK instead of the binding.

Install the SDK:

npmyarnpnpmbun
    
    
    npm i @cloudflare/flagship @openfeature/server-sdk
    
    
    yarn add @cloudflare/flagship @openfeature/server-sdk
    
    
    pnpm add @cloudflare/flagship @openfeature/server-sdk
    
    
    bun add @cloudflare/flagship @openfeature/server-sdk

Evaluate flags using the OpenFeature client:

Pass the Flagship binding directly to the provider. This avoids additional HTTP overhead and is the recommended approach inside a Worker. The binding handles authentication automatically.
    
    
    import { OpenFeature } from "@openfeature/server-sdk";
    import { FlagshipServerProvider } from "@cloudflare/flagship/server";
    
    export default {
    	async fetch(request, env) {
    		await OpenFeature.setProviderAndWait(
    			new FlagshipServerProvider({ binding: env.FLAGS }),
    		);
    
    		const client = OpenFeature.getClient();
    
    		const showNewCheckout = await client.getBooleanValue(
    			"new-checkout",
    			false,
    			{ targetingKey: "user-42" },
    		);
    
    		return new Response(
    			showNewCheckout ? "New checkout!" : "Standard checkout.",
    		);
    	},
    };
    
    
    import { OpenFeature } from "@openfeature/server-sdk";
    import { FlagshipServerProvider } from "@cloudflare/flagship/server";
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		await OpenFeature.setProviderAndWait(
    			new FlagshipServerProvider({ binding: env.FLAGS }),
    		);
    
    		const client = OpenFeature.getClient();
    
    		const showNewCheckout = await client.getBooleanValue(
    			"new-checkout",
    			false,
    			{ targetingKey: "user-42" },
    		);
    
    		return new Response(
    			showNewCheckout ? "New checkout!" : "Standard checkout.",
    		);
    	},
    };

Use an app ID, account ID, and an API token when running outside of a Worker (for example, in Node.js). Generate an [API token](https://developers.cloudflare.com/flagship/api-tokens/) from your Cloudflare account with Flagship Evaluate or Flagship App Evaluate permission.
    
    
    import { OpenFeature } from "@openfeature/server-sdk";
    import { FlagshipServerProvider } from "@cloudflare/flagship/server";
    
    await OpenFeature.setProviderAndWait(
    	new FlagshipServerProvider({
    		appId: "<APP_ID>",
    		accountId: "<ACCOUNT_ID>",
    		authToken: "<API_TOKEN>",
    	}),
    );
    
    const client = OpenFeature.getClient();
    
    const showNewCheckout = await client.getBooleanValue("new-checkout", false, {
    	targetingKey: "user-42",
    });
    
    
    import { OpenFeature } from "@openfeature/server-sdk";
    import { FlagshipServerProvider } from "@cloudflare/flagship/server";
    
    await OpenFeature.setProviderAndWait(
    	new FlagshipServerProvider({
    		appId: "<APP_ID>",
    		accountId: "<ACCOUNT_ID>",
    		authToken: "<API_TOKEN>",
    	}),
    );
    
    const client = OpenFeature.getClient();
    
    const showNewCheckout = await client.getBooleanValue("new-checkout", false, {
    	targetingKey: "user-42",
    });

Refer to the [SDK documentation](https://developers.cloudflare.com/flagship/sdk/) for detailed setup instructions.

## Next steps

  * Manage flags from the command line with the [CLI commands reference](https://developers.cloudflare.com/flagship/reference/cli-commands/).
  * Test against a [local flag store](https://developers.cloudflare.com/flagship/configuration/#local-development) with Wrangler, the Vite plugin, or `cf dev`.
  * Learn about [targeting rules](https://developers.cloudflare.com/flagship/targeting/) to serve different values based on user attributes.
  * Explore the full [binding API reference](https://developers.cloudflare.com/flagship/binding/) for all evaluation methods.
  * Read about [percentage rollouts](https://developers.cloudflare.com/flagship/targeting/percentage-rollouts/) for gradual feature releases.
  * Create an [API token](https://developers.cloudflare.com/flagship/api-tokens/) to evaluate flags from a server-side environment.
  * Refer to the [Flagship API reference](https://developers.cloudflare.com/flagship/reference/api-reference/) to manage Flagship programmatically.



[PreviousOverview](https://developers.cloudflare.com/flagship/)[NextConcepts](https://developers.cloudflare.com/flagship/concepts/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/flagship/get-started.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
