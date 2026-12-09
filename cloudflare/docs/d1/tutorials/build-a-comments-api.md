---
url: https://developers.cloudflare.com/d1/tutorials/build-a-comments-api/
title: Build a Comments API \u00b7 Cloudflare D1 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:20.878687+00:00
---

# Build a Comments API · Cloudflare D1 docs

> Source: https://developers.cloudflare.com/d1/tutorials/build-a-comments-api/

  1. [Home](https://developers.cloudflare.com/)
  2. /[D1](https://developers.cloudflare.com/d1/)
  3. /[Tutorials](https://developers.cloudflare.com/d1/tutorials/)
  4. /Build a Comments API



# Build a Comments API

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create a new Worker project2\. Install Hono3\. Create a database4\. Create a schema and seed the database5\. Initialize the Hono application6\. Query comments7\. Insert comments8\. (Optional) Add CORS support9\. Deploy your applicationFull exampleNext steps

In this tutorial, you will use D1 and [Hono ↗︎](https://hono.dev/) to build a JSON API that stores and retrieves comments for a blog. You will create a D1 database, define a schema, and wire up `GET` and `POST` endpoints that read from and write to the database.

## Prerequisites

  1. Sign up for a [Cloudflare account ↗︎](https://dash.cloudflare.com/sign-up/workers-and-pages).
  2. Install [`Node.js` ↗︎](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm).



Node.js version manager

Use [Vite+ (`vp env`) ↗︎](https://viteplus.dev/guide/env) to install and manage Node.js versions.

For supported Node.js versions, refer to the [Wrangler system requirements](https://developers.cloudflare.com/workers/wrangler/install-and-update/#install-wrangler).

## 1\. Create a new Worker project

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Create a new project named `d1-comments-api` by running:
         
         cf init d1-comments-api

  2. Move into the project directory:
         
         cd d1-comments-api




Wrangler

  1. Create a new project named `d1-comments-api` by running:

npmyarnpnpm
         
         npm create cloudflare@latest -- d1-comments-api
         
         yarn create cloudflare d1-comments-api
         
         pnpm create cloudflare@latest d1-comments-api

For setup, select the following options:

     * For _What would you like to start with?_ , choose `Hello World example`.
     * For _Which template would you like to use?_ , choose `Worker only`.
     * For _Which language do you want to use?_ , choose `TypeScript`.
     * For _Do you want to use git for version control?_ , choose `Yes`.
     * For _Do you want to add an AGENTS.md file to help AI coding tools understand Cloudflare APIs?_ , choose `Yes`.
     * For _Do you want to deploy your application?_ , choose `No` (we will be making some changes before deploying).
  2. Move into the project directory:
         
         cd d1-comments-api




## 2\. Install Hono

Install [Hono ↗︎](https://hono.dev/), a lightweight web framework for building APIs on Workers:

npmyarnpnpmbun
    
    
    npm i hono
    
    
    yarn add hono
    
    
    pnpm add hono
    
    
    bun add hono

## 3\. Create a database

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Create a new D1 database with `cf`:
         
         cf d1 create --name d1-comments-api

Copy the `uuid` returned in the JSON output.

  2. Add the `DB` binding to `cloudflare.config.ts` using `bindings.d1()`:

cloudflare.config.tsts
         
         import { bindings, defineConfig } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "d1-comments-api",
         		entrypoint,
         		compatibilityDate: "<COMPATIBILITY_DATE>",
         		env: {
         			DB: bindings.d1({
         				id: "<YOUR_DATABASE_ID>",
         				name: "d1-comments-api",
         			}),
         		},
         	},
         });

Replace `<YOUR_DATABASE_ID>` with the `uuid` returned by `cf d1 create`.




Wrangler

  1. Create a new D1 database with Wrangler:
         
         npx wrangler@latest d1 create d1-comments-api

  2. When prompted `Would you like Wrangler to add it on your behalf?`, select `Yes`. This automatically adds the `DB` binding to your Wrangler configuration file.

Confirm that your Wrangler configuration file contains the `d1_databases` binding and the full project configuration:
         
         {
           "$schema": "./node_modules/wrangler/config-schema.json",
           "name": "d1-comments-api",
           "main": "src/index.ts",
           "upload_source_maps": true,
           // Set this to today's date
           "compatibility_date": "2026-12-09",
           "d1_databases": [
             {
               "binding": "DB",
               "database_name": "d1-comments-api",
               "database_id": "<YOUR_DATABASE_ID>"
             }
           ]
         }
         
         name = "d1-comments-api"
         main = "src/index.ts"
         upload_source_maps = true
         # Set this to today's date
         compatibility_date = "2026-12-09"
         
         [[d1_databases]]
         binding = "DB" # available in your Worker on env.DB
         database_name = "d1-comments-api"
         database_id = "<YOUR_DATABASE_ID>"

Replace `<YOUR_DATABASE_ID>` with the ID output by the `wrangler d1 create` command.




[Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Workers to access resources, like D1 databases, KV namespaces, and R2 buckets, using a variable name in code. Your D1 database is accessible in your Worker on `env.DB`.

## 4\. Create a schema and seed the database

Create a `schemas/schema.sql` file with the following contents:

schemas/schema.sqlsql
    
    
    DROP TABLE IF EXISTS comments;
    CREATE TABLE IF NOT EXISTS comments (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      author TEXT NOT NULL,
      body TEXT NOT NULL,
      post_slug TEXT NOT NULL
    );
    CREATE INDEX idx_comments_post_slug ON comments (post_slug);
    
    -- Optionally, uncomment the below query to insert seed data
    -- INSERT INTO comments (author, body, post_slug) VALUES ('Kristian', 'Great post!', 'hello-world');

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Run the schema against your local database first (`cf d1` targets remote by default, so pass `--local` with `cf d1 raw`):
         
         cf d1 raw <YOUR_DATABASE_ID> --sql="$(cat schemas/schema.sql)" --local

  2. Verify the table was created locally:
         
         cf d1 raw <YOUR_DATABASE_ID> --sql "SELECT name FROM sqlite_schema WHERE type = 'table'" --local

  3. Once you are satisfied with the schema, apply it to your remote (production) database:
         
         cf d1 query <YOUR_DATABASE_ID> --sql="$(cat schemas/schema.sql)"




Wrangler

  1. Run the schema against your local database first:
         
         npx wrangler d1 execute d1-comments-api --local --file schemas/schema.sql

  2. Verify the table was created locally:
         
         npx wrangler d1 execute d1-comments-api --local --command "SELECT name FROM sqlite_schema WHERE type = 'table'"
         
         ┌──────────┐
         │ name     │
         ├──────────┤
         │ comments │
         └──────────┘

  3. Once you are satisfied with the schema, apply it to your remote (production) database:
         
         npx wrangler d1 execute d1-comments-api --remote --file schemas/schema.sql




## 5\. Initialize the Hono application

Replace the contents of `src/index.ts` with the following code. This sets up a Hono application with a typed `Bindings` interface so that `env.DB` is correctly typed as a `D1Database`:
    
    
    import { Hono } from "hono";
    
    const app = new Hono();
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	// Do something and return an HTTP response
    	// Optionally, do something with c.req.param("slug")
    });
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	// Do something and return an HTTP response
    	// Optionally, do something with c.req.param("slug")
    });
    
    export default app;
    
    
    import { Hono } from "hono";
    
    type Bindings = {
    	DB: D1Database;
    };
    
    const app = new Hono<{ Bindings: Bindings }>();
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	// Do something and return an HTTP response
    	// Optionally, do something with c.req.param("slug")
    });
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	// Do something and return an HTTP response
    	// Optionally, do something with c.req.param("slug")
    });
    
    export default app;

## 6\. Query comments

Add the logic for the `GET` endpoint to retrieve comments for a given post. This uses the D1 [Workers Binding API](https://developers.cloudflare.com/d1/worker-api/) to prepare and execute a parameterized query:
    
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { results } = await c.env.DB.prepare(
    		"SELECT * FROM comments WHERE post_slug = ?",
    	)
    		.bind(slug)
    		.run();
    	return c.json(results);
    });
    
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { results } = await c.env.DB.prepare(
    		"SELECT * FROM comments WHERE post_slug = ?",
    	)
    		.bind(slug)
    		.run();
    	return c.json(results);
    });

The code uses [`prepare`](https://developers.cloudflare.com/d1/worker-api/d1-database/#prepare) to create a parameterized statement, [`bind`](https://developers.cloudflare.com/d1/worker-api/prepared-statements/#bind) to safely pass the slug value (preventing SQL injection), and [`run`](https://developers.cloudflare.com/d1/worker-api/prepared-statements/#run) to execute the query.

## 7\. Insert comments

Add the `POST` endpoint to create new comments. This validates the request body before inserting a row:
    
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { author, body } = await c.req.json();
    
    	if (!author) return c.text("Missing author value for new comment", 400);
    	if (!body) return c.text("Missing body value for new comment", 400);
    
    	const { success } = await c.env.DB.prepare(
    		"INSERT INTO comments (author, body, post_slug) VALUES (?, ?, ?)",
    	)
    		.bind(author, body, slug)
    		.run();
    
    	if (success) {
    		c.status(201);
    		return c.text("Created");
    	} else {
    		c.status(500);
    		return c.text("Something went wrong");
    	}
    });
    
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { author, body } = await c.req.json<{
    		author: string;
    		body: string;
    	}>();
    
    	if (!author) return c.text("Missing author value for new comment", 400);
    	if (!body) return c.text("Missing body value for new comment", 400);
    
    	const { success } = await c.env.DB.prepare(
    		"INSERT INTO comments (author, body, post_slug) VALUES (?, ?, ?)",
    	)
    		.bind(author, body, slug)
    		.run();
    
    	if (success) {
    		c.status(201);
    		return c.text("Created");
    	} else {
    		c.status(500);
    		return c.text("Something went wrong");
    	}
    });

## 8\. (Optional) Add CORS support

If you plan to call this API from a front-end application on a different origin, add CORS middleware. Import the `cors` module from Hono and add it before your routes:
    
    
    import { Hono } from "hono";
    import { cors } from "hono/cors";
    
    const app = new Hono();
    app.use("/api/*", cors());
    
    
    import { Hono } from "hono";
    import { cors } from "hono/cors";
    
    type Bindings = {
    	DB: D1Database;
    };
    
    const app = new Hono<{ Bindings: Bindings }>();
    app.use("/api/*", cors());

When you make requests to `/api/*`, Hono will automatically generate and add CORS headers to responses from your API.

## 9\. Deploy your application

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Verify you are signed in to your Cloudflare account (or run `cf auth login` if you have not signed in yet):
         
         cf auth whoami

  2. Deploy your Worker:
         
         cf deploy




Wrangler

  1. Log in to your Cloudflare account (if you have not already):
         
         npx wrangler whoami

If you are not logged in, Wrangler will prompt you to log in.

  2. Deploy your Worker:
         
         npx wrangler deploy




Test the deployed API by inserting and then retrieving a comment:
    
    
    # Replace <YOUR_SUBDOMAIN> with your workers.dev subdomain
    curl -X POST https://d1-comments-api.<YOUR_SUBDOMAIN>.workers.dev/api/posts/hello-world/comments \
      -H "Content-Type: application/json" \
      -d '{"author": "Kristian", "body": "Great post!"}'
    
    
    Created
    
    
    curl https://d1-comments-api.<YOUR_SUBDOMAIN>.workers.dev/api/posts/hello-world/comments
    
    
    [
      {
        "id": 1,
        "author": "Kristian",
        "body": "Great post!",
        "post_slug": "hello-world"
      }
    ]

## Full example

The complete `src/index.ts` with all routes and CORS support:
    
    
    import { Hono } from "hono";
    import { cors } from "hono/cors";
    
    const app = new Hono();
    app.use("/api/*", cors());
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { results } = await c.env.DB.prepare(
    		"SELECT * FROM comments WHERE post_slug = ?",
    	)
    		.bind(slug)
    		.run();
    	return c.json(results);
    });
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { author, body } = await c.req.json();
    
    	if (!author) return c.text("Missing author value for new comment", 400);
    	if (!body) return c.text("Missing body value for new comment", 400);
    
    	const { success } = await c.env.DB.prepare(
    		"INSERT INTO comments (author, body, post_slug) VALUES (?, ?, ?)",
    	)
    		.bind(author, body, slug)
    		.run();
    
    	if (success) {
    		c.status(201);
    		return c.text("Created");
    	} else {
    		c.status(500);
    		return c.text("Something went wrong");
    	}
    });
    
    export default app;
    
    
    import { Hono } from "hono";
    import { cors } from "hono/cors";
    
    type Bindings = {
    	DB: D1Database;
    };
    
    const app = new Hono<{ Bindings: Bindings }>();
    app.use("/api/*", cors());
    
    app.get("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { results } = await c.env.DB.prepare(
    		"SELECT * FROM comments WHERE post_slug = ?",
    	)
    		.bind(slug)
    		.run();
    	return c.json(results);
    });
    
    app.post("/api/posts/:slug/comments", async (c) => {
    	const { slug } = c.req.param();
    	const { author, body } = await c.req.json<{
    		author: string;
    		body: string;
    	}>();
    
    	if (!author) return c.text("Missing author value for new comment", 400);
    	if (!body) return c.text("Missing body value for new comment", 400);
    
    	const { success } = await c.env.DB.prepare(
    		"INSERT INTO comments (author, body, post_slug) VALUES (?, ?, ?)",
    	)
    		.bind(author, body, slug)
    		.run();
    
    	if (success) {
    		c.status(201);
    		return c.text("Created");
    	} else {
    		c.status(500);
    		return c.text("Something went wrong");
    	}
    });
    
    export default app;

## Next steps

  * Refer to the [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/) for a full list of available methods.
  * Learn about [D1 local development](https://developers.cloudflare.com/d1/best-practices/local-development/) for testing your database without deploying.



Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/d1/tutorials/build-a-comments-api.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
