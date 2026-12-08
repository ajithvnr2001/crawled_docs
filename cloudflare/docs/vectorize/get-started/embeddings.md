---
url: https://developers.cloudflare.com/vectorize/get-started/embeddings/
title: Vectorize and Workers AI \u00b7 Cloudflare Vectorize docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:46.529759+00:00
---

# Vectorize and Workers AI · Cloudflare Vectorize docs

> Source: https://developers.cloudflare.com/vectorize/get-started/embeddings/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Vectorize](https://developers.cloudflare.com/vectorize/)
  3. /Get started
  4. /Vectorize and Workers AI



# Vectorize and Workers AI

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a Worker2\. Create an index3\. Bind your Worker to your index4\. Set up Workers AI5\. Write code in your WorkerNext steps

Vectorize is now Generally Available

To report bugs or give feedback, go to the [#vectorize Discord channel ↗︎](https://discord.cloudflare.com). If you are having issues with Wrangler, report issues in the [Wrangler GitHub repository ↗︎](https://github.com/cloudflare/workers-sdk/issues/new/choose).

Vectorize allows you to generate [vector embeddings](https://developers.cloudflare.com/vectorize/reference/what-is-a-vector-database/) using a machine-learning model, including the models available in [Workers AI](https://developers.cloudflare.com/workers-ai/).

New to Vectorize?

If this is your first time using Vectorize or a vector database, start with the [Vectorize Get started guide](https://developers.cloudflare.com/vectorize/get-started/intro/).

This guide will instruct you through:

  * Creating a Vectorize index.
  * Connecting a [Cloudflare Worker](https://developers.cloudflare.com/workers/) to your index.
  * Using [Workers AI](https://developers.cloudflare.com/workers-ai/) to generate vector embeddings.
  * Using Vectorize to query those vector embeddings.



## Prerequisites

To continue:

  * Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages) if you have not already.

  * Install [`Node.js` ↗︎](https://nodejs.org/en/).

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.




The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  * [Install the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and check the [requirements](https://developers.cloudflare.com/cf/get-started/#requirements).



Wrangler

  * Install [`npm` ↗︎](https://docs.npmjs.com/getting-started).



For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a Worker

You will create a new project that will contain a Worker script, which will act as the client application for your Vectorize index.

Open your terminal and create a new project named `embeddings-tutorial` by running the following command:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf init embeddings-tutorial

`cf init` prompts for your package manager, creates the project in `embeddings-tutorial`, installs dependencies, and generates types for your bindings. For non-interactive setup, pass `--package-manager npm` (or `pnpm`, `yarn`, or `bun`).

  * embeddings-tutorial/ 
    * .cloudflare/ 
      * types/ 
        * index.d.ts
    * src/ 
      * **index.ts**
    * test/ 
      * index.test.ts
    * **cloudflare.config.ts**
    * package.json
    * tsconfig.json
    * vite.config.ts
    * vitest.config.ts



Your new `embeddings-tutorial` directory includes:

  * A starter [Worker](https://developers.cloudflare.com/cf/get-started/first-worker/) at `src/index.ts`.
  * A [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) configuration file, which declares how your `embeddings-tutorial` Worker accesses your index.



Wrangler

npmyarnpnpm
    
    
    npm create cloudflare@latest -- embeddings-tutorial
    
    
    yarn create cloudflare embeddings-tutorial
    
    
    pnpm create cloudflare@latest embeddings-tutorial

For setup, select the following options:

  * For _What would you like to start with?_ , choose `Hello World example`.
  * For _Which template would you like to use?_ , choose `Worker only`.
  * For _Which language do you want to use?_ , choose `TypeScript`.
  * For _Do you want to use git for version control?_ , choose `Yes`.
  * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
  * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).



This will create a new `embeddings-tutorial` directory. Your new `embeddings-tutorial` directory will include:

  * A `"Hello World"` [Worker](https://developers.cloudflare.com/workers/get-started/guide/#3-write-code) at `src/index.ts`.
  * A [`wrangler.jsonc`](https://developers.cloudflare.com/workers/wrangler/configuration/) configuration file. `wrangler.jsonc` is how your `embeddings-tutorial` Worker will access your index.



Note

If you are familiar with Cloudflare Workers, or initializing projects in a Continuous Integration (CI) environment, initialize a new project non-interactively by setting `CI=true` as an [environmental variable](https://developers.cloudflare.com/workers/configuration/environment-variables/) when running `create cloudflare@latest`.

For example: `CI=true npm create cloudflare@latest embeddings-tutorial --type=simple --git --ts --deploy=false` will create a basic "Hello World" project ready to build on.

## 2\. Create an index

A vector database is distinct from a traditional SQL or NoSQL database. A vector database is designed to store vector embeddings, which are representations of data, but not the original data itself.

To create your first Vectorize index, change into the directory you just created for your Workers project:
    
    
    cd embeddings-tutorial

When creating an index, provide a name for the index. A good index name is:

  * A combination of lowercase and/or numeric ASCII characters, shorter than 32 characters, starts with a letter, and uses dashes (-) instead of spaces.
  * Descriptive of the use-case and environment. For example, "production-doc-search" or "dev-recommendation-engine".
  * Only used for describing the index, and is not directly referenced in code.



In addition, define both the `dimensions` of the vectors you will store in the index, as well as the distance `metric` used to determine similar vectors when creating the index. **This configuration cannot be changed later** , as a vector database is configured for a fixed vector configuration.

Set `dimensions` to `768`, because the Workers AI model used in this tutorial outputs vectors with 768 dimensions.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

If you have not already signed in with `cf`, sign in first:
    
    
    cf auth login

Create the index in your Cloudflare account by running:
    
    
    cf vectorize create --name embeddings-index --index-config-dimensions 768 --index-config-metric cosine

This creates a new remote Vectorize index named `embeddings-index` in your Cloudflare account.

Wrangler

Run the following `wrangler vectorize` command:
    
    
    npx wrangler vectorize create embeddings-index --dimensions=768 --metric=cosine
    
    
    ✅ Successfully created index 'embeddings-index'
    
    [[vectorize]]
    binding = "VECTORIZE" # available in your Worker on env.VECTORIZE
    index_name = "embeddings-index"

This will create a new vector database, and output the [binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/) configuration needed in the next step.

## 3\. Bind your Worker to your index

You must create a binding for your Worker to connect to your Vectorize index. [Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Workers to access resources, like Vectorize or R2, from Cloudflare Workers. You create bindings by updating your Worker configuration file.

To bind your index to your Worker, update your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "embeddings-tutorial",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	env: {
      		VECTORIZE: bindings.vectorize({ name: "embeddings-index" }),
      	},
      },
    });

Wrangler
    
    
    {
    	"vectorize": [
    		{
    			"binding": "VECTORIZE", // available in your Worker on env.VECTORIZE
    			"index_name": "embeddings-index"
    		}
    	]
    }
    
    
    [[vectorize]]
    binding = "VECTORIZE"
    index_name = "embeddings-index"

Specifically:

  * The value (string) you set for `<BINDING_NAME>` will be used to reference this database in your Worker. In this tutorial, name your binding `VECTORIZE`.
  * The binding must be [a valid JavaScript variable name ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#variables). For example, `MY_INDEX` or `PROD_SEARCH_INDEX` would both be valid names for the binding.
  * Your binding is available in your Worker at `env.<BINDING_NAME>` and the Vectorize [client API](https://developers.cloudflare.com/vectorize/reference/client-api/) is exposed on this binding for use within your Workers application.



## 4\. Set up Workers AI

Before you deploy your embedding example, ensure your Worker uses your model catalog, including the [text embedding model](https://developers.cloudflare.com/workers-ai/models/?tasks=Text+Embeddings) built-in.

From within the `embeddings-tutorial` directory, open your Worker configuration file in your editor and add the `AI` binding:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "embeddings-tutorial",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-08",
      	env: {
      		VECTORIZE: bindings.vectorize({ name: "embeddings-index" }),
      		AI: bindings.ai(),
      	},
      },
    });

Wrangler
    
    
    {
    	"vectorize": [
    		{
    			"binding": "VECTORIZE",
    			"index_name": "embeddings-index"
    		}
    	],
    	"ai": {
    		"binding": "AI" // available in your Worker on env.AI
    	}
    }
    
    
    [[vectorize]]
    binding = "VECTORIZE"
    index_name = "embeddings-index"
    
    [ai]
    binding = "AI"

Local development

Vectorize and Workers AI do not have local simulations. To connect to these bindings during local development, set `dev: { remote: true }` on each binding in `cloudflare.config.ts`, or `"remote": true` on each binding in your Wrangler configuration file.

With Workers AI ready, you can write code in your Worker.

## 5\. Write code in your Worker

To write code in your Worker, go to your `embeddings-tutorial` Worker and open the `src/index.ts` file. The `index.ts` file is where you configure your Worker's interactions with your Vectorize index.

Clear the content of `index.ts`. Paste the following code snippet into your `index.ts` file. On the `env` parameter, replace `<BINDING_NAME>` with `VECTORIZE`:

src/index.jsjs
    
    
    export default {
    	async fetch(request, env, ctx) {
    		let path = new URL(request.url).pathname;
    		if (path.startsWith("/favicon")) {
    			return new Response("", { status: 404 });
    		}
    
    		// You only need to generate vector embeddings once (or as
    		// data changes), not on every request
    		if (path === "/insert") {
    			// In a real-world application, you could read content from R2 or
    			// a SQL database (like D1) and pass it to Workers AI
    			const stories = [
    				"This is a story about an orange cloud",
    				"This is a story about a llama",
    				"This is a story about a hugging emoji",
    			];
    			const modelResp = await env.AI.run("@cf/baai/bge-base-en-v1.5", {
    				text: stories,
    			});
    
    			if (!("data" in modelResp) || !modelResp.data) {
    				return Response.json(
    					{ error: "Failed to generate embeddings" },
    					{ status: 500 },
    				);
    			}
    
    			// Convert the vector embeddings into a format Vectorize can accept.
    			// Each vector needs an ID, a value (the vector) and optional metadata.
    			// In a real application, your ID would be bound to the ID of the source
    			// document.
    			let vectors = [];
    			let id = 1;
    			modelResp.data.forEach((vector) => {
    				vectors.push({ id: `${id}`, values: vector });
    				id++;
    			});
    
    			let inserted = await env.VECTORIZE.upsert(vectors);
    			return Response.json(inserted);
    		}
    
    		// Your query: expect this to match vector ID. 1 in this example
    		let userQuery = "orange cloud";
    		const queryVector = await env.AI.run("@cf/baai/bge-base-en-v1.5", {
    			text: [userQuery],
    		});
    
    		if (!("data" in queryVector) || !queryVector.data?.[0]) {
    			return Response.json(
    				{ error: "Failed to generate query embedding" },
    				{ status: 500 },
    			);
    		}
    
    		let matches = await env.VECTORIZE.query(queryVector.data[0], {
    			topK: 1,
    		});
    		return Response.json({
    			// Expect a vector ID. 1 to be your top match with a score of
    			// ~0.89693683
    			// This tutorial uses a cosine distance metric, where the closer to one,
    			// the more similar.
    			matches: matches,
    		});
    	},
    };

src/index.tsts
    
    
    export interface Env {
    	VECTORIZE: Vectorize;
    	AI: Ai;
    }
    
    export default {
    	async fetch(request, env, ctx): Promise<Response> {
    		let path = new URL(request.url).pathname;
    		if (path.startsWith("/favicon")) {
    			return new Response("", { status: 404 });
    		}
    
    		// You only need to generate vector embeddings once (or as
    		// data changes), not on every request
    		if (path === "/insert") {
    			// In a real-world application, you could read content from R2 or
    			// a SQL database (like D1) and pass it to Workers AI
    			const stories = [
    				"This is a story about an orange cloud",
    				"This is a story about a llama",
    				"This is a story about a hugging emoji",
    			];
    			const modelResp = await env.AI.run("@cf/baai/bge-base-en-v1.5", {
    				text: stories,
    			});
    
    			if (!("data" in modelResp) || !modelResp.data) {
    				return Response.json(
    					{ error: "Failed to generate embeddings" },
    					{ status: 500 },
    				);
    			}
    
    			// Convert the vector embeddings into a format Vectorize can accept.
    			// Each vector needs an ID, a value (the vector) and optional metadata.
    			// In a real application, your ID would be bound to the ID of the source
    			// document.
    			let vectors: VectorizeVector[] = [];
    			let id = 1;
    			modelResp.data.forEach((vector) => {
    				vectors.push({ id: `${id}`, values: vector });
    				id++;
    			});
    
    			let inserted = await env.VECTORIZE.upsert(vectors);
    			return Response.json(inserted);
    		}
    
    		// Your query: expect this to match vector ID. 1 in this example
    		let userQuery = "orange cloud";
    		const queryVector = await env.AI.run("@cf/baai/bge-base-en-v1.5", {
    			text: [userQuery],
    		});
    
    		if (!("data" in queryVector) || !queryVector.data?.[0]) {
    			return Response.json(
    				{ error: "Failed to generate query embedding" },
    				{ status: 500 },
    			);
    		}
    
    		let matches = await env.VECTORIZE.query(queryVector.data[0], {
    			topK: 1,
    		});
    		return Response.json({
    			// Expect a vector ID. 1 to be your top match with a score of
    			// ~0.89693683
    			// This tutorial uses a cosine distance metric, where the closer to one,
    			// the more similar.
    			matches: matches,
    		});
    	},
    } satisfies ExportedHandler<Env>;

## 6\. Deploy your Worker

Before deploying your Worker globally, log in with your Cloudflare account by running:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf auth login

Wrangler

npmyarnpnpm
    
    
    npx wrangler login
    
    
    yarn wrangler login
    
    
    pnpm wrangler login

You will be directed to a web page asking you to log in to the Cloudflare dashboard. After you have logged in, you will be asked to grant the CLI access to your Cloudflare account. Scroll down and select **Allow** to continue.

From here, deploy your Worker to make your project accessible on the Internet. To deploy your Worker, run:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Preview your Worker at `https://embeddings-tutorial.<YOUR_SUBDOMAIN>.workers.dev`.

## 7\. Query your index

You can now visit the URL for your newly created project to insert vectors and then query them.

With the URL for your deployed Worker (for example,`https://embeddings-tutorial.<YOUR_SUBDOMAIN>.workers.dev/`), open your browser and:

  1. Insert your vectors first by visiting `/insert`.
  2. Query your index by visiting the index route - `/`.



This should return the following JSON:
    
    
    {
    	"matches": {
    		"count": 1,
    		"matches": [
    			{
    				"id": "1",
    				"score": 0.89693683
    			}
    		]
    	}
    }

Extend this example by:

  * Adding more inputs and generating a larger set of vectors.
  * Accepting a custom query parameter passed in the URL, for example via `URL.searchParams`.
  * Creating a new index with a different [distance metric](https://developers.cloudflare.com/vectorize/best-practices/create-indexes/#distance-metrics) and observing how your scores change in response to your inputs.



By finishing this tutorial, you have successfully created a Vectorize index, used Workers AI to generate vector embeddings, and deployed your project globally.

## Next steps

  * Build a [generative AI chatbot](https://developers.cloudflare.com/workers-ai/guides/tutorials/build-a-retrieval-augmented-generation-ai/) using Workers AI and Vectorize.
  * Learn more about [how vector databases work](https://developers.cloudflare.com/vectorize/reference/what-is-a-vector-database/).
  * Read [examples](https://developers.cloudflare.com/vectorize/reference/client-api/) on how to use the Vectorize API from Cloudflare Workers.



[PreviousIntroduction to Vectorize](https://developers.cloudflare.com/vectorize/get-started/intro/)[NextCreate indexes](https://developers.cloudflare.com/vectorize/best-practices/create-indexes/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/vectorize/get-started/embeddings.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
