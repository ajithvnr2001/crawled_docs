---
url: https://developers.cloudflare.com/r2/tutorials/upload-logs-event-notifications/
title: Log and store upload events in R2 with event notifications \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:02.749491+00:00
---

# Log and store upload events in R2 with event notifications · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/tutorials/upload-logs-event-notifications/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Tutorials](https://developers.cloudflare.com/r2/tutorials/)
  4. /Log and store upload events in R2 with event notifications



# Log and store upload events in R2 with event notifications

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Install the CLI2\. Create R2 buckets3\. Create a queue4\. Create a Worker5\. Configure your Worker6\. Write event notification messages to R27\. Deploy your Worker8\. Enable event notifications9\. Test

This example provides a step-by-step guide on using [event notifications](https://developers.cloudflare.com/r2/buckets/event-notifications/) to capture and store R2 upload logs in a separate bucket.

![Push-Based R2 Event Notifications](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=912,height=472,format=svg/_astro/pushed-based-event-notification.NdMYExDK.svg)

## 1\. Install the CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To begin, [install the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and authenticate with `cf auth login`.

Wrangler

To begin, refer to [Install/Update Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler) to install Wrangler, the Cloudflare Developer Platform CLI.

## 2\. Create R2 buckets

You will need to create two R2 buckets:

  * `example-upload-bucket`: When new objects are uploaded to this bucket, your [consumer Worker](https://developers.cloudflare.com/queues/get-started/#4-create-your-consumer-worker) will write logs.
  * `example-log-sink-bucket`: Upload logs from `example-upload-bucket` will be written to this bucket.



The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

To create the buckets, run:
    
    
    cf r2 buckets create --name example-upload-bucket
    cf r2 buckets create --name example-log-sink-bucket

Wrangler

To create the buckets, run the following Wrangler commands:
    
    
    npx wrangler r2 bucket create example-upload-bucket
    npx wrangler r2 bucket create example-log-sink-bucket

## 3\. Create a queue

Event notifications capture changes to data in `example-upload-bucket`. You will need to create a new queue to receive notifications:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf queues create --queue-name example-event-notification-queue

Save the `queue_id` returned in the output. You will use it in step 8.

Wrangler
    
    
    npx wrangler queues create example-event-notification-queue

## 4\. Create a Worker

Before you enable event notifications for `example-upload-bucket`, you need to create a [consumer Worker](https://developers.cloudflare.com/queues/reference/how-queues-works/#create-a-consumer-worker) to receive the notifications.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a new Worker project with `cf init`:
    
    
    cf init consumer-worker

Wrangler

Create a new Worker with C3 (`create-cloudflare` CLI). [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare) is a command-line tool designed to help you set up and deploy new applications, including Workers, to Cloudflare.

npmyarnpnpm
    
    
    npm create cloudflare@latest -- consumer-worker
    
    
    yarn create cloudflare consumer-worker
    
    
    pnpm create cloudflare@latest consumer-worker

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



Then, move into your newly created directory:
    
    
    cd consumer-worker

## 5\. Configure your Worker

In your Worker configuration, add a queue consumer and an R2 bucket binding. The queues consumer bindings will register your Worker as a consumer of your future event notifications and the R2 bucket bindings will allow your Worker to access your R2 bucket.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, triggers } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "event-notification-writer",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	compatibilityFlags: ["nodejs_compat"],
    	env: {
    		LOG_SINK: bindings.r2({ name: "example-log-sink-bucket" }),
    	},
    	triggers: [
    		triggers.queue({
    			name: "example-event-notification-queue",
    			maxBatchSize: 100,
    			maxBatchTimeout: 5,
    		}),
    	],
    },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "event-notification-writer",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-08",
    	"compatibility_flags": [
    		"nodejs_compat"
    	],
    	"queues": {
    		"consumers": [
    			{
    				"queue": "example-event-notification-queue",
    				"max_batch_size": 100,
    				"max_batch_timeout": 5
    			}
    		]
    	},
    	"r2_buckets": [
    		{
    			"binding": "LOG_SINK",
    			"bucket_name": "example-log-sink-bucket"
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "event-notification-writer"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-08"
    compatibility_flags = [ "nodejs_compat" ]
    
    [[queues.consumers]]
    queue = "example-event-notification-queue"
    max_batch_size = 100
    max_batch_timeout = 5
    
    [[r2_buckets]]
    binding = "LOG_SINK"
    bucket_name = "example-log-sink-bucket"

## 6\. Write event notification messages to R2

Add a [`queue` handler](https://developers.cloudflare.com/queues/configuration/javascript-apis/#consumer) to `src/index.ts` to handle writing batches of notifications to our log sink bucket (you do not need a [fetch handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/)):

src/index.jsjs
    
    
    export default {
    	async queue(batch, env) {
    		const batchId = new Date().toISOString().replace(/[:.]/g, "-");
    		const fileName = `upload-logs-${batchId}.json`;
    
    		// Serialize the entire batch of messages to JSON
    		const fileContent = new TextEncoder().encode(
    			JSON.stringify(batch.messages),
    		);
    
    		// Write the batch of messages to R2
    		await env.LOG_SINK.put(fileName, fileContent, {
    			httpMetadata: {
    				contentType: "application/json",
    			},
    		});
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	LOG_SINK: R2Bucket;
    }
    
    export default {
    	async queue(batch, env): Promise<void> {
    		const batchId = new Date().toISOString().replace(/[:.]/g, "-");
    		const fileName = `upload-logs-${batchId}.json`;
    
    		// Serialize the entire batch of messages to JSON
    		const fileContent = new TextEncoder().encode(
    			JSON.stringify(batch.messages),
    		);
    
    		// Write the batch of messages to R2
    		await env.LOG_SINK.put(fileName, fileContent, {
    			httpMetadata: {
    				contentType: "application/json",
    			},
    		});
    	},
    } satisfies ExportedHandler<Env>;

## 7\. Deploy your Worker

Deploy your consumer Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## 8\. Enable event notifications

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Now that your consumer Worker is deployed, enable event notifications on `example-upload-bucket` using [`cf r2 buckets event-notifications create`](https://developers.cloudflare.com/r2/reference/cli-commands/#cf-r2-buckets-event-notifications-create) and the `<QUEUE_ID>` from step 3:
    
    
    cf r2 buckets event-notifications create <QUEUE_ID> \
      --bucket-name example-upload-bucket \
      --rules '[{"actions":["PutObject","CopyObject","CompleteMultipartUpload"]}]'

Wrangler

Now that you have your consumer Worker ready to handle incoming event notification messages, you need to enable event notifications with the [`wrangler r2 bucket notification create` command](https://developers.cloudflare.com/workers/wrangler/commands/r2/#r2-bucket-notification-create) for `example-upload-bucket`:
    
    
    npx wrangler r2 bucket notification create example-upload-bucket --event-type object-create --queue example-event-notification-queue

## 9\. Test

Now you can test the full end-to-end flow by uploading an object to `example-upload-bucket` in the Cloudflare dashboard. After you have uploaded an object, logs will appear in `example-log-sink-bucket` in a few seconds.

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/tutorials/upload-logs-event-notifications.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
