---
url: https://developers.cloudflare.com/r2/get-started/workers-api/
title: Workers API \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:03.377897+00:00
---

# Workers API · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/get-started/workers-api/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /[Get started](https://developers.cloudflare.com/r2/get-started/)
  4. /Workers API



# Workers API

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Create a bucket2\. Create a Worker with an R2 binding3\. Read and write objects4\. Test and deployNext steps

[Workers](https://developers.cloudflare.com/workers/) let you run code at the edge. When you bind an R2 bucket to a Worker, you can read and write objects directly using the [Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/).

## 1\. Create a bucket

A bucket stores your objects in R2. To create a new R2 bucket:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Log in to your Cloudflare account:
         
         cf auth login

  2. Create a bucket named `my-bucket`:
         
         cf r2 buckets create --name my-bucket

  3. Verify the bucket was created:
         
         cf r2 buckets list




Wrangler

  1. Log in to your Cloudflare account:
         
         npx wrangler login

  2. Create a bucket named `my-bucket`:
         
         npx wrangler r2 bucket create my-bucket

If prompted, select the account you want to create the bucket in.

  3. Verify the bucket was created:
         
         npx wrangler r2 bucket list




  1. In the Cloudflare dashboard, go to **R2 object storage**.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/overview)
  2. Select **Create bucket**.

  3. Enter a name for your bucket.

  4. Select a [location](https://developers.cloudflare.com/r2/reference/data-location/) for your bucket and a [default storage class](https://developers.cloudflare.com/r2/buckets/storage-classes/).

  5. Select **Create bucket**.




## 2\. Create a Worker with an R2 binding

  1. Create a new Worker project:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf init r2-worker

Wrangler

npmyarnpnpm
         
         npm create cloudflare@latest -- r2-worker
         
         yarn create cloudflare r2-worker
         
         pnpm create cloudflare@latest r2-worker

When prompted, select **Hello World example** and **JavaScript** (or TypeScript) as your template.

  2. Move into the project directory:
         
         cd r2-worker

  3. Add an R2 binding to your Worker configuration. Replace `my-bucket` with your bucket name:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { bindings, defineConfig } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "r2-worker",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-08",
         		env: {
         			MY_BUCKET: bindings.r2({ name: "my-bucket" }),
         		},
         	},
         });

Wrangler
         
         {
           "r2_buckets": [
             {
               "binding": "MY_BUCKET",
               "bucket_name": "my-bucket"
             }
           ]
         }
         
         [[r2_buckets]]
         binding = "MY_BUCKET"
         bucket_name = "my-bucket"

  4. (Optional) If you are using TypeScript, regenerate types:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf workers types

Wrangler

npmyarnpnpm
         
         npx wrangler types
         
         yarn wrangler types
         
         pnpm wrangler types




## 3\. Read and write objects

Use the binding to interact with your bucket. This example stores and retrieves objects based on the URL path:

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		// Get the object key from the URL path
    		// For example: /images/cat.png -> images/cat.png
    		const url = new URL(request.url);
    		const key = url.pathname.slice(1);
    
    		// PUT: Store the request body in R2
    		if (request.method === "PUT") {
    			await env.MY_BUCKET.put(key, request.body);
    			return new Response(`Put ${key} successfully!`);
    		}
    
    		// GET: Retrieve the object from R2
    		const object = await env.MY_BUCKET.get(key);
    		if (object === null) {
    			return new Response("Object not found", { status: 404 });
    		}
    		return new Response(object.body);
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		// Get the object key from the URL path
    		// For example: /images/cat.png -> images/cat.png
    		const url = new URL(request.url);
    		const key = url.pathname.slice(1);
    
    		// PUT: Store the request body in R2
    		if (request.method === "PUT") {
    			await env.MY_BUCKET.put(key, request.body);
    			return new Response(`Put ${key} successfully!`);
    		}
    
    		// GET: Retrieve the object from R2
    		const object = await env.MY_BUCKET.get(key);
    		if (object === null) {
    			return new Response("Object not found", { status: 404 });
    		}
    		return new Response(object.body);
    	},
    } satisfies ExportedHandler<Env>;

## 4\. Test and deploy

  1. Test your Worker locally:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf dev

Wrangler

npmyarnpnpm
         
         npx wrangler dev
         
         yarn wrangler dev
         
         pnpm wrangler dev

Local development

By default, `cf dev` and `wrangler dev` use a local R2 simulation. Objects you store during development exist only on your machine (in `.cloudflare/state` for `cf dev`, or `.wrangler/state` for `wrangler dev`) and do not affect your production bucket.

To connect to your real R2 bucket during development, add `dev: { remote: true }` to `bindings.r2()` in `cloudflare.config.ts`, or `"remote": true` to your R2 binding in your Wrangler configuration file. Refer to [R2 local development](https://developers.cloudflare.com/r2/local-development/) for local data, HTTP endpoints, and remote binding setup.

  2. Once the dev server is running, test storing and retrieving objects:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         # Store an object
         curl -X PUT http://localhost:5173/my-file.txt -d 'Hello, R2!'
         
         # Retrieve the object
         curl http://localhost:5173/my-file.txt

Wrangler
         
         # Store an object
         curl -X PUT http://localhost:8787/my-file.txt -d 'Hello, R2!'
         
         # Retrieve the object
         curl http://localhost:8787/my-file.txt

  3. Deploy to production:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf deploy

Wrangler

npmyarnpnpm
         
         npx wrangler deploy
         
         yarn wrangler deploy
         
         pnpm wrangler deploy

  4. After deploying, the CLI outputs your Worker's URL (for example, `https://r2-worker.<YOUR_SUBDOMAIN>.workers.dev`). Test storing and retrieving objects:
         
         # Store an object
         curl -X PUT https://r2-worker.<YOUR_SUBDOMAIN>.workers.dev/my-file.txt -d 'Hello, R2!'
         
         # Retrieve the object
         curl https://r2-worker.<YOUR_SUBDOMAIN>.workers.dev/my-file.txt




Refer to the [Workers R2 API documentation](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/) for the complete API reference.

## Next steps

### [Presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)

Generate temporary URLs for private object access.

### [Public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)

Serve files directly over HTTP with a public bucket.

### [CORS](https://developers.cloudflare.com/r2/buckets/cors/)

Configure CORS for browser-based uploads.

### [Object lifecycles](https://developers.cloudflare.com/r2/buckets/object-lifecycles/)

Set up lifecycle rules to automatically delete old objects.

[PreviousOverview](https://developers.cloudflare.com/r2/get-started/)[NextS3](https://developers.cloudflare.com/r2/get-started/s3/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/get-started/workers-api.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
