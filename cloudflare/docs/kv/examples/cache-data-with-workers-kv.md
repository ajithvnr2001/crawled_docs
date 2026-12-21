---
url: https://developers.cloudflare.com/kv/examples/cache-data-with-workers-kv/
title: Cache data with Workers KV \u00b7 Cloudflare Workers KV docs
method: scrapling+scrapegraph
fetched_at: 2026-12-21T08:35:49.414893+00:00
---

# Cache data with Workers KV · Cloudflare Workers KV docs

> Source: https://developers.cloudflare.com/kv/examples/cache-data-with-workers-kv/

  1. [Home](https://developers.cloudflare.com/)
  2. /[KV](https://developers.cloudflare.com/kv/)
  3. /Examples
  4. /Cache data with Workers KV



# Cache data with Workers KV

Cache data or API responses in Workers KV to improve application performance

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCache data in Workers KV from your Worker applicationRelated resources

Workers KV can be used as a persistent, single, global cache accessible from Cloudflare Workers to speed up your application. Data cached in Workers KV is accessible from all other Cloudflare locations as well, and persists until expiry or deletion.

After fetching data from external resources in your Workers application, you can write the data to Workers KV. On subsequent Worker requests (in the same region or in other regions), you can read the cached data from Workers KV instead of calling the external API. This improves your Worker application's performance and resilience while reducing load on external resources.

This example shows how you can cache data in Workers KV and read cached data from Workers KV in a Worker application.

Note

You can also cache data in Workers with the [Cache API](https://developers.cloudflare.com/workers/runtime-apis/cache/). With the Cache API, the contents of the cache do not replicate outside of the originating data center and the cache is ephemeral (can be evicted).

With Workers KV, the data is persisted by default to [central stores](https://developers.cloudflare.com/kv/concepts/how-kv-works/) (or can be set to [expire](https://developers.cloudflare.com/kv/api/write-key-value-pairs/#expiring-keys), and can be accessed from other Cloudflare locations.

## Cache data in Workers KV from your Worker application

In the following `index.ts` file, the Worker fetches data from an external server and caches the response in Workers KV. If the data is already cached in Workers KV, the Worker reads the cached data from Workers KV instead of calling the external API.

src/index.jsjs
    
    
    export default {
    	async fetch(request, env, ctx) {
    		const EXPIRATION_TTL = 60; // Cache expiration in seconds (the minimum KV allows)
    		const url = "https://example.com";
    		const cacheKey = "cache-json-example";
    
    		// Try to get data from KV cache first
    		let data = await env.CACHE_KV.get(cacheKey, { type: "json" });
    		let fromCache = true;
    
    		// If data is not in cache, fetch it from example.com
    		if (!data) {
    			console.log("Cache miss. Fetching fresh data from example.com");
    			fromCache = false;
    
    			// In this example, we are fetching HTML content but it can also be API responses or any other data
    			const response = await fetch(url);
    			const htmlData = await response.text();
    
    			// In this example, we are converting HTML to JSON to demonstrate caching JSON data with Workers KV
    			// You could cache any type of data, or even cache the HTML data directly
    			data = helperConvertToJSON(htmlData);
    			// The expirationTtl option is used to set the expiration time for the cache entry (in seconds), otherwise it will be stored indefinitely
    			await env.CACHE_KV.put(cacheKey, JSON.stringify(data), {
    				expirationTtl: EXPIRATION_TTL,
    			});
    		}
    
    		// Return the appropriate response format
    		return new Response(
    			JSON.stringify({
    				data,
    				fromCache,
    			}),
    			{
    				headers: { "Content-Type": "application/json" },
    			},
    		);
    	},
    };
    
    // Helper function to convert HTML to JSON
    function helperConvertToJSON(html) {
    	// Parse HTML and extract relevant data
    	const title = helperExtractTitle(html);
    	const content = helperExtractContent(html);
    	const lastUpdated = new Date().toISOString();
    
    	return { title, content, lastUpdated };
    }
    
    // Helper function to extract title from HTML
    function helperExtractTitle(html) {
    	const titleMatch = html.match(/<title>(.*?)<\/title>/i);
    	return titleMatch ? titleMatch[1] : "No title found";
    }
    
    // Helper function to extract content from HTML
    function helperExtractContent(html) {
    	const bodyMatch = html.match(/<body>(.*?)<\/body>/is);
    	if (!bodyMatch) return "No content found";
    
    	// Strip HTML tags for a simple text representation
    	const textContent = bodyMatch[1]
    		.replace(/<[^>]*>/g, " ")
    		.replace(/\s+/g, " ")
    		.trim();
    
    	return textContent;
    }

src/index.tsts
    
    
    interface Env {
      CACHE_KV: KVNamespace;
    }
    
    export default {
      async fetch(request, env, ctx): Promise<Response> {
    
         const EXPIRATION_TTL = 60; // Cache expiration in seconds (the minimum KV allows)
        const url = 'https://example.com';
        const cacheKey = "cache-json-example";
    
        // Try to get data from KV cache first
        let data = await env.CACHE_KV.get(cacheKey, { type: 'json' });
        let fromCache = true;
    
        // If data is not in cache, fetch it from example.com
        if (!data) {
          console.log('Cache miss. Fetching fresh data from example.com');
          fromCache = false;
    
        		// In this example, we are fetching HTML content but it can also be API responses or any other data
          const response = await fetch(url);
        		const htmlData = await response.text();
    
        		// In this example, we are converting HTML to JSON to demonstrate caching JSON data with Workers KV
        		// You could cache any type of data, or even cache the HTML data directly
        		data = helperConvertToJSON(htmlData);
        		// The expirationTtl option is used to set the expiration time for the cache entry (in seconds), otherwise it will be stored indefinitely
        		await env.CACHE_KV.put(cacheKey, JSON.stringify(data), { expirationTtl: EXPIRATION_TTL });
        }
    
        // Return the appropriate response format
        	return new Response(JSON.stringify({
        		data,
        		fromCache
        	}), {
        		headers: { 'Content-Type': 'application/json' }
        	});
    
    }
    } satisfies ExportedHandler<Env>;
    
    // Helper function to convert HTML to JSON
    function helperConvertToJSON(html: string) {
    // Parse HTML and extract relevant data
    const title = helperExtractTitle(html);
    const content = helperExtractContent(html);
    const lastUpdated = new Date().toISOString();
    
        return { title, content, lastUpdated };
    
    }
    
    // Helper function to extract title from HTML
    function helperExtractTitle(html: string) {
    const titleMatch = html.match(/<title>(.*?)<\/title>/i);
    return titleMatch ? titleMatch[1] : 'No title found';
    }
    
    // Helper function to extract content from HTML
    function helperExtractContent(html: string) {
    const bodyMatch = html.match(/<body>(.*?)<\/body>/is);
    if (!bodyMatch) return 'No content found';
    
        // Strip HTML tags for a simple text representation
        const textContent = bodyMatch[1].replace(/<[^>]*>/g, ' ')
        	.replace(/\s+/g, ' ')
        	.trim();
    
        return textContent;
    
    }

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "<ENTER_WORKER_NAME>",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-21",
      	observability: {
      		enabled: true,
      	},
      	env: {
      		CACHE_KV: bindings.kv({ id: "<YOUR_BINDING_ID>" }),
      	},
      },
    });

Wrangler
    
    
    {
    	"$schema": "node_modules/wrangler/config-schema.json",
    	"name": "<ENTER_WORKER_NAME>",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-21",
    	"observability": {
    		"enabled": true
    	},
    	"kv_namespaces": [
    		{
    			"binding": "CACHE_KV",
    			"id": "<YOUR_BINDING_ID>"
    		}
    	]
    }
    
    
    "$schema" = "node_modules/wrangler/config-schema.json"
    name = "<ENTER_WORKER_NAME>"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-21"
    
    [observability]
    enabled = true
    
    [[kv_namespaces]]
    binding = "CACHE_KV"
    id = "<YOUR_BINDING_ID>"

This code snippet demonstrates how to read and update cached data in Workers KV from your Worker. If the data is not in the Workers KV cache, the Worker fetches the data from an external server and caches it in Workers KV.

In this example, we convert HTML to JSON to demonstrate how to cache JSON data with Workers KV, but any type of data can be cached in Workers KV. For instance, you could cache API responses, HTML content, or any other data that you want to persist across requests.

## Related resources

  * [Rust support in Workers](https://developers.cloudflare.com/workers/languages/rust/).
  * [Using KV in Workers](https://developers.cloudflare.com/kv/get-started/).



[PreviousBuild a distributed configuration store](https://developers.cloudflare.com/kv/examples/distributed-configuration-with-workers-kv/)[NextRoute requests across various web servers](https://developers.cloudflare.com/kv/examples/routing-with-workers-kv/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/kv/examples/cache-data-with-workers-kv.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
