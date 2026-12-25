---
url: https://developers.cloudflare.com/workers-ai/features/function-calling/
title: Function calling \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-25T08:45:44.200021+00:00
---

# Function calling · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/features/function-calling/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /Features
  4. /Function calling



# Function calling

Last updated Dec 24, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow can I use function calling?What models support function calling?

Function calling enables people to take Large Language Models (LLMs) and use the model response to execute functions or interact with external APIs. The developer usually defines a set of functions and the required input schema for each function, which we call `tools`. The model then intelligently understands when it needs to do a tool call, and it returns a JSON output which the user needs to feed to another function or API.

In essence, function calling allows you to perform actions with LLMs by executing code or making additional API calls.

## How can I use function calling?

Workers AI has [embedded function calling](https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/) which allows you to execute function code alongside your inference calls. We have a package called [`@cloudflare/ai-utils` ↗︎](https://www.npmjs.com/package/@cloudflare/ai-utils) to help facilitate this, which we have open-sourced on [GitHub ↗︎](https://github.com/cloudflare/ai-utils).

For industry-standard function calling, take a look at the documentation on [Traditional Function Calling](https://developers.cloudflare.com/workers-ai/features/function-calling/traditional/).

To show you the value of embedded function calling, take a look at the example below that compares traditional function calling with embedded function calling. Embedded function calling allowed us to cut down the lines of code from 77 to 31.
    
    
    # The ai-utils package enables embedded function calling
    npm i @cloudflare/ai-utils

Embedded function calling examplejs
    
    
    import {
    	createToolsFromOpenAPISpec,
    	runWithTools,
    	autoTrimTools,
    } from "@cloudflare/ai-utils";
    
    export default {
    	async fetch(request, env, ctx) {
    		const response = await runWithTools(
    			env.AI,
    			"@cf/ibm-granite/granite-4.0-h-micro",
    			{
    				messages: [{ role: "user", content: "Who is Cloudflare on GitHub?" }],
    				tools: [
    					// You can pass the OpenAPI spec link or contents directly
    					...(await createToolsFromOpenAPISpec(
    						"https://gist.githubusercontent.com/mchenco/fd8f20c8f06d50af40b94b0671273dc1/raw/f9d4b5cd5944cc32d6b34cad0406d96fd3acaca6/partial_api.github.com.json",
    						{
    							overrides: [
    								{
    									// for all requests on *.github.com, we'll need to add a User-Agent.
    									matcher: ({ url, method }) => {
    										return url.hostname === "api.github.com";
    									},
    									values: {
    										headers: {
    											"User-Agent":
    												"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/112.0.0.0 Safari/537.36",
    										},
    									},
    								},
    							],
    						},
    					)),
    				],
    			},
    		).then((response) => {
    			return response;
    		});
    
    		return new Response(JSON.stringify(response));
    	},
    };

Traditional function calling examplejs
    
    
    export default {
    	async fetch(request, env, ctx) {
    		const response = await env.AI.run(
    			"@cf/google/gemma-4-26b-a4b-it",
    			{
    				messages: [{ role: "user", content: "Who is Cloudflare on GitHub?" }],
    				tools: [
    					{
    						type: "function",
    						function: {
    							name: "getGithubUser",
    							description:
    								"Provides publicly available information about someone with a GitHub account.",
    							parameters: {
    								type: "object",
    								properties: {
    									username: {
    										type: "string",
    										description: "The handle for the GitHub user account.",
    									},
    								},
    								required: ["username"],
    							},
    						},
    					},
    				],
    			},
    		);
    
    		const selected_tool = response.choices[0].message.tool_calls?.[0];
    		if (!selected_tool) {
    			return Response.json(response);
    		}
    		let res;
    
    		if (selected_tool.function.name === "getGithubUser") {
    			try {
    				const { username } = JSON.parse(selected_tool.function.arguments);
    				const url = `https://api.github.com/users/${username}`;
    				res = await fetch(url, {
    					headers: {
    						// GitHub API requires a User-Agent header
    						"User-Agent":
    							"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/112.0.0.0 Safari/537.36",
    					},
    				}).then((res) => res.json());
    			} catch (error) {
    				return error;
    			}
    		}
    
    		const finalResponse = await env.AI.run(
    			"@cf/google/gemma-4-26b-a4b-it",
    			{
    				messages: [
    					{
    						role: "user",
    						content: "Who is Cloudflare on GitHub?",
    					},
    					{
    						role: "assistant",
    						tool_calls: [selected_tool],
    					},
    					{
    						role: "tool",
    						tool_call_id: selected_tool.id,
    						content: JSON.stringify(res),
    					},
    				],
    				tools: [
    					{
    						type: "function",
    						function: {
    							name: "getGithubUser",
    							description:
    								"Provides publicly available information about someone with a GitHub account.",
    							parameters: {
    								type: "object",
    								properties: {
    									username: {
    										type: "string",
    										description: "The handle for the GitHub user account.",
    									},
    								},
    								required: ["username"],
    							},
    						},
    					},
    				],
    			},
    		);
    		return new Response(JSON.stringify(finalResponse));
    	},
    };

## What models support function calling?

There are open-source models which have been fine-tuned to do function calling. When browsing our [model catalog](https://developers.cloudflare.com/workers-ai/models/), look for models with the function calling property beside it. For example, [@cf/google/gemma-4-26b-a4b-it](https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/) supports function calling. For embedded function calling with `@cloudflare/ai-utils`, use a model that returns the top-level `tool_calls` output shape, such as [@cf/ibm-granite/granite-4.0-h-micro](https://developers.cloudflare.com/workers-ai/models/granite-4.0-h-micro/).

[PreviousREST API](https://developers.cloudflare.com/workers-ai/features/batch-api/rest-api/)[NextOverview](https://developers.cloudflare.com/workers-ai/features/function-calling/embedded/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/features/function-calling/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
