---
url: https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/
title: Wrangler configuration (Sandbox SDK 0.x) \u00b7 Cloudflare Sandboxes docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:51.838018+00:00
---

# Wrangler configuration (Sandbox SDK 0.x) · Cloudflare Sandboxes docs

> Source: https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Sandboxes](https://developers.cloudflare.com/sandbox/)
  3. /…

[Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/)

  4. /[Configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/)
  5. /Wrangler configuration



# Wrangler configuration

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewMinimal configurationRequired settingsBackup storage 1\. Create the R2 bucket 2\. Add the binding and environment variables 3\. Set R2 API credentials as secretsTroubleshooting Binding not found Missing migrationsRelated resources

Note

This page documents Sandbox SDK 0.x for existing applications. For new applications, refer to [Sandboxes](https://developers.cloudflare.com/sandbox/). To move an existing application to `@cloudflare/sandbox` 1.0, refer to [Migrate from Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/migrate/).

## Minimal configuration

The minimum required configuration for using Sandbox SDK:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const sandbox = defineContainer({
    name: "my-sandbox-worker-sandbox",
    image: {
    	dockerfile: "./Dockerfile",
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "my-sandbox-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		Sandbox: bindings.durableObject({
    			worker: "my-sandbox-worker",
    			exportName: "Sandbox",
    		}),
    	},
    	exports: {
    		Sandbox: exports.durableObject({
    			storage: "sqlite",
    			container: sandbox,
    		}),
    	},
    },
    containers: [sandbox],
    });

Wrangler
    
    
    {
    	"name": "my-sandbox-worker",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-08",
    	"compatibility_flags": ["nodejs_compat"],
    	"containers": [
    		{
    			"class_name": "Sandbox",
    			"image": "./Dockerfile",
    		},
    	],
    	"durable_objects": {
    		"bindings": [
    			{
    				"class_name": "Sandbox",
    				"name": "Sandbox",
    			},
    		],
    	},
    	"migrations": [
    		{
    			"new_sqlite_classes": ["Sandbox"],
    			"tag": "v1",
    		},
    	],
    }
    
    
    name = "my-sandbox-worker"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-08"
    compatibility_flags = [ "nodejs_compat" ]
    
    [[containers]]
    class_name = "Sandbox"
    image = "./Dockerfile"
    
    [[durable_objects.bindings]]
    class_name = "Sandbox"
    name = "Sandbox"
    
    [[migrations]]
    new_sqlite_classes = [ "Sandbox" ]
    tag = "v1"

## Required settings

The Sandbox SDK is built on Cloudflare Containers.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Your configuration requires three sections:

  1. **`defineContainer()`** (passed to `containers`) - Define the container image and runtime settings.
  2. **`exports.durableObject()`** (under `worker.exports`) - Register the `Sandbox` Durable Object class with SQLite storage and attach the container.
  3. **`bindings.durableObject()`** (under `worker.env`) - Bind `env.Sandbox` so `getSandbox(env.Sandbox, ...)` and `proxyToSandbox(request, env)` can access the Durable Object namespace.



For detailed configuration options, refer to the [Cloudflare CLI configuration reference](https://developers.cloudflare.com/cf/projects/cloudflare-config/).

Wrangler

Your configuration requires three sections:

  1. **containers** \- Define the container image (your runtime environment)
  2. **durable_objects.bindings** \- Bind the Sandbox Durable Object to your Worker
  3. **migrations** \- Initialize the Durable Object class



For detailed configuration options, refer to the [Containers configuration documentation](https://developers.cloudflare.com/workers/wrangler/configuration/#containers).

## Backup storage

To use the [backup and restore API](https://developers.cloudflare.com/sandbox/sdk/api/backups/), you need an R2 bucket binding and presigned URL credentials. The container uploads and downloads backup archives directly to/from R2 using presigned URLs, which requires R2 API token credentials.

### 1\. Create the R2 bucket

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf r2 buckets create --name my-backup-bucket

Wrangler

npmyarnpnpm
    
    
    npx wrangler r2 bucket create my-backup-bucket
    
    
    yarn wrangler r2 bucket create my-backup-bucket
    
    
    pnpm wrangler r2 bucket create my-backup-bucket

### 2\. Add the binding and environment variables

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const sandbox = defineContainer({
    name: "my-sandbox-worker-sandbox",
    image: {
    	dockerfile: "./Dockerfile",
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "my-sandbox-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		Sandbox: bindings.durableObject({
    			worker: "my-sandbox-worker",
    			exportName: "Sandbox",
    		}),
    		BACKUP_BUCKET_NAME: bindings.text("my-backup-bucket"),
    		CLOUDFLARE_ACCOUNT_ID: bindings.text("<YOUR_ACCOUNT_ID>"),
    		BACKUP_BUCKET: bindings.r2({ name: "my-backup-bucket" }),
    		R2_ACCESS_KEY_ID: bindings.secret(),
    		R2_SECRET_ACCESS_KEY: bindings.secret(),
    	},
    	exports: {
    		Sandbox: exports.durableObject({
    			storage: "sqlite",
    			container: sandbox,
    		}),
    	},
    },
    containers: [sandbox],
    });

Wrangler
    
    
    {
    	"vars": {
    		"BACKUP_BUCKET_NAME": "my-backup-bucket",
    		"CLOUDFLARE_ACCOUNT_ID": "<YOUR_ACCOUNT_ID>",
    	},
    	"r2_buckets": [
    		{
    			"binding": "BACKUP_BUCKET",
    			"bucket_name": "my-backup-bucket",
    		},
    	],
    }
    
    
    [vars]
    BACKUP_BUCKET_NAME = "my-backup-bucket"
    CLOUDFLARE_ACCOUNT_ID = "<YOUR_ACCOUNT_ID>"
    
    [[r2_buckets]]
    binding = "BACKUP_BUCKET"
    bucket_name = "my-backup-bucket"

### 3\. Set R2 API credentials as secrets

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Put `R2_ACCESS_KEY_ID` and `R2_SECRET_ACCESS_KEY` in an uncommitted JSON or `.env` file and upload them when deploying with [`cf deploy --secrets-file`](https://developers.cloudflare.com/cf/projects/#deploy):
    
    
    cf deploy --secrets-file <SECRETS_FILE>

Wrangler

npmyarnpnpm
    
    
    npx wrangler secret put R2_ACCESS_KEY_ID
    
    
    yarn wrangler secret put R2_ACCESS_KEY_ID
    
    
    pnpm wrangler secret put R2_ACCESS_KEY_ID

npmyarnpnpm
    
    
    npx wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    yarn wrangler secret put R2_SECRET_ACCESS_KEY
    
    
    pnpm wrangler secret put R2_SECRET_ACCESS_KEY

Create an R2 API token in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) under **R2** > **Overview** > **Manage R2 API Tokens**. The token needs **Object Read & Write** permissions for your backup bucket.

The SDK uses these credentials to generate presigned URLs that allow the container to transfer backup archives directly to and from R2. For a complete setup walkthrough, refer to the [backup and restore guide](https://developers.cloudflare.com/sandbox/sdk/guides/backup-restore/).

## Troubleshooting

### Binding not found

**Error** : `TypeError: env.Sandbox is undefined`

**Solution** : Ensure your Worker configuration declares the `Sandbox` Durable Object binding (and exports the `Sandbox` class with its container):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const sandbox = defineContainer({
    name: "my-sandbox-worker-sandbox",
    image: {
    	dockerfile: "./Dockerfile",
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "my-sandbox-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		Sandbox: bindings.durableObject({
    			worker: "my-sandbox-worker",
    			exportName: "Sandbox",
    		}),
    	},
    	exports: {
    		Sandbox: exports.durableObject({
    			storage: "sqlite",
    			container: sandbox,
    		}),
    	},
    },
    containers: [sandbox],
    });

Wrangler
    
    
    {
    	"durable_objects": {
    		"bindings": [
    			{
    				"class_name": "Sandbox",
    				"name": "Sandbox",
    			},
    		],
    	},
    }
    
    
    [[durable_objects.bindings]]
    class_name = "Sandbox"
    name = "Sandbox"

### Missing migrations

**Error** : Durable Object not initialized

**Solution** : Register the `Sandbox` class with SQLite storage:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const sandbox = defineContainer({
    name: "my-sandbox-worker-sandbox",
    image: {
    	dockerfile: "./Dockerfile",
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "my-sandbox-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		Sandbox: bindings.durableObject({
    			worker: "my-sandbox-worker",
    			exportName: "Sandbox",
    		}),
    	},
    	exports: {
    		Sandbox: exports.durableObject({
    			storage: "sqlite",
    			container: sandbox,
    		}),
    	},
    },
    containers: [sandbox],
    });

Wrangler
    
    
    {
    	"migrations": [
    		{
    			"new_sqlite_classes": ["Sandbox"],
    			"tag": "v1",
    		},
    	],
    }
    
    
    [[migrations]]
    new_sqlite_classes = [ "Sandbox" ]
    tag = "v1"

## Related resources

  * [Deploy a Sandbox application](https://developers.cloudflare.com/sandbox/sdk/guides/deploy/) \- Deploy and keep package and image aligned
  * [Deploy Containers](https://developers.cloudflare.com/containers/guides/deploy/) \- Containers deploy path
  * [Transport modes](https://developers.cloudflare.com/sandbox/sdk/configuration/transport/) \- Configure HTTP, WebSocket, and RPC transport
  * [Wrangler documentation](https://developers.cloudflare.com/workers/wrangler/) \- Complete Wrangler reference
  * [Durable Objects setup](https://developers.cloudflare.com/durable-objects/get-started/) \- DO-specific configuration
  * [Dockerfile reference](https://developers.cloudflare.com/sandbox/sdk/configuration/dockerfile/) \- Custom container images
  * [Environment variables](https://developers.cloudflare.com/sandbox/sdk/configuration/environment-variables/) \- Passing configuration to sandboxes
  * [Get Started guide](https://developers.cloudflare.com/sandbox/sdk/get-started/) \- Initial setup walkthrough



[PreviousOverview](https://developers.cloudflare.com/sandbox/sdk/configuration/)[NextDockerfile reference](https://developers.cloudflare.com/sandbox/sdk/configuration/dockerfile/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/sandbox/sdk/configuration/wrangler.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
