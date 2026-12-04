---
url: https://developers.cloudflare.com/containers/examples/env-vars-and-secrets/
title: Environment variables and secrets \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:48.062161+00:00
---

# Environment variables and secrets · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/examples/env-vars-and-secrets/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Examples
  4. /Environment variables and secrets



# Environment variables and secrets

Pass in environment variables and secrets to your container

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConfigure bindingsPass values at startupDefine the containerTest locallySet build variables

Pass runtime environment variables through `env` in `ctx.container.start()`. Read Worker secrets, Secrets Store values, and KV data inside the Durable Object before starting its Container.

This example passes four values to the container process: `ENV_VAR`, `WORKER_SECRET`, `SECRET_STORE_SECRET`, and `KV_VALUE`. The HTTP response includes only the two non-secret values.

## Configure bindings

Create a [KV namespace](https://developers.cloudflare.com/kv/get-started/) and a [Secrets Store secret](https://developers.cloudflare.com/secrets-store/integrations/workers/). Use a secret named `SECRET_STORE_SECRET` with the `workers` scope. Replace the namespace and store IDs in this configuration with the IDs returned during setup.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const myContainer = defineContainer({
    name: "container-environment",
    schedulingPolicy: "durable-object",
    images: {
    	base: {
    		dockerfile: "./Dockerfile",
    	},
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "container-environment",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-04",
    	observability: { enabled: true },
    	env: {
    		ENV_VAR: bindings.text("demo"),
    		WORKER_SECRET: bindings.secret(),
    		DEMO_KV: bindings.kv({ id: "<KV_NAMESPACE_ID>" }),
    		SECRET_STORE: bindings.secretsStoreSecret({
    			storeId: "<STORE_ID>",
    			secretName: "SECRET_STORE_SECRET",
    		}),
    	},
    	exports: {
    		MyContainer: exports.durableObject({
    			storage: "sqlite",
    			container: myContainer,
    		}),
    	},
    },
    containers: [myContainer],
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "name": "container-environment",
      "main": "src/index.ts",
      "upload_source_maps": true,
      // Set this to today's date
      "compatibility_date": "2026-12-04",
      "observability": {
        "enabled": true
      },
      "containers": [
        {
          "class_name": "MyContainer",
          "scheduling_policy": "durable_object",
          "images": {
            "base": {
              "dockerfile": "./Dockerfile"
            }
          }
        }
      ],
      "durable_objects": {
        "bindings": [
          {
            "name": "MY_CONTAINER",
            "class_name": "MyContainer"
          }
        ]
      },
      "exports": {
        "MyContainer": {
          "type": "durable-object",
          "storage": "sqlite"
        }
      },
      "vars": {
        "ENV_VAR": "demo"
      },
      "kv_namespaces": [
        {
          "binding": "DEMO_KV",
          "id": "<KV_NAMESPACE_ID>"
        }
      ],
      "secrets_store_secrets": [
        {
          "binding": "SECRET_STORE",
          "store_id": "<STORE_ID>",
          "secret_name": "SECRET_STORE_SECRET"
        }
      ]
    }
    
    
    name = "container-environment"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-04"
    
    [observability]
    enabled = true
    
    [[containers]]
    class_name = "MyContainer"
    scheduling_policy = "durable_object"
    
    [containers.images.base]
    dockerfile = "./Dockerfile"
    
    [[durable_objects.bindings]]
    name = "MY_CONTAINER"
    class_name = "MyContainer"
    
    [exports.MyContainer]
    type = "durable-object"
    storage = "sqlite"
    
    [vars]
    ENV_VAR = "demo"
    
    [[kv_namespaces]]
    binding = "DEMO_KV"
    id = "<KV_NAMESPACE_ID>"
    
    [[secrets_store_secrets]]
    binding = "SECRET_STORE"
    store_id = "<STORE_ID>"
    secret_name = "SECRET_STORE_SECRET"

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Populate the remote KV key, then upload `WORKER_SECRET` with an uncommitted `.env` or JSON secrets file when you deploy (or update it on an already-deployed Worker with `cf workers secrets update`):
    
    
    cf kv keys put KV_VALUE --namespace-id <KV_NAMESPACE_ID> --body 'Hello from KV!'
    cf deploy --secrets-file .dev.vars

Declaring `WORKER_SECRET: bindings.secret()` in `cloudflare.config.ts` makes the secret available on `env` in both local development (from `.dev.vars`) and deployed Workers. Store IDs identify stores; they are not store names.

Wrangler

Create the Worker secret, then populate the KV key for deployment:

npmyarnpnpm
    
    
    npx wrangler secret put WORKER_SECRET
    
    
    yarn wrangler secret put WORKER_SECRET
    
    
    pnpm wrangler secret put WORKER_SECRET

npmyarnpnpm
    
    
    npx wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from KV!' --remote
    
    
    yarn wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from KV!' --remote
    
    
    pnpm wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from KV!' --remote

`WORKER_SECRET` is available through the Worker environment without a `vars` entry. Store IDs identify stores; they are not store names.

## Pass values at startup

`start()` initiates startup. The Worker waits for a successful `/health` response before forwarding traffic. Concurrent requests share that readiness check, and a failed check can be retried by the next request.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

src/index.jsjs
    
    
    import { DurableObject } from "cloudflare:workers";
    
    const INACTIVITY_TIMEOUT_MS = 60 * 1000;
    
    export class MyContainer extends DurableObject {
    	starting;
    
    	constructor(ctx, env) {
    		super(ctx, env);
    		const container = ctx.container;
    		if (container.running) {
    			void ctx.blockConcurrencyWhile(() =>
    				container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS),
    			);
    		}
    	}
    
    	async fetch(request) {
    		// Concurrent requests share startup and readiness checks.
    		this.starting ??= this.startAndWaitForPort().finally(() => {
    			this.starting = undefined;
    		});
    		await this.starting;
    
    		const url = new URL(request.url);
    		url.protocol = "http:";
    		url.host = "container";
    		const forwarded = new Request(url, request);
    		forwarded.headers.delete("host");
    		return this.ctx.container.getTcpPort(8080).fetch(forwarded);
    	}
    
    	async startAndWaitForPort() {
    		const container = this.ctx.container;
    		if (!container.running) {
    			const [storedSecret, kvValue] = await Promise.all([
    				this.env.SECRET_STORE.get(),
    				this.env.DEMO_KV.get("KV_VALUE"),
    			]);
    			if (storedSecret === null || kvValue === null) {
    				throw new Error(
    					"Create the secret and KV value before starting the container",
    				);
    			}
    			container.start({
    				image: container.images.base,
    				instance: "lite",
    				enableInternet: false,
    				env: {
    					ENV_VAR: this.env.ENV_VAR,
    					WORKER_SECRET: this.env.WORKER_SECRET,
    					SECRET_STORE_SECRET: storedSecret,
    					KV_VALUE: kvValue,
    				},
    			});
    		}
    		await container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS);
    
    		const port = container.getTcpPort(8080);
    		let lastError;
    		for (let attempt = 0; attempt < 100; attempt++) {
    			try {
    				const response = await port.fetch("http://container/health", {
    					signal: AbortSignal.timeout(1000),
    				});
    				await response.body?.cancel();
    				if (!response.ok) {
    					throw new Error(`Health check returned ${response.status}`);
    				}
    				return;
    			} catch (error) {
    				lastError = error;
    				await scheduler.wait(200);
    			}
    		}
    		throw new Error("Container did not become ready on port 8080", {
    			cause: lastError,
    		});
    	}
    }
    
    export default {
    	fetch(request, _env, ctx) {
    		return ctx.exports.MyContainer.getByName("demo").fetch(request);
    	},
    };

src/index.tsts
    
    
    import { DurableObject } from "cloudflare:workers";
    
    const INACTIVITY_TIMEOUT_MS = 60 * 1000;
    
    export class MyContainer extends DurableObject<Env> {
    	private starting: Promise<void> | undefined;
    
    	constructor(ctx: DurableObjectState, env: Env) {
    		super(ctx, env);
    		const container = ctx.container!;
    		if (container.running) {
    			void ctx.blockConcurrencyWhile(() =>
    				container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS),
    			);
    		}
    	}
    
    	async fetch(request: Request): Promise<Response> {
    		// Concurrent requests share startup and readiness checks.
    		this.starting ??= this.startAndWaitForPort().finally(() => {
    			this.starting = undefined;
    		});
    		await this.starting;
    
    		const url = new URL(request.url);
    		url.protocol = "http:";
    		url.host = "container";
    		const forwarded = new Request(url, request);
    		forwarded.headers.delete("host");
    		return this.ctx.container!.getTcpPort(8080).fetch(forwarded);
    	}
    
    	private async startAndWaitForPort(): Promise<void> {
    		const container = this.ctx.container!;
    		if (!container.running) {
    			const [storedSecret, kvValue] = await Promise.all([
    				this.env.SECRET_STORE.get(),
    				this.env.DEMO_KV.get("KV_VALUE"),
    			]);
    			if (storedSecret === null || kvValue === null) {
    				throw new Error(
    					"Create the secret and KV value before starting the container",
    				);
    			}
    			container.start({
    				image: container.images.base,
    				instance: "lite",
    				enableInternet: false,
    				env: {
    					ENV_VAR: this.env.ENV_VAR,
    					WORKER_SECRET: this.env.WORKER_SECRET,
    					SECRET_STORE_SECRET: storedSecret,
    					KV_VALUE: kvValue,
    				},
    			});
    		}
    		await container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS);
    
    		const port = container.getTcpPort(8080);
    		let lastError: unknown;
    		for (let attempt = 0; attempt < 100; attempt++) {
    			try {
    				const response = await port.fetch("http://container/health", {
    					signal: AbortSignal.timeout(1000),
    				});
    				await response.body?.cancel();
    				if (!response.ok) {
    					throw new Error(`Health check returned ${response.status}`);
    				}
    				return;
    			} catch (error) {
    				lastError = error;
    				await scheduler.wait(200);
    			}
    		}
    		throw new Error("Container did not become ready on port 8080", {
    			cause: lastError,
    		});
    	}
    }
    
    export default {
    	fetch(
    		request: Request,
    		_env: Env,
    		ctx: ExecutionContext,
    	): Promise<Response> {
    		return ctx.exports.MyContainer.getByName("demo").fetch(request);
    	},
    } satisfies ExportedHandler<Env>;

Wrangler

src/index.jsjs
    
    
    import { DurableObject } from "cloudflare:workers";
    
    const INACTIVITY_TIMEOUT_MS = 60 * 1000;
    
    export class MyContainer extends DurableObject {
    	starting;
    
    	constructor(ctx, env) {
    		super(ctx, env);
    		const container = ctx.container;
    		if (container.running) {
    			void ctx.blockConcurrencyWhile(() =>
    				container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS),
    			);
    		}
    	}
    
    	async fetch(request) {
    		// Concurrent requests share startup and readiness checks.
    		this.starting ??= this.startAndWaitForPort().finally(() => {
    			this.starting = undefined;
    		});
    		await this.starting;
    
    		const url = new URL(request.url);
    		url.protocol = "http:";
    		url.host = "container";
    		const forwarded = new Request(url, request);
    		forwarded.headers.delete("host");
    		return this.ctx.container.getTcpPort(8080).fetch(forwarded);
    	}
    
    	async startAndWaitForPort() {
    		const container = this.ctx.container;
    		if (!container.running) {
    			const [storedSecret, kvValue] = await Promise.all([
    				this.env.SECRET_STORE.get(),
    				this.env.DEMO_KV.get("KV_VALUE"),
    			]);
    			if (storedSecret === null || kvValue === null) {
    				throw new Error(
    					"Create the secret and KV value before starting the container",
    				);
    			}
    			container.start({
    				image: container.images.base,
    				instance: "lite",
    				enableInternet: false,
    				env: {
    					ENV_VAR: this.env.ENV_VAR,
    					WORKER_SECRET: this.env.WORKER_SECRET,
    					SECRET_STORE_SECRET: storedSecret,
    					KV_VALUE: kvValue,
    				},
    			});
    		}
    		await container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS);
    
    		const port = container.getTcpPort(8080);
    		let lastError;
    		for (let attempt = 0; attempt < 100; attempt++) {
    			try {
    				const response = await port.fetch("http://container/health", {
    					signal: AbortSignal.timeout(1000),
    				});
    				await response.body?.cancel();
    				if (!response.ok) {
    					throw new Error(`Health check returned ${response.status}`);
    				}
    				return;
    			} catch (error) {
    				lastError = error;
    				await scheduler.wait(200);
    			}
    		}
    		throw new Error("Container did not become ready on port 8080", {
    			cause: lastError,
    		});
    	}
    }
    
    export default {
    	fetch(request, env) {
    		return env.MY_CONTAINER.getByName("demo").fetch(request);
    	},
    };

src/index.tsts
    
    
    import { DurableObject } from "cloudflare:workers";
    
    interface Env {
    	MY_CONTAINER: DurableObjectNamespace<MyContainer>;
    	ENV_VAR: string;
    	WORKER_SECRET: string;
    	SECRET_STORE: SecretsStoreSecret;
    	DEMO_KV: KVNamespace;
    }
    
    const INACTIVITY_TIMEOUT_MS = 60 * 1000;
    
    export class MyContainer extends DurableObject<Env> {
    	private starting: Promise<void> | undefined;
    
    	constructor(ctx: DurableObjectState, env: Env) {
    		super(ctx, env);
    		const container = ctx.container!;
    		if (container.running) {
    			void ctx.blockConcurrencyWhile(() =>
    				container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS),
    			);
    		}
    	}
    
    	async fetch(request: Request): Promise<Response> {
    		// Concurrent requests share startup and readiness checks.
    		this.starting ??= this.startAndWaitForPort().finally(() => {
    			this.starting = undefined;
    		});
    		await this.starting;
    
    		const url = new URL(request.url);
    		url.protocol = "http:";
    		url.host = "container";
    		const forwarded = new Request(url, request);
    		forwarded.headers.delete("host");
    		return this.ctx.container!.getTcpPort(8080).fetch(forwarded);
    	}
    
    	private async startAndWaitForPort(): Promise<void> {
    		const container = this.ctx.container!;
    		if (!container.running) {
    			const [storedSecret, kvValue] = await Promise.all([
    				this.env.SECRET_STORE.get(),
    				this.env.DEMO_KV.get("KV_VALUE"),
    			]);
    			if (storedSecret === null || kvValue === null) {
    				throw new Error(
    					"Create the secret and KV value before starting the container",
    				);
    			}
    			container.start({
    				image: container.images.base,
    				instance: "lite",
    				enableInternet: false,
    				env: {
    					ENV_VAR: this.env.ENV_VAR,
    					WORKER_SECRET: this.env.WORKER_SECRET,
    					SECRET_STORE_SECRET: storedSecret,
    					KV_VALUE: kvValue,
    				},
    			});
    		}
    		await container.setInactivityTimeout(INACTIVITY_TIMEOUT_MS);
    
    		const port = container.getTcpPort(8080);
    		let lastError: unknown;
    		for (let attempt = 0; attempt < 100; attempt++) {
    			try {
    				const response = await port.fetch("http://container/health", {
    					signal: AbortSignal.timeout(1000),
    				});
    				await response.body?.cancel();
    				if (!response.ok) {
    					throw new Error(`Health check returned ${response.status}`);
    				}
    				return;
    			} catch (error) {
    				lastError = error;
    				await scheduler.wait(200);
    			}
    		}
    		throw new Error("Container did not become ready on port 8080", {
    			cause: lastError,
    		});
    	}
    }
    
    export default {
    	fetch(request: Request, env: Env): Promise<Response> {
    		return env.MY_CONTAINER.getByName("demo").fetch(request);
    	},
    } satisfies ExportedHandler<Env>;

Each named Durable Object reads the values when starting its Container. A running process keeps its startup environment. Updating a secret or KV value does not change that process's environment; the updated value is read on its next start.

## Define the container

Save these files in the project root. The server listens on `0.0.0.0:8080` and exposes a readiness endpoint at `/health`.

server.mjsjs
    
    
    import { createServer } from "node:http";
    
    createServer((request, response) => {
    	if (request.url === "/health") {
    		response.writeHead(200).end();
    		return;
    	}
    	response.setHeader("Content-Type", "application/json");
    	response.end(
    		JSON.stringify({
    			message: "Hello from a Container",
    			environment: process.env.ENV_VAR,
    			kvValue: process.env.KV_VALUE,
    		}),
    	);
    }).listen(8080, "0.0.0.0");

Dockerfiledockerfile
    
    
    FROM node:24-bookworm-slim
    WORKDIR /app
    COPY server.mjs .
    EXPOSE 8080
    CMD ["node", "server.mjs"]

## Test locally

For local development, create a `.dev.vars` file with test values. Do not commit this file.

.dev.varstxt
    
    
    WORKER_SECRET="local-worker-secret"

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a local Secrets Store value using the same store ID and secret name as the configuration. `cf` does not yet support creating local Secrets Store values, so use Wrangler with `--persist-to .cloudflare/state` to match the Cloudflare Vite plugin:
    
    
    npx wrangler secrets-store secret create <STORE_ID> --name SECRET_STORE_SECRET --scopes workers --persist-to .cloudflare/state

This command creates local data. It does not read or update the deployed secret.

Populate the local KV namespace:
    
    
    cf kv keys put KV_VALUE --namespace-id <KV_NAMESPACE_ID> --body 'Hello from local KV!' --local

Start a Docker-compatible engine. In a project created with [`cf init`](https://developers.cloudflare.com/cf/get-started/first-worker/) (which installs `cf`, `@cloudflare/vite-plugin`, and Vite), run the local development server:
    
    
    cf dev

Visit `http://localhost:5173/`. The response shows `demo` and the local KV value, without exposing either secret.

Wrangler

Create a local Secrets Store value using the same store ID and secret name as the configuration. Enter a test value at the prompt:

npmyarnpnpm
    
    
    npx wrangler secrets-store secret create <STORE_ID> --name SECRET_STORE_SECRET --scopes workers
    
    
    yarn wrangler secrets-store secret create <STORE_ID> --name SECRET_STORE_SECRET --scopes workers
    
    
    pnpm wrangler secrets-store secret create <STORE_ID> --name SECRET_STORE_SECRET --scopes workers

This command creates local data. It does not read or update the deployed secret.

Populate the local KV namespace:

npmyarnpnpm
    
    
    npx wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from local KV!' --local
    
    
    yarn wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from local KV!' --local
    
    
    pnpm wrangler kv key put --binding DEMO_KV KV_VALUE 'Hello from local KV!' --local

Start a Docker-compatible engine. Install Wrangler in your project, using version 4.136.0 or later for [local development](https://developers.cloudflare.com/containers/guides/local-dev/).

npmyarnpnpmbun
    
    
    npm i -D wrangler
    
    
    yarn add -D wrangler
    
    
    pnpm add -D wrangler
    
    
    bun add -d wrangler

npmyarnpnpm
    
    
    npx wrangler dev
    
    
    yarn wrangler dev
    
    
    pnpm wrangler dev

Visit `http://localhost:8787/`. The response shows `demo` and the local KV value, without exposing either secret.

## Set build variables

Use `buildVars` (`build_vars` in Wrangler) on a named image for non-secret Docker build arguments. For example, replace the container definition in the configuration and declare `ARG APP_VERSION` in your Dockerfile:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const myContainer = defineContainer({
    name: "container-environment",
    schedulingPolicy: "durable-object",
    images: {
    	base: {
    		dockerfile: "./Dockerfile",
    		buildVars: { APP_VERSION: "1.0.0" },
    	},
    },
    });
    
    export default defineConfig({
    worker: {
    	name: "container-environment",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-04",
    	exports: {
    		MyContainer: exports.durableObject({
    			storage: "sqlite",
    			container: myContainer,
    		}),
    	},
    },
    containers: [myContainer],
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "containers": [
        {
          "class_name": "MyContainer",
          "scheduling_policy": "durable_object",
          "images": {
            "base": {
              "dockerfile": "./Dockerfile",
              "build_vars": {
                "APP_VERSION": "1.0.0"
              }
            }
          }
        }
      ]
    }
    
    
    [[containers]]
    class_name = "MyContainer"
    scheduling_policy = "durable_object"
    
    [containers.images.base]
    dockerfile = "./Dockerfile"
    build_vars = { APP_VERSION = "1.0.0" }

Build arguments do not automatically become runtime environment variables. Keep secrets out of build arguments and container images.

[PreviousMonitor container lifecycle](https://developers.cloudflare.com/containers/examples/status-hooks/)[NextWebSocket to container](https://developers.cloudflare.com/containers/examples/websocket/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/examples/env-vars-and-secrets.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
