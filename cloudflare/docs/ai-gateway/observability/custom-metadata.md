---
url: https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/
title: Custom metadata \u00b7 Cloudflare AI Gateway docs
method: scrapling+scrapegraph
fetched_at: 2026-12-25T08:45:46.740452+00:00
---

# Custom metadata · Cloudflare AI Gateway docs

> Source: https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Gateway](https://developers.cloudflare.com/ai-gateway/)
  3. /Observability
  4. /Custom metadata



# Custom metadata

Last updated Dec 24, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewKey FeaturesSupported Metadata TypesReserved metadataImplementations Using cURL Using SDK Using Binding

Custom metadata in AI Gateway allows you to tag requests with user IDs or other identifiers, enabling better tracking and analysis of your requests. Metadata values can be strings, numbers, or booleans, and will appear in your logs, making it easy to search and filter through your data.

## Key Features

  * **Custom Tagging** : Add user IDs, team names, test indicators, and other relevant information to your requests.
  * **Enhanced Logging** : Metadata appears in your logs, allowing for detailed inspection and troubleshooting.
  * **Search and Filter** : Use metadata to efficiently search and filter through logged requests.



Note

AI Gateway saves up to 10 custom metadata entries per request, with a combined size of up to 12,288 bytes (12 KB), measured as the entries' UTF-8 encoded JSON. If a request has more than 10 entries, AI Gateway saves the first 10 and ignores the rest. If the saved entries are larger than 12,288 bytes, AI Gateway removes entries from the end until the rest fit. Keep your custom metadata within both limits to avoid lost data.

Metadata that AI Gateway adds, such as `cf.user_id`, does not count toward either limit.

## Supported Metadata Types

  * String
  * Number
  * Boolean



Note

Objects are not supported as metadata values.

## Reserved metadata

Metadata keys that begin with `cf.` are reserved for metadata added by Cloudflare. Do not send your own `cf.*` metadata keys. AI Gateway removes customer-supplied `cf.*` keys before saving request metadata.

When a request reaches AI Gateway through a custom domain protected by [Cloudflare Access](https://developers.cloudflare.com/ai-gateway/configuration/cloudflare-access/), AI Gateway adds the authenticated Access user ID to request metadata as `cf.user_id`. This value is the verified Access JWT `sub` claim, not the user's email address.

AI Gateway saves `cf.user_id` whenever a valid Access user ID is present. It is added on top of your custom metadata entries and does not replace any of them. Service-token requests and requests without a user subject do not receive `cf.user_id` metadata.

## Implementations

### Using cURL

To include custom metadata in your request using cURL:
    
    
    # Run `wrangler whoami` to get your account ID to replace $CLOUDFLARE_ACCOUNT_ID,
    # and `wrangler auth token` to get an auth token to replace $CLOUDFLARE_API_TOKEN.
    curl -X POST "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/v1/chat/completions" \
      --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
      --header "Content-Type: application/json" \
      --header 'cf-aig-metadata: {"team": "AI", "user": 12345, "test":true}' \
      --data '{"model": "openai/gpt-6.2-sol", "messages": [{"role": "user", "content": "What should I eat for lunch?"}]}'

### Using SDK

To include custom metadata in your request using the OpenAI SDK:
    
    
    import OpenAI from "openai";
    
    export default {
    	async fetch(request, env, ctx) {
    		const openai = new OpenAI({
    			apiKey: env.CLOUDFLARE_API_TOKEN,
    			baseURL: `https://api.cloudflare.com/client/v4/accounts/${env.CLOUDFLARE_ACCOUNT_ID}/ai/v1`,
    		});
    
    		try {
    			const chatCompletion = await openai.chat.completions.create(
    				{
    					model: "openai/gpt-6.2-sol",
    					messages: [{ role: "user", content: "What should I eat for lunch?" }],
    					max_tokens: 512,
    				},
    				{
    					headers: {
    						"cf-aig-metadata": JSON.stringify({
    							user: "JaneDoe",
    							team: 12345,
    							test: true,
    						}),
    					},
    				},
    			);
    
    			const response = chatCompletion.choices[0].message;
    			return new Response(JSON.stringify(response));
    		} catch (e) {
    			console.log(e);
    			return new Response(e);
    		}
    	},
    };
    
    
    import OpenAI from "openai";
    
    export default {
    	async fetch(request, env, ctx) {
    		const openai = new OpenAI({
    			apiKey: env.CLOUDFLARE_API_TOKEN,
    			baseURL: `https://api.cloudflare.com/client/v4/accounts/${env.CLOUDFLARE_ACCOUNT_ID}/ai/v1`,
    		});
    
    		try {
    			const chatCompletion = await openai.chat.completions.create(
    				{
    					model: "openai/gpt-6.2-sol",
    					messages: [{ role: "user", content: "What should I eat for lunch?" }],
    					max_tokens: 512,
    				},
    				{
    					headers: {
    						"cf-aig-metadata": JSON.stringify({
    							user: "JaneDoe",
    							team: 12345,
    							test: true,
    						}),
    					},
    				},
    			);
    
    			const response = chatCompletion.choices[0].message;
    			return new Response(JSON.stringify(response));
    		} catch (e) {
    			console.log(e);
    			return new Response(e);
    		}
    	},
    };

### Using Binding

To include custom metadata in your request using [Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/):
    
    
    export default {
    	async fetch(request, env, ctx) {
    		const aiResp = await env.AI.run(
    			"@cf/google/gemma-4-26b-a4b-it",
    			{ prompt: "What should I eat for lunch?" },
    			{
    				gateway: {
    					id: "gateway_id",
    					metadata: { team: "AI", user: 12345, test: true },
    				},
    			},
    		);
    
    		return new Response(aiResp);
    	},
    };

[PreviousLog classification](https://developers.cloudflare.com/ai-gateway/observability/log-classification/)[NextOpenTelemetry](https://developers.cloudflare.com/ai-gateway/observability/otel-integration/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-gateway/observability/custom-metadata.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
