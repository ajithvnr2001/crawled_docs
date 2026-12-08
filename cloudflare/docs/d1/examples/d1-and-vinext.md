---
url: https://developers.cloudflare.com/d1/examples/d1-and-vinext/
title: Query D1 from vinext \u00b7 Cloudflare D1 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:42.507603+00:00
---

# Query D1 from vinext · Cloudflare D1 docs

> Source: https://developers.cloudflare.com/d1/examples/d1-and-vinext/

  1. [Home](https://developers.cloudflare.com/)
  2. /[D1](https://developers.cloudflare.com/d1/)
  3. /Examples
  4. /Query D1 from vinext



# Query D1 from vinext

Query your D1 database from a vinext (Next.js) application on Cloudflare Workers.

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Create or initialize a vinext project2\. Create and bind a D1 database3\. Create a table and seed local data4\. Query D1 from your application5\. Develop and deployRelated resources

[vinext](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/) runs Next.js applications on Vite and Cloudflare Workers. Because `@cloudflare/vite-plugin` runs the server environment inside the Workers runtime, you can import `env` directly from `cloudflare:workers` to query a D1 database from React Server Components, Route Handlers, and Server Actions — without `getPlatformProxy()` or a custom Worker entrypoint.

## 1\. Create or initialize a vinext project

Create a new Cloudflare Workers-ready vinext application (select **Cloudflare** when prompted for the target platform, or pass `--platform cloudflare`):

npmyarnpnpm
    
    
    npm create vinext-app@latest -- my-d1-app
    
    
    yarn create vinext-app my-d1-app
    
    
    pnpm create vinext-app@latest my-d1-app

Or add vinext to an existing Next.js project:

npmyarnpnpm
    
    
    npx vinext init
    
    
    yarn dlx vinext init
    
    
    pnpx vinext init

Both commands configure `vite.config.ts` and `cloudflare.config.ts` for Cloudflare Workers and the Cloudflare CLI (`cf`).

## 2\. Create and bind a D1 database

Create a D1 database (note the `uuid` returned in the JSON output):
    
    
    cf d1 create --name my-db

Add the `DB` binding under `worker.env` in `cloudflare.config.ts`:

cloudflare.config.tsts
    
    
    import { bindings, defineConfig, defineWorker } from "cf/config";
    
    export default defineConfig({
    	worker: defineWorker({
    		// ...existing worker configuration
    		env: {
    			// ...existing bindings
    			DB: bindings.d1({
    				id: "<DATABASE_ID>",
    				name: "my-db",
    			}),
    		},
    	}),
    });

Note

`id` is optional in `bindings.d1()` if you prefer `cf deploy` to provision the database automatically. Provide `id` explicitly when targeting an existing database or running `cf d1` CLI commands against it.

Binding types are generated automatically in `.cloudflare/types` during development and builds. Make sure `.cloudflare/types` is included in `tsconfig.json`, and run `cf workers types` before running a standalone type-check.

## 3\. Create a table and seed local data

Create a `users` table and insert a sample row in your local development database:
    
    
    cf d1 raw <DATABASE_ID> --sql "CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, email TEXT NOT NULL); INSERT INTO users (name, email) VALUES ('Ada Lovelace', 'ada@example.com');" --local

Before deploying, apply your schema to your remote database using `cf d1 query <DATABASE_ID> --sql "..."` (without `--local`) or [D1 migrations](https://developers.cloudflare.com/d1/reference/migrations/).

## 4\. Query D1 from your application

Import `env` from `cloudflare:workers` and call the [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/prepared-statements/) directly from a React Server Component or a Route Handler:

app/page.tsxtsx
    
    
    import { env } from "cloudflare:workers";
    
    interface User {
    	id: number;
    	name: string;
    	email: string;
    }
    
    export default async function UsersPage() {
    	const { results } = await env.DB.prepare(
    		"SELECT id, name, email FROM users LIMIT 10",
    	).all<User>();
    
    	return (
    		<main>
    			<h1>Users</h1>
    			<ul>
    				{results.map((user) => (
    					<li key={user.id}>
    						{user.name} ({user.email})
    					</li>
    				))}
    			</ul>
    		</main>
    	);
    }

app/api/users/route.tsts
    
    
    import { env } from "cloudflare:workers";
    import { NextResponse } from "next/server";
    
    export async function GET() {
    	try {
    		const { results } = await env.DB.prepare(
    			"SELECT id, name, email FROM users LIMIT 10",
    		).all();
    		return NextResponse.json({ users: results });
    	} catch {
    		return NextResponse.json(
    			{ error: "Failed to fetch users" },
    			{ status: 500 },
    		);
    	}
    }
    
    export async function POST(request: Request) {
    	const { name, email } = (await request.json()) as {
    		name: string;
    		email: string;
    	};
    
    	const result = await env.DB.prepare(
    		"INSERT INTO users (name, email) VALUES (?, ?)",
    	)
    		.bind(name, email)
    		.run();
    
    	return NextResponse.json(
    		{ id: result.meta.last_row_id, name, email },
    		{ status: 201 },
    	);
    }

## 5\. Develop and deploy

Start the local development server (use `dev:vinext` if you added vinext to an existing Next.js project):

npmyarnpnpm
    
    
    npm run dev
    
    
    yarn run dev
    
    
    pnpm run dev

Deploy your application to Cloudflare Workers:

npmyarnpnpm
    
    
    npx @vinext/cloudflare deploy
    
    
    yarn dlx @vinext/cloudflare deploy
    
    
    pnpx @vinext/cloudflare deploy

## Related resources

  * [Next.js with vinext on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)
  * [D1 Workers Binding API](https://developers.cloudflare.com/d1/worker-api/prepared-statements/)
  * [D1 migrations](https://developers.cloudflare.com/d1/reference/migrations/)



[PreviousExport and save D1 database ↗︎](https://developers.cloudflare.com/workflows/examples/backup-d1/)[NextQuery D1 from Hono](https://developers.cloudflare.com/d1/examples/d1-and-hono/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/d1/examples/d1-and-vinext.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
