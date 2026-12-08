---
url: https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/prisma-postgres/
title: Prisma Postgres \u00b7 Cloudflare Hyperdrive docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:47.353590+00:00
---

# Prisma Postgres · Cloudflare Hyperdrive docs

> Source: https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/prisma-postgres/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
  3. /…

Examples[Connect to PostgreSQL](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/)

  4. /Database Providers
  5. /Prisma Postgres



# Prisma Postgres

Connect Hyperdrive to a Prisma Postgres database.

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Allow Hyperdrive access Prisma Data Platform2\. Create a database configuration3\. Use Hyperdrive from your Worker4\. Configure Hyperdrive maximum connectionsNext steps

This example shows you how to connect Hyperdrive to a [Prisma Postgres ↗︎](https://www.prisma.io/postgres) database.

## 1\. Allow Hyperdrive access

You can connect Hyperdrive to any existing Prisma Postgres database by using your existing database connection string.

### Prisma Data Platform

  1. Go to the [**Prisma Data Platform Console** ↗︎](https://console.prisma.io/) and select the project (database) you wish to connect to.
  2. Select **Connect to your database** > **Any client**.
  3. Select **Generate database credentials**. Copy the connection string for your Prisma Postgres database.
  4. Edit the connection string to make it compatible with Hyperdrive.


  * Add the database name after the port. You may remove any query parameters, such as `?sslmode=require`.
  * The final string will look like:


    
    
    postgres://USERNAME:PASSWORD@HOSTNAME_OR_IP_ADDRESS:PORT/database_name

Note

An alternative to the Prisma Data Platform is to use the [`create-db` ↗︎](https://www.npmjs.com/package/create-db) package. This package will generate a quick temporary Prisma Postgres database for you to use.
    
    
    npx create-db@latest

With this connection string, you can now create a Hyperdrive database configuration.

## 2\. Create a database configuration

To configure Hyperdrive, you will need:

  * The IP address (or hostname) and port of your database.
  * The database username (for example, `hyperdrive-demo`) you configured in a previous step.
  * The password associated with that username.
  * The name of the database you want Hyperdrive to connect to. For example, `postgres`.



The Cloudflare dashboard and Wrangler accept the combination of these parameters in the common connection string format used by database drivers, while `cf` accepts them as individual flags:
    
    
    postgres://USERNAME:PASSWORD@HOSTNAME_OR_IP_ADDRESS:PORT/database_name

Most database providers will provide a connection string you can copy-and-paste directly into Hyperdrive.

To create a Hyperdrive configuration with the Cloudflare dashboard:

  1. In the Cloudflare dashboard, go to the **Hyperdrive** page.

[ Go to **Hyperdrive** ↗ ](https://dash.cloudflare.com/?to=/:account/workers/hyperdrive)
  2. Select **Create Configuration**.

  3. Fill out the form, including the connection string.

  4. Select **Create**.




To create a Hyperdrive configuration with the CLI:

  1. Open your terminal and create a Hyperdrive configuration:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

With the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), run `cf hyperdrive create`, replacing the placeholders with your database connection details:
         
         cf hyperdrive create \
           --name <NAME_OF_HYPERDRIVE_CONFIG> \
           --origin-scheme postgres \
           --origin-host <HOSTNAME_OR_IP_ADDRESS> \
           --origin-port 5432 \
           --origin-database <DATABASE_NAME> \
           --origin-user <USERNAME> \
           --origin-password <PASSWORD>

Wrangler

With the [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/), replace `<NAME_OF_HYPERDRIVE_CONFIG>` with a name for your Hyperdrive configuration and paste the connection string provided from your database host, or replace `user`, `password`, `HOSTNAME_OR_IP_ADDRESS`, `port`, and `database_name` placeholders with those specific to your database:
         
         npx wrangler hyperdrive create <NAME_OF_HYPERDRIVE_CONFIG> --connection-string="postgres://user:password@HOSTNAME_OR_IP_ADDRESS:PORT/database_name"

  2. Add the returned Hyperdrive ID to your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { bindings, defineConfig } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "hyperdrive-example",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-08",
         		env: {
         			HYPERDRIVE: bindings.hyperdrive({
         				id: "<ID OF THE CREATED HYPERDRIVE CONFIGURATION>",
         			}),
         		},
         	},
         });

Wrangler
         
         {
         	"$schema": "./node_modules/wrangler/config-schema.json",
         	"name": "hyperdrive-example",
         	"main": "src/index.ts",
         	"upload_source_maps": true,
         	// Set this to today's date
         	"compatibility_date": "2026-12-08",
         	"compatibility_flags": [
         		"nodejs_compat"
         	],
         	// Pasted from the output of `wrangler hyperdrive create <NAME_OF_HYPERDRIVE_CONFIG> --connection-string=[...]` above.
         	"hyperdrive": [
         		{
         			"binding": "HYPERDRIVE",
         			"id": "<ID OF THE CREATED HYPERDRIVE CONFIGURATION>"
         		}
         	]
         }
         
         "$schema" = "./node_modules/wrangler/config-schema.json"
         name = "hyperdrive-example"
         main = "src/index.ts"
         upload_source_maps = true
         # Set this to today's date
         compatibility_date = "2026-12-08"
         compatibility_flags = [ "nodejs_compat" ]
         
         [[hyperdrive]]
         binding = "HYPERDRIVE"
         id = "<ID OF THE CREATED HYPERDRIVE CONFIGURATION>"




Note

Hyperdrive will attempt to connect to your database with the provided credentials to verify they are correct before creating a configuration. If you encounter an error when attempting to connect, refer to Hyperdrive's [troubleshooting documentation](https://developers.cloudflare.com/hyperdrive/observability/troubleshooting/) to debug possible causes.

## 3\. Use Hyperdrive from your Worker

Install the `node-postgres` driver:

npmyarnpnpmbun
    
    
    npm i pg@>8.16.3
    
    
    yarn add pg@>8.16.3
    
    
    pnpm add pg@>8.16.3
    
    
    bun add pg@>8.16.3

Note

The minimum version of `node-postgres` required for Hyperdrive is `8.16.3`.

If using TypeScript, install the types package:

npmyarnpnpmbun
    
    
    npm i -D @types/pg
    
    
    yarn add -D @types/pg
    
    
    pnpm add -D @types/pg
    
    
    bun add -d @types/pg

Add the required Node.js compatibility flag and Hyperdrive binding to your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "hyperdrive-example",
    	entrypoint,
    	// Dates on or after 2026-08-04 enable nodejs_compat by default
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		HYPERDRIVE: bindings.hyperdrive({
    			id: "<YOUR_HYPERDRIVE_ID>",
    		}),
    	},
    },
    });

Wrangler
    
    
    {
    	// required for database drivers to function
    	"compatibility_flags": [
    		"nodejs_compat"
    	],
    	// Set this to today's date
    	"compatibility_date": "2026-12-08",
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>"
    		}
    	]
    }
    
    
    compatibility_flags = [ "nodejs_compat" ]
    # Set this to today's date
    compatibility_date = "2026-12-08"
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"

Create a new `Client` instance and pass the Hyperdrive `connectionString`:
    
    
    // filepath: src/index.ts
    import { Client } from "pg";
    
    export default {
    	async fetch(
    		request: Request,
    		env: Env,
    		ctx: ExecutionContext,
    	): Promise<Response> {
    		// Create a new client instance for each request. Hyperdrive maintains the
    		// underlying database connection pool, so creating a new client is fast.
    		const client = new Client({
    			connectionString: env.HYPERDRIVE.connectionString,
    		});
    
    		try {
    			// Connect to the database
    			await client.connect();
    
    			// Perform a simple query
    			const result = await client.query("SELECT * FROM pg_tables");
    
    			return Response.json({
    				success: true,
    				result: result.rows,
    			});
    		} catch (error: any) {
    			console.error("Database error:", error.message);
    
    			return new Response("Internal error occurred", { status: 500 });
    		}
    	},
    };

## 4\. Configure Hyperdrive maximum connections

Prisma Postgres has limits on the number of direct connections that can be made to the database using Hyperdrive. Refer to [Prisma Postgres limits ↗︎](https://www.prisma.io/docs/postgres/database/direct-connections?utm_source=website&utm_medium=postgres-page#connection-limit).

Note

There are two limits to consider here.

  * Origin database's connection limit, set by the origin database provider. This is the maximum number of direct database connections that can be made to the origin database.
  * Hyperdrive's origin connection limit, set by Hyperdrive. This is the maximum number of database connections that Hyperdrive can make to your origin database (in this case, Prisma Postgres).



Hyperdrive's origin connection limit should be lower than the Prisma Postgres connection limit, since Hyperdrive's origin connection limit is a soft limit, and Hyperdrive may create more connections if there are network disruptions that prevent existing connections from being used.

  1. From the [Cloudflare Hyperdrive dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/hyperdrive), select your newly created Hyperdrive configuration.
  2. Go to **Settings**.
  3. In **Origin connection limit** , select **Edit Settings** , and set your maximum connections to a number that is lower than your Prisma connection limit.



The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

  1. Update your existing Hyperdrive configuration with `--origin-connection-limit`:
         
         cf hyperdrive edit <HYPERDRIVE_ID> --origin-connection-limit 10

Replace `<HYPERDRIVE_ID>` with your Hyperdrive configuration ID and set the connection limit to a number that is less than your Prisma connection limit.

  2. Verify the configuration change:
         
         cf hyperdrive get <HYPERDRIVE_ID>




Wrangler

  1. Edit your existing Hyperdrive configuration with the `--origin-connection-limit` parameter:
         
         npx wrangler hyperdrive update <HYPERDRIVE_ID> --origin-connection-limit=10

Replace `<HYPERDRIVE_ID>` with your Hyperdrive configuration ID and set the connection limit to a number that is less than your Prisma connection limit.

  2. Verify the configuration change:
         
         npx wrangler hyperdrive get <HYPERDRIVE_ID>




Note

When connecting to a Prisma Postgres database with Hyperdrive, you should use a driver like [node-postgres (pg)](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-drivers-and-libraries/node-postgres/) or [Postgres.js](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-drivers-and-libraries/postgres-js/) to connect directly to the underlying PostgreSQL database, instead of the Prisma Accelerate extension. Hyperdrive is optimized for database access for Workers, and connects directly to your database to perform global connection pooling and fast query routing.

## Next steps

  * Learn more about [How Hyperdrive Works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/).
  * Refer to the [troubleshooting guide](https://developers.cloudflare.com/hyperdrive/observability/troubleshooting/) to debug common issues.
  * Understand more about other [storage options](https://developers.cloudflare.com/workers/platform/storage-options/) available to Cloudflare Workers.



[PreviousAzure Database](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/azure/)[NextGoogle Cloud SQL](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/postgres-database-providers/google-cloud-sql/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/hyperdrive/examples/connect-to-postgres/postgres-database-providers/prisma-postgres.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
