---
url: https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/examples/kv/
title: Use KV API \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:56.895228+00:00
---

# Use KV API · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/examples/kv/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /…

Features[Function calling](https://developers.cloudflare.com/workers-ai/features/function-calling/)[Embedded](https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/)

  4. /Examples
  5. /Use KV API



# Use KV API

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesWorker codeVerify results

Interacting with persistent storage to retrieve or store information enables powerful use cases.

In this example we show how embedded function calling can interact with other resources on the Cloudflare Developer Platform with a few lines of code.

## Prerequisites

For this example to work, you need to provision a [KV](https://developers.cloudflare.com/kv/) namespace first. To do so, follow the [KV - Get started](https://developers.cloudflare.com/kv/get-started/) guide.

Update your Worker configuration file to include both the `AI` and `KV` bindings:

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
    		AI: bindings.ai({ dev: { remote: true } }),
    		KV: bindings.kv(),
    	},
    },
    });

Wrangler
    
    
    {
    	"ai": {
    		"binding": "AI"
    	},
    	"kv_namespaces": [
    		{
    			"binding": "KV",
    			"id": "<NAMESPACE_ID>"
    		}
    	]
    }
    
    
    [ai]
    binding = "AI"
    
    [[kv_namespaces]]
    binding = "KV"
    id = "<NAMESPACE_ID>"

## Worker code

src/index.jsjs
    
    
    import { runWithTools } from "@cloudflare/ai-utils";
    
    export default {
    	async fetch(request, env, ctx) {
    		// Define function
    		const updateKvValue = async ({ key, value }) => {
    			const response = await env.KV.put(key, value);
    			return `Successfully updated key-value pair in database: ${response}`;
    		};
    
    		// Run AI inference with function calling
    		const response = await runWithTools(
    			env.AI,
    			"@hf/nousresearch/hermes-2-pro-mistral-7b",
    			{
    				messages: [
    					{ role: "system", content: "Put user given values in KV" },
    					{ role: "user", content: "Set the value of banana to yellow." },
    				],
    				tools: [
    					{
    						name: "KV update",
    						description: "Update a key-value pair in the database",
    						parameters: {
    							type: "object",
    							properties: {
    								key: {
    									type: "string",
    									description: "The key to update",
    								},
    								value: {
    									type: "string",
    									description: "The value to update",
    								},
    							},
    							required: ["key", "value"],
    						},
    						function: updateKvValue,
    					},
    				],
    			},
    		);
    		return new Response(JSON.stringify(response));
    	},
    };

src/index.tsts
    
    
    import { runWithTools } from "@cloudflare/ai-utils";
    
    type Env = {
    	AI: Ai;
    	KV: KVNamespace;
    };
    
    export default {
    	async fetch(request, env, ctx) {
    		// Define function
    		const updateKvValue = async ({
    			key,
    			value,
    		}: {
    			key: string;
    			value: string;
    		}) => {
    			const response = await env.KV.put(key, value);
    			return `Successfully updated key-value pair in database: ${response}`;
    		};
    
    		// Run AI inference with function calling
    		const response = await runWithTools(
    			env.AI,
    			"@hf/nousresearch/hermes-2-pro-mistral-7b",
    			{
    				messages: [
    					{ role: "system", content: "Put user given values in KV" },
    					{ role: "user", content: "Set the value of banana to yellow." },
    				],
    				tools: [
    					{
    						name: "KV update",
    						description: "Update a key-value pair in the database",
    						parameters: {
    							type: "object",
    							properties: {
    								key: {
    									type: "string",
    									description: "The key to update",
    								},
    								value: {
    									type: "string",
    									description: "The value to update",
    								},
    							},
    							required: ["key", "value"],
    						},
    						function: updateKvValue,
    					},
    				],
    			},
    		);
    		return new Response(JSON.stringify(response));
    	},
    } satisfies ExportedHandler<Env>;

## Verify results

To verify the results locally, run the following command:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

List your local namespaces to find the namespace ID, then read the key from local development state:
    
    
    cf kv namespaces list --local
    cf kv keys get banana --namespace-id <NAMESPACE_ID> --text --local

`cf` operates on remote Cloudflare resources by default, so pass `--local` to read from your local development state and `--text` to decode the value as UTF-8 text.

Wrangler
    
    
    npx wrangler kv key get banana --binding KV --local

[PreviousTools based on OpenAPI Spec](https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/examples/openapi/)[NextAPI Reference](https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/api-reference/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/features/function-calling/embedded/examples/kv.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
