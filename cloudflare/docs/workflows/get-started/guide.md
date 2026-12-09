---
url: https://developers.cloudflare.com/workflows/get-started/guide/
title: Build your first Workflow \u00b7 Cloudflare Workflows docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:43.682116+00:00
---

# Build your first Workflow · Cloudflare Workflows docs

> Source: https://developers.cloudflare.com/workflows/get-started/guide/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workflows](https://developers.cloudflare.com/workflows/)
  3. /Get started
  4. /Build your first Workflow



# Build your first Workflow

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewQuick startPrerequisites1\. Create a new Worker project2\. Write your Workflow3\. Configure your Workflow4\. Write your API5\. Develop locally6\. Deploy your WorkflowLearn more

Workflows allow you to build durable, multi-step applications using the Workers platform. A Workflow can automatically retry, persist state, run for hours or days, and coordinate between third-party APIs.

You can build Workflows to post-process file uploads to [R2 object storage](https://developers.cloudflare.com/r2/), automate generation of [Workers AI](https://developers.cloudflare.com/workers-ai/) embeddings into a [Vectorize](https://developers.cloudflare.com/vectorize/) vector database, or to trigger user lifecycle emails using [Email Service](https://developers.cloudflare.com/email-service/).

Note

The term "Durable Execution" is widely used to describe this programming model.

"Durable" describes the ability of the program to implicitly persist state without you having to manually write to an external store or serialize program state.

In this guide, you will create and deploy a Workflow that fetches data, pauses, and processes results.

## Quick start

If you want to skip the steps and pull down the complete Workflow we are building in this guide, run:
    
    
    npm create cloudflare@latest workflows-starter -- --template "cloudflare/workflows-starter"

Use this option if you are familiar with Cloudflare Workers or want to explore the code first and learn the details later.

Follow the steps below to learn how to build a Workflow from scratch.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a new Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

If you have not used `cf` before, [install it](https://developers.cloudflare.com/cf/get-started/) first.

  1. Open a terminal and run `cf init` to create your Worker project:
         
         cf init my-workflow

  2. Move into your new project directory:
         
         cd my-workflow

What files did cf init create?

In your project directory, `cf init` creates the following:

     * `cloudflare.config.ts`: Your [typed Cloudflare configuration file](https://developers.cloudflare.com/cf/projects/cloudflare-config/).
     * `src/index.ts`: A minimal Worker written in TypeScript.
     * `vite.config.ts` and `vitest.config.ts`: Configuration for the Cloudflare Vite plugin and testing.
     * `package.json`: Project dependencies and `cf` scripts.
     * `tsconfig.json`: TypeScript configuration.
     * `.cloudflare/types/index.d.ts`: Generated binding and runtime types.



Wrangler

  1. Open a terminal and run the `create cloudflare` (C3) CLI tool to create your Worker project:

npmyarnpnpm
         
         npm create cloudflare@latest -- my-workflow
         
         yarn create cloudflare my-workflow
         
         pnpm create cloudflare@latest my-workflow

For setup, select the following options:

     * For _What would you like to start with?_ , choose `Hello World example`.
     * For _Which template would you like to use?_ , choose `Worker only`.
     * For _Which language do you want to use?_ , choose `TypeScript`.
     * For _Do you want to use git for version control?_ , choose `Yes`.
     * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
     * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).
  2. Move into your new project directory:
         
         cd my-workflow

What files did C3 create?

In your project directory, C3 will have generated the following:

     * `wrangler.jsonc`: Your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/#sample-wrangler-configuration).
     * `src/index.ts`: A minimal Worker written in TypeScript.
     * `package.json`: A minimal Node dependencies configuration file.
     * `tsconfig.json`: TypeScript configuration.



## 2\. Write your Workflow

  1. Create a new file `src/workflow.ts`:

src/workflow.tsts
         
         import { WorkflowEntrypoint, WorkflowStep } from "cloudflare:workers";
         import type { WorkflowEvent } from "cloudflare:workers";
         
         type Params = { name?: string };
         type IPResponse = { result: { ipv4_cidrs: string[] } };
         
         export class MyWorkflow extends WorkflowEntrypoint<Env, Params> {
         	async run(event: WorkflowEvent<Params>, step: WorkflowStep) {
         		const data = await step.do("fetch data", async () => {
         			const response = await fetch(
         				"https://api.cloudflare.com/client/v4/ips",
         			);
         			return await response.json<IPResponse>();
         		});
         
         		await step.sleep("pause", "20 seconds");
         
         		const result = await step.do(
         			"process data",
         			{ retries: { limit: 3, delay: "5 seconds", backoff: "linear" } },
         			async () => {
         				return {
         					name: event.payload.name ?? "World",
         					ipCount: data.result.ipv4_cidrs.length,
         				};
         			},
         		);
         
         		return result;
         	}
         }

A Workflow extends `WorkflowEntrypoint` and implements a `run` method. This code also passes in our `Params` type as a [type parameter](https://developers.cloudflare.com/workflows/build/events-and-parameters/) so that events that trigger our Workflow are typed.

The [`step`](https://developers.cloudflare.com/workflows/build/workers-api/#step) object is the core of the Workflows API. It provides methods to define durable steps in your Workflow:

     * `step.do(name, callback)` \- Executes code and persists the result. If the Workflow is interrupted or retried, it resumes from the last successful step rather than re-running completed work. The callback returns serializable data, including `ReadableStream<Uint8Array>` for large binary output in JavaScript Workflows.
     * `step.sleep(name, duration)` \- Pauses the Workflow for a duration (for example, `"10 seconds"`, `"1 hour"`).

If you return a stream, return a fresh, unlocked `ReadableStream<Uint8Array>`. BYOB streams and BYOB readers are not supported.

You can pass a [retry configuration](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/) to `step.do()` to customize how failures are handled. See the [full step API](https://developers.cloudflare.com/workflows/build/workers-api/#step) for stream requirements, limits, and additional methods like `sleepUntil` and `waitForEvent`.

When deciding whether to break code into separate steps, ask yourself: "Do I want all of this code to run again if just one part fails?" Separate steps are ideal for operations like calling external APIs, querying databases, or reading files from storage - if a later step fails, your Workflow can retry from that point using data already fetched, avoiding redundant API calls or database queries.

For more guidance on how to define your Workflow logic, refer to [Rules of Workflows](https://developers.cloudflare.com/workflows/build/rules-of-workflows/).




## 3\. Configure your Workflow

  1. Open your configuration file (`wrangler.jsonc` or `cloudflare.config.ts`) and add the Workflow configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { defineConfig, exports } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "my-workflow",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-09",
         		observability: {
         			enabled: true,
         		},
         		exports: {
         			MyWorkflow: exports.workflow({
         				name: "my-workflow",
         			}),
         		},
         	},
         });

Wrangler
         
         {
         	"$schema": "node_modules/wrangler/config-schema.json",
         	"name": "my-workflow",
         	"main": "src/index.ts",
         	"upload_source_maps": true,
         	// Set this to today's date
         	"compatibility_date": "2026-12-09",
         	"observability": {
         		"enabled": true
         	},
         	"workflows": [
         		{
         			"name": "my-workflow",
         			"binding": "MY_WORKFLOW",
         			"class_name": "MyWorkflow"
         		}
         	]
         }
         
         "$schema" = "node_modules/wrangler/config-schema.json"
         name = "my-workflow"
         main = "src/index.ts"
         upload_source_maps = true
         # Set this to today's date
         compatibility_date = "2026-12-09"
         
         [observability]
         enabled = true
         
         [[workflows]]
         name = "my-workflow"
         binding = "MY_WORKFLOW"
         class_name = "MyWorkflow"

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

The key under `worker.exports` (`MyWorkflow`) must match your exported class name. Because the Workflow is declared in `worker.exports`, your Worker accesses it directly through `ctx.exports.MyWorkflow` without a separate `env` binding.

Wrangler

The `class_name` must match your exported class, and `binding` is the variable name you use to access the Workflow in your code (like `env.MY_WORKFLOW`).

If you want the same Workflow to run automatically on a recurring interval, add `schedules` to the Workflow definition:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { defineConfig, exports } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "my-workflow",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-09",
         		exports: {
         			MyWorkflow: exports.workflow({
         				name: "my-workflow",
         				schedules: ["0 * * * *"],
         			}),
         		},
         	},
         });

Wrangler
         
         {
         	"$schema": "node_modules/wrangler/config-schema.json",
         	"name": "my-workflow",
         	"main": "src/index.ts",
         	"upload_source_maps": true,
         	// Set this to today's date
         	"compatibility_date": "2026-12-09",
         	"workflows": [
         		{
         			"name": "my-workflow",
         			"binding": "MY_WORKFLOW",
         			"class_name": "MyWorkflow",
         			"schedules": ["0 * * * *"]
         		}
         	]
         }
         
         "$schema" = "node_modules/wrangler/config-schema.json"
         name = "my-workflow"
         main = "src/index.ts"
         upload_source_maps = true
         # Set this to today's date
         compatibility_date = "2026-12-09"
         
         [[workflows]]
         name = "my-workflow"
         binding = "MY_WORKFLOW"
         class_name = "MyWorkflow"
         schedules = [ "0 * * * *" ]

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Each matching cron expression creates a new Workflow instance automatically, so you do not need `triggers.scheduled()` and a separate `scheduled` handler for Workflow-specific recurring runs.

Wrangler

Each matching cron expression creates a new Workflow instance automatically, so you do not need top-level `triggers.crons` and a separate `scheduled` handler for Workflow-specific recurring runs.

Use the latest Wrangler release when configuring Workflow schedules. If your local Wrangler schema does not recognize `schedules` yet, update Wrangler before deploying.

Scheduled instances include the matching cron expression and scheduled trigger time on `event.schedule`.

You can also access [bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) (such as [KV](https://developers.cloudflare.com/kv/), [R2](https://developers.cloudflare.com/r2/), or [D1](https://developers.cloudflare.com/d1/)) via `this.env` within your Workflow. For more information on bindings within Workers, refer to [Bindings (env)](https://developers.cloudflare.com/workers/runtime-apis/bindings/).

  2. Now, generate types for your bindings and exports:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf workers types

Wrangler

npmyarnpnpm
         
         npx wrangler types
         
         yarn wrangler types
         
         pnpm wrangler types

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

This updates `.cloudflare/types/index.d.ts` with types for `ctx.exports.MyWorkflow`, `env`, and the Workers runtime.

Wrangler

This creates a `worker-configuration.d.ts` file with the `Env` type that includes your `MY_WORKFLOW` binding.




## 4\. Write your API

Now, you'll need a place to call your Workflow.

  1. Replace `src/index.ts` with a [fetch handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/) to start and check Workflow instances:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

src/index.jsjs
         
         export { MyWorkflow } from "./workflow";
         
         export default {
         	async fetch(request, env, ctx) {
         		const url = new URL(request.url);
         		const instanceId = url.searchParams.get("instanceId");
         
         		if (instanceId) {
         			const instance = await ctx.exports.MyWorkflow.get(instanceId);
         			return Response.json(await instance.status());
         		}
         
         		const instance = await ctx.exports.MyWorkflow.create();
         		return Response.json({ instanceId: instance.id });
         	},
         };

src/index.tsts
         
         export { MyWorkflow } from "./workflow";
         
         export default {
         	async fetch(
         		request: Request,
         		env: Env,
         		ctx: ExecutionContext,
         	): Promise<Response> {
         		const url = new URL(request.url);
         		const instanceId = url.searchParams.get("instanceId");
         
         		if (instanceId) {
         			const instance = await ctx.exports.MyWorkflow.get(instanceId);
         			return Response.json(await instance.status());
         		}
         
         		const instance = await ctx.exports.MyWorkflow.create();
         		return Response.json({ instanceId: instance.id });
         	},
         } satisfies ExportedHandler<Env>;

Wrangler

src/index.jsjs
         
         export { MyWorkflow } from "./workflow";
         
         export default {
         	async fetch(request, env) {
         		const url = new URL(request.url);
         		const instanceId = url.searchParams.get("instanceId");
         
         		if (instanceId) {
         			const instance = await env.MY_WORKFLOW.get(instanceId);
         			return Response.json(await instance.status());
         		}
         
         		const instance = await env.MY_WORKFLOW.create();
         		return Response.json({ instanceId: instance.id });
         	},
         };

src/index.tsts
         
         export { MyWorkflow } from "./workflow";
         
         export default {
         	async fetch(request: Request, env: Env): Promise<Response> {
         		const url = new URL(request.url);
         		const instanceId = url.searchParams.get("instanceId");
         
         		if (instanceId) {
         			const instance = await env.MY_WORKFLOW.get(instanceId);
         			return Response.json(await instance.status());
         		}
         
         		const instance = await env.MY_WORKFLOW.create();
         		return Response.json({ instanceId: instance.id });
         	},
         } satisfies ExportedHandler<Env>;




## 5\. Develop locally

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Start a local development server:
         
         cf dev

  2. To start a Workflow instance, open a new terminal window and send a request to the local URL printed by `cf dev` (by default `http://localhost:5173` in Vite projects):
         
         curl http://localhost:5173

An `instanceId` will be automatically generated:
         
         { "instanceId": "abc-123-def" }

  3. Check the status using the returned `instanceId`:
         
         curl "http://localhost:5173?instanceId=abc-123-def"

The Workflow will progress through its steps. After about 20 seconds (the sleep duration), it will complete.




Wrangler

  1. Start a local development server:
         
         npx wrangler dev

  2. To start a Workflow instance, open a new terminal window and run:
         
         curl http://localhost:8787

An `instanceId` will be automatically generated:
         
         { "instanceId": "abc-123-def" }

  3. Check the status using the returned `instanceId`:
         
         curl "http://localhost:8787?instanceId=abc-123-def"

The Workflow will progress through its steps. After about 20 seconds (the sleep duration), it will complete.




## 6\. Deploy your Workflow

  1. Deploy your Workflow (if using `cf`, sign in first with `cf auth login`):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf deploy

Wrangler

npmyarnpnpm
         
         npx wrangler deploy
         
         yarn wrangler deploy
         
         pnpm wrangler deploy

Test in production using the same curl commands against your deployed URL. You can also [trigger a workflow instance](https://developers.cloudflare.com/workflows/build/trigger-workflows/) in production via Workers, Wrangler, the Cloudflare CLI (`cf`), or the Cloudflare dashboard.

Once deployed, you can also inspect Workflow instances with the CLI:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Pass the `instanceId` returned when you triggered the Workflow (or list instances with `cf workflows instances list --workflow-name my-workflow`):
         
         cf workflows instances get <INSTANCE_ID> --workflow-name my-workflow

Wrangler
         
         npx wrangler workflows instances describe my-workflow latest

The output shows:

     * The status (success, failure, running) of each step
     * Any state emitted by the step. For streamed output, the CLI shows a preview or summary instead of the full contents.
     * Any `sleep` state, including when the Workflow will wake up
     * Retries associated with each step
     * Errors, including exception messages



## Learn more

### [Events and parameters](https://developers.cloudflare.com/workflows/build/events-and-parameters/)

Pass data to Workflows and pause for external events with waitForEvent.

### [Sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/)

Configure retry behavior and sleep patterns.

### [Workers API](https://developers.cloudflare.com/workflows/build/workers-api/)

Explore the full Workflows API for programmatic control.

### [Rules of Workflows](https://developers.cloudflare.com/workflows/build/rules-of-workflows/)

Understand the programming model and best practices.

[PreviousOverview](https://developers.cloudflare.com/workflows/)[NextBuild a Durable AI Agent](https://developers.cloudflare.com/workflows/get-started/durable-agents/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workflows/get-started/guide.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
