---
url: https://developers.cloudflare.com/workers-ai/features/batch-api/workers-binding/
title: Workers Binding \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:56.854444+00:00
---

# Workers Binding · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/features/batch-api/workers-binding/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /…

Features

  4. /[Asynchronous Batch API](https://developers.cloudflare.com/workers-ai/features/batch-api/)
  5. /Workers Binding



# Workers Binding

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSend a Batch request Poll batch status

You can use [Workers Bindings](https://developers.cloudflare.com/workers-ai/configuration/bindings/) to interact with the Batch API.

## Send a Batch request

Send your initial batch inference request by composing a JSON payload containing an array of individual inference requests and the `queueRequest: true` property (which is what controls queueing behavior).

Note

Ensure that the total payload is under 10 MB.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const embeddings = await env.AI.run(
    			"@cf/baai/bge-m3",
    			{
    				requests: [
    					{
    						query: "This is a story about Cloudflare",
    						contexts: [
    							{
    								text: "This is a story about an orange cloud",
    							},
    							{
    								text: "This is a story about a llama",
    							},
    							{
    								text: "This is a story about a hugging emoji",
    							},
    						],
    					},
    				],
    			},
    			{ queueRequest: true },
    		);
    
    		return Response.json(embeddings);
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	AI: Ai;
    }
    export default {
    	async fetch(request, env): Promise<Response> {
    		const embeddings = await env.AI.run(
    			"@cf/baai/bge-m3",
    			{
    				requests: [
    					{
    						query: "This is a story about Cloudflare",
    						contexts: [
    							{
    								text: "This is a story about an orange cloud",
    							},
    							{
    								text: "This is a story about a llama",
    							},
    							{
    								text: "This is a story about a hugging emoji",
    							},
    						],
    					},
    				],
    			},
    			{ queueRequest: true },
    		);
    
    		return Response.json(embeddings);
    	},
    } satisfies ExportedHandler<Env>;
    
    
    {
    	"status": "queued",
    	"model": "@cf/baai/bge-m3",
    	"request_id": "000-000-000"
    }

You will get a response with the following values:

  * **`status`** : Indicates that your request is queued.
  * **`request_id`** : A unique identifier for the batch request.
  * **`model`** : The model used for the batch inference.



Of these, the `request_id` is important for when you need to poll the batch status.

### Poll batch status

Once your batch request is queued, use the `request_id` to poll for its status. During processing, the API returns a status `queued` or `running` indicating that the request is still in the queue or being processed.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const status = await env.AI.run("@cf/baai/bge-m3", {
    			request_id: "000-000-000",
    		});
    
    		return Response.json(status);
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const status = await env.AI.run("@cf/baai/bge-m3", {
    			request_id: "000-000-000",
    		});
    
    		return Response.json(status);
    	},
    } satisfies ExportedHandler<Env>;
    
    
    {
    	"responses": [
    		{
    			"id": 0,
    			"result": {
    				"response": [
    					{ "id": 0, "score": 0.73974609375 },
    					{ "id": 1, "score": 0.642578125 },
    					{ "id": 2, "score": 0.6220703125 }
    				]
    			},
    			"success": true,
    			"external_reference": "reference-1"
    		}
    	],
    	"usage": { "prompt_tokens": 12, "completion_tokens": 0, "total_tokens": 12 }
    }

When the inference is complete, the API returns a final HTTP status code of `200` along with an array of responses. Each response object corresponds to an individual input prompt, identified by an `id` that maps to the index of the prompt in your original request.

[PreviousOverview](https://developers.cloudflare.com/workers-ai/features/batch-api/)[NextREST API](https://developers.cloudflare.com/workers-ai/features/batch-api/rest-api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/features/batch-api/workers-binding.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
