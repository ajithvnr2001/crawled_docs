---
url: https://developers.cloudflare.com/d1/examples/d1-and-remix/
title: Query D1 from Remix \u00b7 Cloudflare D1 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:48.729247+00:00
---

# Query D1 from Remix · Cloudflare D1 docs

> Source: https://developers.cloudflare.com/d1/examples/d1-and-remix/

  1. [Home](https://developers.cloudflare.com/)
  2. /[D1](https://developers.cloudflare.com/d1/)
  3. /Examples
  4. /Query D1 from Remix



# Query D1 from Remix

Query your D1 database from a Remix application.

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Note

Remix is no longer recommended for new projects. For new applications, use [React Router](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/) on Cloudflare Workers instead. If you have an existing Remix application, consider [migrating to React Router ↗︎](https://reactrouter.com/upgrading/remix).

React Router is the successor to Remix v2. It is a full-stack web framework that operates on both client and server. You can query your D1 database(s) from React Router using a [`loader` ↗︎](https://reactrouter.com/start/framework/data-loading) function, and render the result in your route component with the `loaderData` prop.

To set up a React Router site on Cloudflare Workers that can query D1:

  1. **Create a React Router project by following the[React Router Workers guide](https://developers.cloudflare.com/workers/framework-guides/web-apps/react-router/)**:

npmyarnpnpm
         
         npm create cloudflare@latest -- my-react-router-app --framework=react-router
         
         yarn create cloudflare my-react-router-app --framework=react-router
         
         pnpm create cloudflare@latest my-react-router-app --framework=react-router

  2. Configure a [D1 database binding](https://developers.cloudflare.com/workers/wrangler/configuration/#d1-databases) in your Wrangler configuration file. `binding` is the name you use in your code, and `database_id` is the ID returned when you [create the database](https://developers.cloudflare.com/d1/get-started/):
         
         {
         	"d1_databases": [
         		{
         			"binding": "DB",
         			"database_name": "my-database",
         			"database_id": "<YOUR_DATABASE_ID>",
         		},
         	],
         }
         
         [[d1_databases]]
         binding = "DB"
         database_name = "my-database"
         database_id = "<YOUR_DATABASE_ID>"

  3. Generate TypeScript types for your bindings so that `env.DB` is typed as a `D1Database`:

npmyarnpnpm
         
         npm run cf-typegen
         
         yarn run cf-typegen
         
         pnpm run cf-typegen

  4. Create a `schema.sql` file in your project root, then apply it to your local D1 database:

schema.sqlsql
         
         DROP TABLE IF EXISTS users;
         CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT);
         INSERT INTO users (name) VALUES ('Alice'), ('Bob');

npmyarnpnpm
         
         npx wrangler d1 execute my-database --local --file=./schema.sql
         
         yarn wrangler d1 execute my-database --local --file=./schema.sql
         
         pnpm wrangler d1 execute my-database --local --file=./schema.sql

  5. Start the local development server. It reads the D1 binding from your Wrangler configuration file and uses the local database:

npmyarnpnpm
         
         npm run dev
         
         yarn run dev
         
         pnpm run dev




The following example shows you how to define a React Router `loader` that queries a D1 database.

  * Bindings are available on the `env` object imported from `cloudflare:workers`.
  * If you configured a [D1 binding](https://developers.cloudflare.com/workers/wrangler/configuration/#d1-databases) named `DB`, you access [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/prepared-statements/) methods via `env.DB`.



app/routes/home.tsxtsx
    
    
    import { env } from "cloudflare:workers";
    import { data } from "react-router";
    
    import type { Route } from "./+types/home";
    
    export async function loader() {
    	try {
    		const { results } = await env.DB.prepare(
    			"SELECT * FROM users LIMIT 5",
    		).run();
    		return { results };
    	} catch (error) {
    		return data({ error: "Failed to fetch users" }, { status: 500 });
    	}
    }
    
    export default function Home({ loaderData }: Route.ComponentProps) {
    	return (
    		<div style={{ fontFamily: "system-ui, sans-serif", lineHeight: "1.8" }}>
    			<h1>Welcome to React Router</h1>
    			<div>
    				A value from D1:
    				<pre>{JSON.stringify(loaderData)}</pre>
    			</div>
    		</div>
    	);
    }

[PreviousExport and save D1 database ↗︎](https://developers.cloudflare.com/workflows/examples/backup-d1/)[NextQuery D1 from Hono](https://developers.cloudflare.com/d1/examples/d1-and-hono/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/d1/examples/d1-and-remix.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
