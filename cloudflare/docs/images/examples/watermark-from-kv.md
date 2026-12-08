---
url: https://developers.cloudflare.com/images/examples/watermark-from-kv/
title: Watermarks \u00b7 Cloudflare Images docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:45.956909+00:00
---

# Watermarks · Cloudflare Images docs

> Source: https://developers.cloudflare.com/images/examples/watermark-from-kv/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Images](https://developers.cloudflare.com/images/)
  3. /[Examples](https://developers.cloudflare.com/images/examples/)
  4. /Watermarks



# Watermarks

Draw a watermark from KV on an image from R2

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Bind the R2 bucket for your source image, the KV namespace for your watermark, and Images. Enable [Workers Cache](https://developers.cloudflare.com/workers/cache/) so repeat requests for the same watermarked image are served from cache without rerunning the Worker or re-transforming the image:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	entrypoint,
    	env: {
    		BUCKET: bindings.r2({ name: "<R2_BUCKET_NAME>" }),
    		NAMESPACE: bindings.kv({ id: "<KV_NAMESPACE_ID>" }),
    		IMAGES: bindings.images(),
    	},
    	cache: {
    		enabled: true,
    	},
    },
    });

Wrangler
    
    
    {
    	"cache": {
    		"enabled": true,
    	},
    	"r2_buckets": [{ "binding": "BUCKET", "bucket_name": "<R2_BUCKET_NAME>" }],
    	"kv_namespaces": [{ "binding": "NAMESPACE", "id": "<KV_NAMESPACE_ID>" }],
    	"images": { "binding": "IMAGES" },
    }
    
    
    [cache]
    enabled = true
    
    [[r2_buckets]]
    binding = "BUCKET"
    bucket_name = "<R2_BUCKET_NAME>"
    
    [[kv_namespaces]]
    binding = "NAMESPACE"
    id = "<KV_NAMESPACE_ID>"
    
    [images]
    binding = "IMAGES"

Replace `<R2_BUCKET_NAME>` and `<KV_NAMESPACE_ID>` with your resource values. Store the source image as `my-source-image` in R2 and the watermark as `my-watermark` in KV, or update the key names in the handler.

Then set `Cache-Control` headers on your response to control the cache lifetime:
    
    
    export default {
    	async fetch(request, env) {
    		const watermarkKey = "my-watermark";
    		const sourceKey = "my-source-image";
    
    		const watermark = await env.NAMESPACE.get(watermarkKey, "stream");
    		const source = await env.BUCKET.get(sourceKey);
    
    		if (!watermark || !source) {
    			return new Response("Not found", { status: 404 });
    		}
    
    		const result = await env.IMAGES.input(source.body)
    			.draw(watermark)
    			.output({ format: "image/jpeg" });
    
    		const response = result.response();
    
    		return new Response(response.body, {
    			headers: {
    				...Object.fromEntries(response.headers),
    				"Cache-Control": "public, max-age=3600, stale-while-revalidate=86400",
    			},
    		});
    	},
    };
    
    
    interface Env {
    	BUCKET: R2Bucket;
    	NAMESPACE: KVNamespace;
    	IMAGES: ImagesBinding;
    }
    export default {
    	async fetch(request, env): Promise<Response> {
    		const watermarkKey = "my-watermark";
    		const sourceKey = "my-source-image";
    
    		const watermark = await env.NAMESPACE.get(watermarkKey, "stream");
    		const source = await env.BUCKET.get(sourceKey);
    
    		if (!watermark || !source) {
    			return new Response("Not found", { status: 404 });
    		}
    
    		const result = await env.IMAGES.input(source.body)
    			.draw(watermark)
    			.output({ format: "image/jpeg" });
    
    		const response = result.response();
    
    		return new Response(response.body, {
    			headers: {
    				...Object.fromEntries(response.headers),
    				"Cache-Control": "public, max-age=3600, stale-while-revalidate=86400",
    			},
    		});
    	},
    } satisfies ExportedHandler<Env>;

To verify that Images draws the watermark, deploy the Worker or [use a remote Images binding during local development](https://developers.cloudflare.com/images/optimization/binding/#interact-with-your-images-binding-locally). The offline simulation does not reproduce the compositing in this example.

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/images/examples/watermark-from-kv.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
