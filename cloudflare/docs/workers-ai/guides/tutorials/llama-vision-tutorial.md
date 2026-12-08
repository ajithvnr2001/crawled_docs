---
url: https://developers.cloudflare.com/workers-ai/guides/tutorials/llama-vision-tutorial/
title: Llama 3.2 11B Vision Instruct model on Cloudflare Workers AI \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:56.172772+00:00
---

# Llama 3.2 11B Vision Instruct model on Cloudflare Workers AI · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/guides/tutorials/llama-vision-tutorial/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /…

Guides

  4. /[Tutorials](https://developers.cloudflare.com/workers-ai/guides/tutorials/)
  5. /Llama 3.2 11B Vision Instruct model on Cloudflare Workers AI



# Llama 3.2 11B Vision Instruct model on Cloudflare Workers AI

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Agree to Meta's license2\. Set up your Cloudflare Worker3\. Write the Worker code4\. Bind Workers AI to your Worker5\. Deploy the Worker6\. Test Your Worker7\. Verify the response

## Prerequisites

Before you begin, ensure you have the following:

  1. A [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up) with Workers and Workers AI enabled.
  2. Your `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_AUTH_TOKEN` (if using the REST API). 
     * You can generate an API token in your Cloudflare dashboard under API Tokens.
  3. Node.js installed for working with Cloudflare Workers (optional but recommended).



## 1\. Agree to Meta's license

The first time you use the [Llama 3.2 11B Vision Instruct](https://developers.cloudflare.com/workers-ai/models/llama-3.2-11b-vision-instruct/) model, you need to agree to Meta's License and Acceptable Use Policy.

After signing in with `cf auth login`, run:
    
    
    cf ai run @cf/meta/llama-3.2-11b-vision-instruct --body '{ "prompt": "agree" }'

curlbash
    
    
    curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run/@cf/meta/llama-3.2-11b-vision-instruct \
      -X POST \
      -H "Authorization: Bearer $CLOUDFLARE_AUTH_TOKEN" \
      -d '{ "prompt": "agree" }'

Replace `$CLOUDFLARE_ACCOUNT_ID` and `$CLOUDFLARE_AUTH_TOKEN` with your actual account ID and token.

## 2\. Set up your Cloudflare Worker

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Create a Worker project If you have not installed the Cloudflare CLI yet, follow [Install `cf`](https://developers.cloudflare.com/cf/get-started/). Run the following command in your terminal:
         
         cf init llama-vision-tutorial

`cf init` prompts for your package manager, creates the project in `llama-vision-tutorial`, installs dependencies, and generates types for your bindings.

  2. Navigate to your application directory Change into the project directory:
         
         cd llama-vision-tutorial

  3. Project structure Your `llama-vision-tutorial` directory includes:

     * A starter Worker at `src/index.ts`.
     * A [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) configuration file for managing deployment settings.



Wrangler

  1. Create a Worker Project You will create a new Worker project using the `create-cloudflare` CLI (`C3`). This tool simplifies setting up and deploying new applications to Cloudflare.

Run the following command in your terminal:




npmyarnpnpm
    
    
    npm create cloudflare@latest -- llama-vision-tutorial
    
    
    yarn create cloudflare llama-vision-tutorial
    
    
    pnpm create cloudflare@latest llama-vision-tutorial

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `JavaScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



After completing the setup, a new directory called `llama-vision-tutorial` will be created.

  2. Navigate to your application directory Change into the project directory:
         
         cd llama-vision-tutorial

  3. Project structure Your `llama-vision-tutorial` directory will include:

     * A "Hello World" Worker at `src/index.ts`.
     * A `wrangler.json` configuration file for managing deployment settings.



## 3\. Write the Worker code

Edit the `src/index.ts` (or `index.js` if you are not using TypeScript) file and replace the content with the following code:

src/index.jsjs
    
    
    export default {
    	async fetch(request, env) {
    		const messages = [
    			{ role: "system", content: "You are a helpful assistant." },
    			{ role: "user", content: "Describe the image I'm providing." },
    		];
    
    		// Replace this with your image data encoded as base64 or a URL
    		const imageBase64 = "data:image/png;base64,IMAGE_DATA_HERE";
    
    		const response = await env.AI.run(
    			"@cf/meta/llama-3.2-11b-vision-instruct",
    			{
    				messages,
    				image: imageBase64,
    			},
    		);
    
    		return Response.json(response);
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env): Promise<Response> {
    		const messages = [
    			{ role: "system", content: "You are a helpful assistant." },
    			{ role: "user", content: "Describe the image I'm providing." },
    		];
    
    		// Replace this with your image data encoded as base64 or a URL
    		const imageBase64 = "data:image/png;base64,IMAGE_DATA_HERE";
    
    		const response = await env.AI.run("@cf/meta/llama-3.2-11b-vision-instruct", {
    			messages,
    			image: imageBase64,
    		});
    
    		return Response.json(response);
    	},
    } satisfies ExportedHandler<Env>;

## 4\. Bind Workers AI to your Worker

Add the `AI` binding to your Worker configuration file and save it:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "llama-vision-tutorial",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI: bindings.ai({ dev: { remote: true } }),
    	},
    },
    });

Wrangler
    
    
    {
    	"env": {},
    	"ai": {
    		"binding": "AI"
    	}
    }
    
    
    env = { }
    
    [ai]
    binding = "AI"

## 5\. Deploy the Worker

Run the following command to deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## 6\. Test Your Worker

  1. After deployment, you will receive a unique URL for your Worker (e.g., `https://llama-vision-tutorial.<your-subdomain>.workers.dev`).
  2. Use a tool like `curl` or Postman to send a request to your Worker:


    
    
    curl -X POST https://llama-vision-tutorial.<your-subdomain>.workers.dev \
      -d '{ "image": "BASE64_ENCODED_IMAGE" }'

Replace `BASE64_ENCODED_IMAGE` with an actual base64-encoded image string.

## 7\. Verify the response

The response will include the output from the model, such as a description or answer to your prompt based on the image provided.

Example response:
    
    
    {
    	"result": "This is a golden retriever sitting in a grassy park."
    }

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/guides/tutorials/llama-vision-tutorial.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
