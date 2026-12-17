---
url: https://developers.cloudflare.com/secrets-store/integrations/workers/
title: Workers integration \u00b7 Cloudflare Secrets Store docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:53.216634+00:00
---

# Workers integration · Cloudflare Secrets Store docs

> Source: https://developers.cloudflare.com/secrets-store/integrations/workers/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Secrets Store](https://developers.cloudflare.com/secrets-store/)
  3. /Integrations
  4. /Workers



# Workers integration

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you begin1\. Set up account secrets in Secrets Store2\. Bind an account secret to your Worker Via CLI Via Dashboard3\. Access the secret on the env object Call get() on the binding variable

[Cloudflare Secrets Store](https://developers.cloudflare.com/secrets-store/) is a secure, centralized location in which account-level secrets are stored and managed. The secrets are securely encrypted and stored across all Cloudflare data centers.

Consider the steps below to learn how to use values from your account secrets store with [Cloudflare Workers](https://developers.cloudflare.com/workers/).

Note

This is different from Workers [Variables and Secrets](https://developers.cloudflare.com/workers/configuration/secrets/), where you define and manage your secrets on a per-Worker level. If your Worker calls AWS, Google Cloud, Anthropic, OpenAI, or any other OpenID Connect (OIDC) workload identity provider, consider [Federated credentials (OIDC)](https://developers.cloudflare.com/workers/configuration/federated-credentials/) to authenticate without storing static secrets at all.

## Before you begin

  * If using the Dashboard, make sure you already have a Workers application. Refer to the [Workers get started](https://developers.cloudflare.com/workers/get-started/dashboard/) for guidance.

  * You should also have a store created under the **Secrets Store** tab on the Dashboard. The first store in your account is created automatically when a user with [Super Administrator or Secrets Store Admin role](https://developers.cloudflare.com/secrets-store/access-control/) interacts with it.




The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Sign in with `cf auth login` and run `cf secrets-store stores list` to check whether a store exists and get your `<STORE_ID>`. `cf` does not yet include a command to create a store. Open the [Secrets Store page ↗︎](https://dash.cloudflare.com/?to=/:account/secrets-store) in the dashboard to create your account's default store automatically, or create one with the [Secrets Store REST API](https://developers.cloudflare.com/api/resources/secrets_store/) or Wrangler.

Wrangler

If no store exists in your account yet and you have the necessary permissions, you can use the [Wrangler command](https://developers.cloudflare.com/secrets-store/cli-commands/#secrets-store-store) `secrets-store store create <name> --remote` to create your first store.

Local development mode

This guide assumes you are working in production. You cannot access production secrets (created on the dashboard, via API, or remotely via CLI) from local development. To use Secrets Store locally, use `secrets-store secret` [Wrangler commands](https://developers.cloudflare.com/secrets-store/cli-commands/#secrets-store-secret) without the `--remote` flag (`cf secrets-store` does not yet support `--local`).

## 1\. Set up account secrets in Secrets Store

Follow the steps below to create secrets. You must have a [Super Administrator or a Secrets Store Admin role](https://developers.cloudflare.com/secrets-store/access-control/) within your Cloudflare account.

Note

You may also add account secrets directly from the Workers settings on the dashboard. You can skip to step 2 to do that.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Use the [`cf secrets-store secrets create`](https://developers.cloudflare.com/secrets-store/cli-commands/#cf-secrets-store-secrets-create) command.

Find your store ID from the [Secrets Store tab ↗︎](https://dash.cloudflare.com/?to=/:account/secrets-store/) on the dashboard or run `cf secrets-store stores list`. A secret name cannot contain spaces.

Pass a JSON array containing your secret's `name`, `value`, and `"scopes": ["workers"]` via `--body` using a temporary file so the value does not appear in shell history (refer to [CLI commands](https://developers.cloudflare.com/secrets-store/cli-commands/#cf-secrets-store-secrets-create) for the full `secrets.json` format and cleanup steps):
    
    
    cf secrets-store secrets create <STORE_ID> --body "$(cat secrets.json)"

Wrangler

Use the [Wrangler command](https://developers.cloudflare.com/secrets-store/cli-commands/#secrets-store-secret) `secrets-store secret create`.

To use the following example, replace the store ID and secret name by your actual data. You can find and copy the store ID from the [Secrets Store tab ↗︎](https://dash.cloudflare.com/?to=/:account/secrets-store/) on the dashboard or use `wrangler secrets-store store list`.

Note that a secret name cannot contain spaces.

npmyarnpnpm
    
    
    npx wrangler secrets-store secret create <STORE_ID> --name MY_SECRET_NAME --scopes workers --remote
    
    
    yarn wrangler secrets-store secret create <STORE_ID> --name MY_SECRET_NAME --scopes workers --remote
    
    
    pnpm wrangler secrets-store secret create <STORE_ID> --name MY_SECRET_NAME --scopes workers --remote
    
    
    ✓ Enter a secret value: › ***
    
    🔐 Creating secret... (Name: MY_SECRET_NAME, Value: REDACTED, Scopes: workers, Comment: undefined)
    ✓ Select an account: › My account
    ✅ Created secret! (ID: 13bc7498c6374a4e9d13be091c3c65f1)

  1. In the Cloudflare dashboard, go to the **Secrets Store** page.

[ Go to **Secrets Store** ↗ ](https://dash.cloudflare.com/?to=/:account/secrets-store)
  2. Select **Create secret**.

  3. Fill in the required fields, choosing _Workers_ as the **Permission scope**. Once the secret is saved, the secret value will no longer be available for viewing.

  4. (Optional) Select **Add additional secret** to create more than one secret at a time.

  5. Select **Save** to confirm.




You can find and copy the store ID from the [Secrets Store tab ↗︎](https://dash.cloudflare.com/?to=/:account/secrets-store/) on the dashboard or use the [CLI commands](https://developers.cloudflare.com/secrets-store/cli-commands/). Also, make sure your secret `name` does not contain spaces.

Refer to [Secrets Store API](https://developers.cloudflare.com/api/resources/secrets_store/) for the full API documentation.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Secrets Store Write`

Create a secretbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores/$STORE_ID/secrets" \
    	--request POST \
    	--header "X-Auth-Email: $CLOUDFLARE_EMAIL" \
    	--header "X-Auth-Key: $CLOUDFLARE_API_KEY" \
    	--json '[
    		{
    				"name": "<MY_SECRET_NAME>",
    				"value": "<SECRET_VALUE>",
    				"scopes": [
    						"workers"
    				],
    				"comment": ""
    		},
    		{
    				"name": "<MY_SECRET_NAME_2>",
    				"value": "<SECRET_VALUE>",
    				"scopes": [
    						"workers"
    				],
    				"comment": ""
    		}
    	]'

Refer to [manage account secrets](https://developers.cloudflare.com/secrets-store/manage-secrets/) for further options.

## 2\. Bind an account secret to your Worker

[Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Worker to interact with resources on your Cloudflare account.

To bind an account secret to your Worker, you must have one of the following [roles within your Cloudflare account](https://developers.cloudflare.com/secrets-store/access-control/):

  * Super Administrator
  * Secrets Store Deployer



### Via CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Add a `bindings.secretsStoreSecret()` binding under `worker.env` in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/):

  * The key under `worker.env` (for example, `MY_SECRET`) sets the property name on the `env` object in your Worker (used in step 3).
  * `storeId`: Secrets Store ID where your account secret was created.
  * `secretName`: Name of the secret defined when your account secret was created.



Wrangler

Add a Secrets Store binding to your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/):

  * `binding`: a descriptive name for your binding. This will be used in the Workers application when [accessing your secret on the `env` object](https://developers.cloudflare.com/secrets-store/integrations/workers/#3-access-the-secret-on-the-env-object).
  * `store_id`: the corresponding Secrets Store ID where your account secret was created.
  * `secret_name`: the unique secret name, defined when your account secret was created.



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
      	compatibilityDate: "2026-12-16",
      	env: {
      		MY_SECRET: bindings.secretsStoreSecret({
      			storeId: "<STORE_ID>",
      			secretName: "<MY_SECRET_NAME>",
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"name": "my-worker",
    	"main": "./src/index.ts",
    	// Set this to today's date
    	"compatibility_date": "2026-12-16",
    	"upload_source_maps": true,
    	"secrets_store_secrets": [
    		{
    			"binding": "MY_SECRET",
    			"store_id": "<STORE_ID>",
    			"secret_name": "<MY_SECRET_NAME>"
    		}
    	]
    }
    
    
    name = "my-worker"
    main = "./src/index.ts"
    # Set this to today's date
    compatibility_date = "2026-12-16"
    upload_source_maps = true
    
    [[secrets_store_secrets]]
    binding = "MY_SECRET"
    store_id = "<STORE_ID>"
    secret_name = "<MY_SECRET_NAME>"

### Via Dashboard

  1. In the Cloudflare dashboard, go to **Workers & Pages**.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select a Workers application.

  3. Go to **Settings** > **Bindings** and select **Add**.

  4. On the **Add a resource binding** side panel, choose **Secrets Store**.

  5. Fill in the required fields:

     * **Variable name** : a name for the binding. This will be used for your Worker to access the secret (step 3 below).
     * **Secret name** : select from the list of available account secrets created in step 1.
     * (Optional - Admins only) If the secret you need does not exist yet, select **Create secret**. This will add an account level secret in the same way as if you had [created it on the Secrets Store](https://developers.cloudflare.com/secrets-store/manage-secrets/).
  6. Select **Deploy** to deploy your binding. When deploying, there are two options:

     * **Deploy:** Immediately deploy the binding to 100% of your audience.
     * **Save version:** Save a version of the binding which you can deploy in the future.



## 3\. Access the secret on the `env` object

[Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) are located on the `env` object. To access the secret you first need an asynchronous call.

### Call `get()` on the binding variable

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const apiKey = await env.MY_SECRET.get();
    
    		const response = await fetch("https://api.example.com/data", {
    			headers: { Authorization: `Bearer ${apiKey}` },
    		});
    
    		if (!response.ok) {
    			return new Response("Failed to fetch data", {
    				status: response.status,
    			});
    		}
    
    		const data = await response.json();
    		return new Response(JSON.stringify(data), {
    			headers: { "Content-Type": "application/json" },
    		});
    	},
    };

src/index.tsts
    
    
    interface Env {
    	MY_SECRET: SecretsStoreSecret;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const apiKey = await env.MY_SECRET.get();
    
    		const response = await fetch("https://api.example.com/data", {
    			headers: { Authorization: `Bearer ${apiKey}` },
    		});
    
    		if (!response.ok) {
    			return new Response("Failed to fetch data", {
    				status: response.status,
    			});
    		}
    
    		const data = await response.json();
    		return new Response(JSON.stringify(data), {
    			headers: { "Content-Type": "application/json" },
    		});
    	},
    } satisfies ExportedHandler<Env>;

Deploy your Worker to use the production secret:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

[PreviousHow to](https://developers.cloudflare.com/secrets-store/manage-secrets/how-to/)[NextAI Gateway ↗︎](https://developers.cloudflare.com/ai-gateway/configuration/bring-your-own-keys/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/secrets-store/integrations/workers.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
