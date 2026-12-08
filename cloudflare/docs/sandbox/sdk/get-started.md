---
url: https://developers.cloudflare.com/sandbox/sdk/get-started/
title: Getting started (Sandbox SDK 0.x) \u00b7 Cloudflare Sandboxes docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:51.763376+00:00
---

# Getting started (Sandbox SDK 0.x) · Cloudflare Sandboxes docs

> Source: https://developers.cloudflare.com/sandbox/sdk/get-started/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Sandboxes](https://developers.cloudflare.com/sandbox/)
  3. /[Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/)
  4. /Getting started



# Getting started

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites Ensure Docker is running locally1\. Create a new project2\. Explore the template3\. Test locally4\. Deploy to production5\. Test your deploymentUnderstanding the configurationNext steps

Note

This page documents Sandbox SDK 0.x for existing applications. For new applications, refer to [Get started](https://developers.cloudflare.com/sandbox/get-started/). To move an existing application to `@cloudflare/sandbox` 1.0, refer to [Migrate from Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/migrate/).

Build your first application with Sandbox SDK - a secure code execution environment. In this guide, you'll create a Worker that can execute Python code and work with files in isolated containers.

What you're building

A simple API that can safely execute Python code and perform file operations in isolated sandbox environments.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

### Ensure Docker is running locally

Sandbox SDK uses [Docker ↗︎](https://www.docker.com/) to build container images alongside your Worker.

You must have Docker running locally when you run `cf deploy` or `wrangler deploy`. For most people, the best way to install Docker is to follow the [docs for installing Docker Desktop ↗︎](https://docs.docker.com/desktop/). Other tools like [Colima ↗︎](https://github.com/abiosoft/colima) may also work.

You can check that Docker is running properly by running the `docker info` command in your terminal. If Docker is running, the command will succeed. If Docker is not running, the `docker info` command will hang or return an error including the message "Cannot connect to the Docker daemon".

## 1\. Create a new project

Create a new Sandbox SDK project:

npmyarnpnpm
    
    
    npm create cloudflare@latest -- my-sandbox --template=cloudflare/sandbox-sdk/examples/minimal#v0
    
    
    yarn create cloudflare my-sandbox --template=cloudflare/sandbox-sdk/examples/minimal#v0
    
    
    pnpm create cloudflare@latest my-sandbox --template=cloudflare/sandbox-sdk/examples/minimal#v0

This creates a `my-sandbox` directory with everything you need:

  * `src/index.ts` \- Worker with sandbox integration
  * `wrangler.jsonc` \- Configuration for Workers and Containers
  * `Dockerfile` \- Container environment definition


    
    
    cd my-sandbox

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

The template uses Wrangler by default. Install `cf` as a dev dependency so `cloudflare.config.ts` can import `cf/config`:

npmyarnpnpmbun
    
    
    npm i -D cf
    
    
    yarn add -D cf
    
    
    pnpm add -D cf
    
    
    bun add -d cf

Then replace `wrangler.jsonc` with `cloudflare.config.ts`:

Wrangler

The template's `wrangler.jsonc` already configures Containers and Durable Objects:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineContainer, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    const sandbox = defineContainer({
      name: "my-sandbox-sandbox",
      image: {
      	dockerfile: "./Dockerfile",
      },
      instanceType: "lite",
      maxInstances: 1,
    });
    
    export default defineConfig({
      worker: {
      	name: "my-sandbox",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	compatibilityFlags: ["nodejs_compat"],
      	env: {
      		Sandbox: bindings.durableObject({
      			worker: "my-sandbox",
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
    	"containers": [
    		{
    			"class_name": "Sandbox",
    			"image": "./Dockerfile",
    			"instance_type": "lite",
    			"max_instances": 1,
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
    
    
    [[containers]]
    class_name = "Sandbox"
    image = "./Dockerfile"
    instance_type = "lite"
    max_instances = 1
    
    [[durable_objects.bindings]]
    class_name = "Sandbox"
    name = "Sandbox"
    
    [[migrations]]
    new_sqlite_classes = [ "Sandbox" ]
    tag = "v1"

## 2\. Explore the template

The template provides a minimal Worker that demonstrates core sandbox capabilities:
    
    
    import { getSandbox, proxyToSandbox, type Sandbox } from "@cloudflare/sandbox";
    
    export { Sandbox } from "@cloudflare/sandbox";
    
    type Env = {
    	Sandbox: DurableObjectNamespace<Sandbox>;
    };
    
    export default {
    	async fetch(request: Request, env: Env): Promise<Response> {
    		const url = new URL(request.url);
    
    		// Get or create a sandbox instance. For user-facing apps,
    		// derive this ID from the authenticated user.
    		const sandbox = getSandbox(env.Sandbox, "my-sandbox");
    
    		// Execute Python code
    		if (url.pathname === "/run") {
    			const result = await sandbox.exec('python3 -c "print(2 + 2)"');
    			return Response.json({
    				output: result.stdout,
    				error: result.stderr,
    				exitCode: result.exitCode,
    				success: result.success,
    			});
    		}
    
    		// Work with files
    		if (url.pathname === "/file") {
    			await sandbox.writeFile("/workspace/hello.txt", "Hello, Sandbox!");
    			const file = await sandbox.readFile("/workspace/hello.txt");
    			return Response.json({
    				content: file.content,
    			});
    		}
    
    		return new Response("Try /run or /file");
    	},
    };

**Key concepts** :

  * `getSandbox()` \- Gets or creates a sandbox instance by ID. Use a stable ID to reconnect to the same sandbox. In user-facing apps, scope IDs to a single user.
  * `sandbox.exec()` \- Execute shell commands in the sandbox and capture stdout, stderr, and exit codes.
  * `sandbox.writeFile()` / `readFile()` \- Write and read files in the sandbox filesystem.



## 3\. Test locally

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Start the development server:
    
    
    cf dev

Wrangler

Start the development server:
    
    
    npm run dev
    # If you expect to have multiple sandbox instances, you can increase `max_instances`.

Note

First run builds the Docker container (2-3 minutes). Subsequent runs are much faster due to caching.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Test the endpoints at the URL `cf dev` prints. The default is `http://localhost:5173`:
    
    
    # Execute Python code
    curl http://localhost:5173/run
    
    # File operations
    curl http://localhost:5173/file

Wrangler

Test the endpoints at the URL Wrangler prints. The default is `http://localhost:8787`:
    
    
    # Execute Python code
    curl http://localhost:8787/run
    
    # File operations
    curl http://localhost:8787/file

You should see JSON responses with the command output and file contents.

## 4\. Deploy to production

Deploy your Worker and container:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

This will:

  1. Build your container image using Docker
  2. Push it to Cloudflare's Container Registry
  3. Deploy your Worker globally



Wait for provisioning

After the first deployment, wait several minutes before you expect sandbox requests to succeed. The Worker deploys immediately, but the container image still has to provision.

Check deployment status:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf containers applications list

Wrangler

npmyarnpnpm
    
    
    npx wrangler containers list
    
    
    yarn wrangler containers list
    
    
    pnpm wrangler containers list

## 5\. Test your deployment

Visit your Worker URL (shown in deploy output):
    
    
    # Replace with your actual URL
    curl https://my-sandbox.YOUR_SUBDOMAIN.workers.dev/run

Your sandbox is now deployed and can execute code in isolated containers.

## Understanding the configuration

The configuration from step 1 connects the container image, Durable Object class, and storage together:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  * **`defineContainer()`** \- Defines the container image, instance type, and `maxInstances` limit for your sandbox environment. Increase `maxInstances` if you expect to run multiple sandbox instances.
  * **`exports.durableObject()`** \- Registers the `Sandbox` Durable Object class with SQLite storage and attaches the container application.
  * **`bindings.durableObject()`** \- Binds `env.Sandbox` in your Worker so `getSandbox(env.Sandbox, ...)` and `proxyToSandbox(request, env)` can access the Durable Object namespace.



Wrangler

  * **containers** \- Defines the [container image, instance type, and resource limits](https://developers.cloudflare.com/workers/wrangler/configuration/#containers) for your sandbox environment. If you expect to have multiple sandbox instances, you can increase `max_instances`.
  * **durable_objects** \- You need not be familiar with [Durable Objects](https://developers.cloudflare.com/durable-objects/) to use Sandbox SDK, but if you'd like, you can refer to [Cloudflare Containers and Durable Objects](https://developers.cloudflare.com/containers/get-started/#each-container-is-backed-by-its-own-durable-object). This configuration creates a [binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/#what-is-a-binding) that makes the `Sandbox` Durable Object accessible in your Worker code.
  * **migrations** \- Registers the `Sandbox` class, implemented by the Sandbox SDK, with [SQLite storage backend](https://developers.cloudflare.com/durable-objects/best-practices/access-durable-objects-storage/) (required once)



For detailed configuration options including environment variables, secrets, and custom images, refer to the [Worker configuration reference](https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/).

## Next steps

Now that you have a working sandbox, explore more capabilities:

  * [Code interpreter with Workers AI](https://developers.cloudflare.com/sandbox/sdk/tutorials/workers-ai-code-interpreter/) \- Build an AI-powered code execution system
  * [Execute commands](https://developers.cloudflare.com/sandbox/sdk/guides/execute-commands/) \- Run shell commands and stream output
  * [Manage files](https://developers.cloudflare.com/sandbox/sdk/guides/manage-files/) \- Work with files and directories
  * [Deploy a Sandbox application](https://developers.cloudflare.com/sandbox/sdk/guides/deploy/) \- Deploy and keep package and image aligned
  * [Expose services](https://developers.cloudflare.com/sandbox/sdk/guides/expose-services/) \- Get public URLs for services running in your sandbox
  * [Quick tunnels](https://developers.cloudflare.com/sandbox/sdk/api/tunnels/) \- Zero-config `*.trycloudflare.com` URLs for development and `.workers.dev` deployments
  * [Configure preview URLs on a custom domain](https://developers.cloudflare.com/sandbox/sdk/guides/preview-urls-custom-domain/) \- Wildcard DNS and TLS for `exposePort()`
  * [API reference](https://developers.cloudflare.com/sandbox/sdk/api/) \- Complete API documentation



[PreviousAPI map](https://developers.cloudflare.com/sandbox/sdk/migrate/api-map/)[NextOverview](https://developers.cloudflare.com/sandbox/sdk/tutorials/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/sandbox/sdk/get-started.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
