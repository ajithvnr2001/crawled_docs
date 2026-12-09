---
url: https://developers.cloudflare.com/workflows/examples/backup-d1/
title: Export and save D1 database \u00b7 Cloudflare Workflows docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:43.832479+00:00
---

# Export and save D1 database · Cloudflare Workflows docs

> Source: https://developers.cloudflare.com/workflows/examples/backup-d1/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workflows](https://developers.cloudflare.com/workflows/)
  3. /Examples
  4. /Export and save D1 database



# Export and save D1 database

Export a D1 database into R2 storage with Workflows

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

In this example, we implement a Workflow that runs on a schedule using `schedules` on the Workflow configuration. That Workflow initiates a backup for a D1 database using the REST API, and then stores the SQL dump in an [R2](https://developers.cloudflare.com/r2/) bucket.

When the Workflow is triggered, it fetches the REST API to initiate an export job for a specific database. Then it fetches the same endpoint to check if the backup job is ready and the SQL dump is available to download.

As shown in this example, Workflows handles both the responses and failures, thereby removing the burden from the developer. Workflows retries the following steps:

  * API calls until it gets a successful response
  * Fetching the backup from the URL provided
  * Saving the file to [R2](https://developers.cloudflare.com/r2)



The Workflow can run until the backup file is ready, handling all of the possible conditions until it is completed.

This example provides simplified steps for backing up a [D1](https://developers.cloudflare.com/d1) database to help you understand the possibilities of Workflows. In every step, it uses the [default](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying) sleeping and retrying configuration. In a real-world scenario, more steps and additional logic would likely be needed.
    
    
    import {
    	WorkflowEntrypoint,
    	WorkflowStep,
    	WorkflowEvent,
    } from "cloudflare:workers";
    
    // We are using R2 to store the D1 backup
    type Env = {
    	BACKUP_WORKFLOW: Workflow;
    	D1_REST_API_TOKEN: string;
    	BACKUP_BUCKET: R2Bucket;
    	ACCOUNT_ID: string;
    	DATABASE_ID: string;
    };
    
    // Workflow logic
    export class backupWorkflow extends WorkflowEntrypoint<Env> {
    	async run(_event: WorkflowEvent<unknown>, step: WorkflowStep) {
    		const accountId = this.env.ACCOUNT_ID;
    		const databaseId = this.env.DATABASE_ID;
    
    		const url = `https://api.cloudflare.com/client/v4/accounts/${accountId}/d1/database/${databaseId}/export`;
    		const method = "POST";
    		const headers = new Headers();
    		headers.append("Content-Type", "application/json");
    		headers.append("Authorization", `Bearer ${this.env.D1_REST_API_TOKEN}`);
    
    		const bookmark = await step.do(
    			`Starting backup for ${databaseId}`,
    			async () => {
    				const payload = { output_format: "polling" };
    
    				const res = await fetch(url, {
    					method,
    					headers,
    					body: JSON.stringify(payload),
    				});
    				const { result } = (await res.json()) as any;
    
    				// If we don't get `at_bookmark` we throw to retry the step
    				if (!result?.at_bookmark) throw new Error("Missing `at_bookmark`");
    
    				return result.at_bookmark;
    			},
    		);
    
    		await step.do("Check backup status and store it on R2", async () => {
    			const payload = { current_bookmark: bookmark };
    
    			const res = await fetch(url, {
    				method,
    				headers,
    				body: JSON.stringify(payload),
    			});
    			const { result } = (await res.json()) as any;
    
    			// The endpoint sends `signed_url` when the backup is ready to download.
    			// If we don't get `signed_url` we throw to retry the step.
    			if (!result?.signed_url) throw new Error("Missing `signed_url`");
    
    			const dumpResponse = await fetch(result.signed_url);
    			if (!dumpResponse.ok) throw new Error("Failed to fetch dump file");
    
    			// Finally, stream the file directly to R2
    			await this.env.BACKUP_BUCKET.put(result.filename, dumpResponse.body);
    		});
    	}
    }
    
    export default {
    	async fetch(req: Request, env: Env): Promise<Response> {
    		return new Response("Not found", { status: 404 });
    	},
    };

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Here is a minimal `package.json`. `cf dev`, `cf build`, and `cf deploy` use a Cloudflare build tool that is installed in your project. This example uses Wrangler. For more information, refer to [How `cf` runs your project](https://developers.cloudflare.com/cf/projects/#how-cf-runs-your-project).
    
    
    {
    	"type": "module",
    	"devDependencies": {
    		"cf": "latest",
    		"wrangler": "latest"
    	}
    }

Wrangler

Here is a minimal `package.json`:
    
    
    {
    	"devDependencies": {
    		"wrangler": "^3.99.0"
    	}
    }

Create `D1_REST_API_TOKEN` as a [secret](https://developers.cloudflare.com/workers/configuration/secrets/) with permission to export the target D1 database.

Here is the configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, exports } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "backup-d1",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-09",
    	compatibilityFlags: ["nodejs_compat"],
    	exports: {
    		backupWorkflow: exports.workflow({
    			name: "backup-workflow",
    			schedules: ["0 0 * * *"],
    		}),
    	},
    	env: {
    		ACCOUNT_ID: bindings.text("account-id"),
    		DATABASE_ID: bindings.text("database-id"),
    		D1_REST_API_TOKEN: bindings.secret(),
    		BACKUP_BUCKET: bindings.r2({
    			name: "d1-backups",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "backup-d1",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-09",
    	"compatibility_flags": [
    		"nodejs_compat"
    	],
    	"vars": {
    		"ACCOUNT_ID": "account-id",
    		"DATABASE_ID": "database-id"
    	},
    	"workflows": [
    		{
    			"name": "backup-workflow",
    			"binding": "BACKUP_WORKFLOW",
    			"class_name": "backupWorkflow",
    			"schedules": ["0 0 * * *"]
    		}
    	],
    	"r2_buckets": [
    		{
    			"binding": "BACKUP_BUCKET",
    			"bucket_name": "d1-backups"
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "backup-d1"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-09"
    compatibility_flags = [ "nodejs_compat" ]
    
    [vars]
    ACCOUNT_ID = "account-id"
    DATABASE_ID = "database-id"
    
    [[workflows]]
    name = "backup-workflow"
    binding = "BACKUP_WORKFLOW"
    class_name = "backupWorkflow"
    schedules = [ "0 0 * * *" ]
    
    [[r2_buckets]]
    binding = "BACKUP_BUCKET"
    bucket_name = "d1-backups"

Scheduled instances include the matching cron expression and scheduled trigger time on `event.schedule`.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Each scheduled run creates a new Workflow instance automatically once deployed with `cf deploy`.

Wrangler

Each scheduled run creates a new Workflow instance automatically. Use the latest Wrangler release when configuring Workflow schedules. If your local Wrangler schema does not recognize `schedules` yet, update Wrangler before deploying.

[PreviousVideos](https://developers.cloudflare.com/workflows/videos/)[NextHuman-in-the-Loop Image Tagging with waitForEvent](https://developers.cloudflare.com/workflows/examples/wait-for-event/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workflows/examples/backup-d1.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
