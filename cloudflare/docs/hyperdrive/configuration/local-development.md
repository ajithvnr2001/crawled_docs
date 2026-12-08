---
url: https://developers.cloudflare.com/hyperdrive/configuration/local-development/
title: Local development \u00b7 Cloudflare Hyperdrive docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:47.526902+00:00
---

# Local development · Cloudflare Hyperdrive docs

> Source: https://developers.cloudflare.com/hyperdrive/configuration/local-development/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
  3. /Configuration
  4. /Local development



# Local development

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConnect directly during local development Configure with environment variable Configure in your Worker configuration fileUse a remote bindingRemote developmentRelated resources

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

You can use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/projects/#start-development) to develop and test Workers that use Hyperdrive:

  * **`cf dev` with `dev.connectionString`** (or `CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_<BINDING_NAME>`): Runs your Worker locally (by default at `http://localhost:5173`) and connects directly to a database without Hyperdrive.
  * **`cf dev` with `dev: { remote: true }`**: Runs your Worker locally and connects through your deployed Hyperdrive configuration.



Wrangler

You can use [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) to develop and test Workers that use Hyperdrive:

  * **`wrangler dev` with `localConnectionString`**: Runs your Worker locally and connects directly to a database without Hyperdrive.
  * **`wrangler dev` with `remote: true` on the binding**: Runs your Worker locally and connects through your deployed Hyperdrive configuration.
  * **`wrangler dev --remote`** : Runs your Worker on Cloudflare and uses your deployed Hyperdrive configuration.



## Connect directly during local development

To connect directly to a database without using your deployed Hyperdrive configuration, set a local connection string and omit remote binding mode.

Local connection strings work with both local and remote databases:

  * **Local databases** : Connect to a database instance running on your machine (for example, `postgres://user:password@localhost:5432/database`)
  * **Remote databases** : Connect directly to remote databases over TLS (for example, `postgres://user:password@remote-host.example.com:5432/database?sslmode=require` or `mysql://user:password@remote-host.example.com:3306/database?sslMode=required`). You must specify the SSL/TLS mode if required.



Note

When connecting directly with a local connection string, Hyperdrive's connection pooling and query caching do not take effect. Your Worker connects directly to the database without going through Hyperdrive.

### Configure with environment variable

The recommended approach is to use an environment variable to avoid committing credentials to source control. The environment variable format is `CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_<BINDING_NAME>`, where `<BINDING_NAME>` is the name of the binding assigned to your Hyperdrive configuration.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

`cf dev` reads `CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_<BINDING_NAME>` from your shell environment or a `.env` file (not `.dev.vars`):
    
    
    # Your configured Hyperdrive binding is "HYPERDRIVE"
    export CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE="postgres://user:password@your-database-host:5432/database"
    cf dev

For a local database:
    
    
    export CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE="postgres://user:password@localhost:5432/databasename"
    cf dev

Wrangler
    
    
    # Your configured Hyperdrive binding is "HYPERDRIVE"
    export CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE="postgres://user:password@your-database-host:5432/database"
    npx wrangler dev

For a local database:
    
    
    export CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_HYPERDRIVE="postgres://user:password@localhost:5432/databasename"
    npx wrangler dev

To unset the environment variable:
    
    
    unset CLOUDFLARE_HYPERDRIVE_LOCAL_CONNECTION_STRING_<BINDING_NAME>

### Configure in your Worker configuration file

Alternatively, set the local connection string in your Worker configuration file (`dev.connectionString` in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or `localConnectionString` in your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)):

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
      	compatibilityDate: "2026-12-08",
      	env: {
      		HYPERDRIVE: bindings.hyperdrive({
      			id: "<YOUR_HYPERDRIVE_ID>",
      			dev: {
      				connectionString:
      					"postgres://user:password@localhost:5432/databasename",
      			},
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>",
    			"localConnectionString": "postgres://user:password@localhost:5432/databasename"
    		}
    	]
    }
    
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"
    localConnectionString = "postgres://user:password@localhost:5432/databasename"

If both the environment variable and the configuration file field are set, the environment variable takes precedence.

## Use a remote binding

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Set `dev: { remote: true }` on `bindings.hyperdrive()` in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), then run `cf dev`:

Wrangler

Use Wrangler 4.152.0 or later. Set `remote: true` on the Hyperdrive binding in your Wrangler configuration, then run `wrangler dev`:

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
      	compatibilityDate: "2026-12-08",
      	env: {
      		HYPERDRIVE: bindings.hyperdrive({
      			id: "<YOUR_HYPERDRIVE_ID>",
      			dev: {
      				remote: true,
      			},
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>",
    			"remote": true
    		}
    	]
    }
    
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"
    remote = true

With a [remote binding](https://developers.cloudflare.com/workers/local-development/#remote-bindings), your Worker runs locally, but queries use the connection pooling and caching settings from your deployed Hyperdrive configuration. Use a test configuration to avoid writing to your production database.

## Remote development

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

`cf dev` runs your Worker locally and does not have a `--remote` flag to execute the Worker remotely on Cloudflare. To test your Worker locally against a deployed Hyperdrive configuration (with connection pooling and query caching active), configure `dev: { remote: true }` on `bindings.hyperdrive()`. Refer to Use a remote binding.

To test your Worker running inside Cloudflare's network before deploying to production, deploy a [Worker Preview](https://developers.cloudflare.com/cf/projects/#deploy-a-preview) with `cf previews deploy`.

For more information, refer to [Develop, build, and deploy](https://developers.cloudflare.com/cf/projects/#start-development).

Wrangler

When you run `wrangler dev --remote`, your Worker runs in Cloudflare's network and uses your deployed Hyperdrive configuration. This means:

  * Your Worker code executes in Cloudflare's production environment, not locally
  * Hyperdrive's connection pooling and query caching are active
  * You connect to the database configured in your Hyperdrive configuration (created with `wrangler hyperdrive create`)
  * Changes made during the session interact with remote resources



This mode is useful for testing how your Worker behaves with Hyperdrive's features enabled before deploying.

Configure your Hyperdrive binding in `wrangler.jsonc`:
    
    
    {
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>"
    		}
    	]
    }
    
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"

To start a remote development session:
    
    
    npx wrangler dev --remote

Note

The `localConnectionString` field is not used with `wrangler dev --remote`. Instead, your Worker connects to the database configured in your deployed Hyperdrive configuration.

Caution

Use `wrangler dev --remote` with caution. Since your Worker runs in Cloudflare's production environment, any database writes or side effects will affect your production data.

Refer to the [`wrangler dev` documentation](https://developers.cloudflare.com/workers/wrangler/commands/general/#dev) to learn more about how to configure a local development session.

## Related resources

  * Use [`cf dev`](https://developers.cloudflare.com/cf/projects/#start-development) or [`wrangler dev`](https://developers.cloudflare.com/workers/wrangler/commands/general/#dev) to run your Worker and Hyperdrive locally and debug issues before deploying.
  * Learn [how Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/).
  * Understand how to [configure query caching in Hyperdrive](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/).



[PreviousConnect to a private database using Tunnel](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database/)[NextSSL/TLS certificates](https://developers.cloudflare.com/hyperdrive/configuration/tls-ssl-certificates-for-hyperdrive/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/hyperdrive/configuration/local-development.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
