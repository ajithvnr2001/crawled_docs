---
url: https://developers.cloudflare.com/workers-vpc/examples/private-database/
title: Connect to a private database \u00b7 Cloudflare Workers VPC
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:02.304247+00:00
---

# Connect to a private database · Cloudflare Workers VPC

> Source: https://developers.cloudflare.com/workers-vpc/examples/private-database/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers VPC](https://developers.cloudflare.com/workers-vpc/)
  3. /Examples
  4. /Connect to a private database



# Connect to a private database

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Set up a Cloudflare Tunnel2\. Create a TCP VPC Service3\. Create a Hyperdrive configuration4\. Bind Hyperdrive to a Worker5\. Query the database6\. Deploy and testNext steps

This example demonstrates how to query a private PostgreSQL database from a Worker using [Workers VPC](https://developers.cloudflare.com/workers-vpc/) and [Hyperdrive](https://developers.cloudflare.com/hyperdrive/). The Worker connects to a database that is not exposed to the public Internet, with Hyperdrive providing connection pooling and query acceleration.

## Prerequisites

  * A PostgreSQL database running in your private network (for example, on port 5432)
  * A [Cloudflare Tunnel](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/) connected to the private network where your database runs
  * A Cloudflare account with Workers VPC access



## 1\. Set up a Cloudflare Tunnel

If you do not already have a tunnel running in the same network as your database, create one.

  1. Go to the [Workers VPC dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/vpc/tunnels) and select the **Tunnels** tab.

  2. Select **Create** to create a tunnel.

  3. Enter a name for your tunnel and select **Save tunnel**.

  4. Choose your operating system and architecture. The dashboard will provide installation instructions.

  5. Follow the provided commands to download, install, and run `cloudflared` with your unique token.




The tunnel must be able to reach your database host and port from within the private network. For full tunnel documentation, refer to [Cloudflare Tunnel for Workers VPC](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/).

## 2\. Create a TCP VPC Service

Create a VPC Service of type `tcp` that points to your database:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf workers-vpc services create \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --host-ipv4 <YOUR_DATABASE_IP> \
      --host-network-tunnel-id <YOUR_TUNNEL_ID>

Wrangler
    
    
    npx wrangler vpc service create my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --ipv4 <YOUR_DATABASE_IP>

Replace `<YOUR_TUNNEL_ID>` with the tunnel ID from step 1 and `<YOUR_DATABASE_IP>` with the private IP address of your database (for example, `10.0.0.5`).

The command returns a service ID. Save this value for the next step.

Note

If your database uses a certificate signed by a private certificate authority (CA), or requires a client certificate, attach them to the VPC Service with `--tls-settings-certificate-authority` and `--tls-settings-client-certificate` in `cf`, or `--certificate-authority` and `--client-certificate` in Wrangler. Refer to [Custom CA and client certificates](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#custom-ca-and-client-certificates). For other verification options, refer to [TLS certificate verification mode](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#tls-certificate-verification-mode).

## 3\. Create a Hyperdrive configuration

Point Hyperdrive at the VPC Service you created:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf hyperdrive create \
      --name my-vpc-database \
      --origin-service-id <YOUR_VPC_SERVICE_ID> \
      --origin-database <DATABASE_NAME> \
      --origin-user <DATABASE_USER> \
      --origin-password <DATABASE_PASSWORD> \
      --origin-scheme postgresql

Wrangler
    
    
    npx wrangler hyperdrive create my-vpc-database \
      --service-id <YOUR_VPC_SERVICE_ID> \
      --database <DATABASE_NAME> \
      --user <DATABASE_USER> \
      --password <DATABASE_PASSWORD> \
      --scheme postgresql

Replace `<YOUR_VPC_SERVICE_ID>` with the service ID from step 2, and provide your database name, user, and password.

The command outputs a Hyperdrive configuration ID. Copy this for the next step.

## 4\. Bind Hyperdrive to a Worker

You must create a binding in your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)) for your Worker to connect to your Hyperdrive configuration. [Bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/) allow your Workers to access resources, such as Hyperdrive, on the Cloudflare Developer Platform.

To bind your Hyperdrive configuration to your Worker, add the Hyperdrive binding to your Worker configuration file:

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
      			id: "<YOUR_HYPERDRIVE_ID>", // the ID associated with the Hyperdrive you just created
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>" // the ID associated with the Hyperdrive you just created
    		}
    	]
    }
    
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"

Specifically:

  * The binding name you set will be used to reference this database in your Worker. In this guide, name your binding `HYPERDRIVE`.
  * The binding must be [a valid JavaScript variable name ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#variables). For example, `hyperdrive` or `productionDB` are both valid names.
  * Your binding is available in your Worker at `env.<BINDING_NAME>`.



To use a local database during development, add a local connection string (`dev.connectionString` in `cloudflare.config.ts` or `localConnectionString` in your Wrangler configuration file):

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
      			id: "<YOUR_HYPERDRIVE_ID>", // the ID associated with the Hyperdrive you just created
      			dev: {
      				connectionString: "<LOCAL_DATABASE_CONNECTION_URI>",
      			},
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>", // the ID associated with the Hyperdrive you just created
    			"localConnectionString": "<LOCAL_DATABASE_CONNECTION_URI>"
    		}
    	]
    }
    
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"
    localConnectionString = "<LOCAL_DATABASE_CONNECTION_URI>"

Note

For more information, refer to [Local development](https://developers.cloudflare.com/hyperdrive/configuration/local-development/).

## 5\. Query the database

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

## 6\. Deploy and test

Deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

Send a request to verify the connection:
    
    
    curl https://<YOUR_WORKER>.<YOUR_SUBDOMAIN>.workers.dev

A successful response returns a JSON array of rows from your database.

## Next steps

  * Learn more about [how Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/)
  * Configure [query caching](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/) for Hyperdrive
  * Review [VPC Service configuration options](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) including TLS certificate verification
  * Explore [other examples](https://developers.cloudflare.com/workers-vpc/examples/)



[PreviousAccess a private S3 bucket](https://developers.cloudflare.com/workers-vpc/examples/private-s3-bucket/)[NextConnect Workers to Cloudflare Mesh](https://developers.cloudflare.com/workers-vpc/examples/connect-to-cloudflare-mesh/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-vpc/examples/private-database.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
