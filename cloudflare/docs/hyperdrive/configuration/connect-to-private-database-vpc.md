---
url: https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/
title: Connect to a private database using Workers VPC (Recommended) \u00b7 Cloudflare Hyperdrive docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:20.487200+00:00
---

# Connect to a private database using Workers VPC (Recommended) · Cloudflare Hyperdrive docs

> Source: https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database-vpc/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)
  3. /Configuration
  4. /Connect to a private database using Workers VPC (Recommended)



# Connect to a private database using Workers VPC (Recommended)

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow it worksBefore you startPrerequisites1\. Set up a Cloudflare Tunnel2\. Create a TCP VPC Service TLS certificate verification Private CA and client certificates3\. Create a Hyperdrive configuration4\. Bind Hyperdrive to a Worker5\. Query the databaseNext steps

[Workers VPC](https://developers.cloudflare.com/workers-vpc/) provides a way to connect Hyperdrive to a private database without configuring Cloudflare Access applications or service tokens. Instead, you create a TCP [VPC Service](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) that points to your database and pass its service ID to Hyperdrive.

For the Tunnel and Access approach, refer to [Connect to a private database using Tunnel](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database/).

## How it works

When your database is isolated within a private network (such as a [virtual private cloud ↗︎](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud) or an on-premise network), you must enable a secure connection from your network to Cloudflare.

  * [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) is used to establish a secure outbound connection from your private network to Cloudflare.
  * A [VPC Service](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) is used to route traffic from your Worker through the tunnel to your database, without requiring Cloudflare Access applications or service tokens.



A request from the Cloudflare Worker to the origin database goes through Hyperdrive, the VPC Service, and the Cloudflare Tunnel established by `cloudflared`. `cloudflared` must be running in the private network in which your database is accessible.
    
    
    flowchart LR
        A[Cloudflare Worker] --> B[Hyperdrive] --> C[VPC Service] --> D[Cloudflare Tunnel] --> E[Private Database]
    

## Before you start

All of the tutorials assume you have already completed the [Get started guide](https://developers.cloudflare.com/workers/get-started/guide/), which gets you set up with a Cloudflare Workers account, [C3 ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/packages/create-cloudflare), and [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/).

## Prerequisites

  * A database in your private network, [configured to use TLS/SSL](https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/#supported-tls-ssl-modes).
  * A [Cloudflare Tunnel](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/) running in a network that can reach your database.
  * The **Connectivity Directory Admin** role on your Cloudflare account to create VPC Services.



## 1\. Set up a Cloudflare Tunnel

If you do not already have a tunnel running in the same network as your database, create one.

  1. Go to the [Workers VPC dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/vpc/tunnels) and select the **Tunnels** tab.

  2. Select **Create** to create a tunnel.

  3. Enter a name for your tunnel and select **Save tunnel**.

  4. Choose your operating system and architecture. The dashboard will provide installation instructions.

  5. Follow the provided commands to download, install, and run `cloudflared` with your unique token.




The tunnel must be able to reach your database host and port from within the private network.

For full tunnel documentation, refer to [Cloudflare Tunnel for Workers VPC](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/).

## 2\. Create a TCP VPC Service

Create a VPC Service of type `tcp` that points to your database. Set the `--app-protocol` flag to `postgresql` or `mysql` so that Hyperdrive can optimize connections.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf workers-vpc services create \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --host-network-tunnel-id <YOUR_TUNNEL_ID> \
      --host-ipv4 <YOUR_DATABASE_IP>

Wrangler
    
    
    npx wrangler vpc service create my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --ipv4 <YOUR_DATABASE_IP>

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf workers-vpc services create \
      --name my-mysql-db \
      --type tcp \
      --tcp-port 3306 \
      --app-protocol mysql \
      --host-network-tunnel-id <YOUR_TUNNEL_ID> \
      --host-ipv4 <YOUR_DATABASE_IP>

Wrangler
    
    
    npx wrangler vpc service create my-mysql-db \
      --type tcp \
      --tcp-port 3306 \
      --app-protocol mysql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --ipv4 <YOUR_DATABASE_IP>

Replace:

  * `<YOUR_TUNNEL_ID>` with the tunnel ID from step 1.
  * `<YOUR_DATABASE_IP>` with the private IP address of your database (for example, `10.0.0.5`). To use a DNS hostname instead of an IP address, pass `--host-hostname <YOUR_DATABASE_HOSTNAME>` and `--host-resolver-network-tunnel-id <YOUR_TUNNEL_ID>` instead of `--host-ipv4` and `--host-network-tunnel-id` in `cf` (or `--hostname` instead of `--ipv4` in Wrangler).



The command will return a service ID. Save this value for the next step.

You can also create a TCP VPC Service from the [Workers VPC dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers/vpc). Refer to [VPC Services](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) for all configuration options.

### TLS certificate verification

Unlike Hyperdrive, which does not verify the origin server certificate by default, Workers VPC defaults to `verify_full` — it verifies both the certificate chain and the hostname. If your database uses a self-signed certificate or a certificate from a private certificate authority (CA), the TLS handshake will fail unless you adjust the verification mode.

For databases with self-signed certificates, set the certificate verification mode when creating the VPC Service:

  * `verify_ca` — Verifies the certificate chain but skips hostname verification. Use this when your database has a certificate signed by a CA you control but the hostname does not match the certificate.
  * `disabled` — Skips certificate verification entirely. Use this only for development or testing.



The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Create a VPC Service for a PostgreSQL database with `verify_ca`:
    
    
    cf workers-vpc services create \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --host-network-tunnel-id <YOUR_TUNNEL_ID> \
      --host-ipv4 <YOUR_DATABASE_IP> \
      --tls-settings-cert-verification-mode verify_ca

To change the verification mode of an existing VPC Service, inspect its current settings with `cf workers-vpc services get <YOUR_SERVICE_ID>` first, then run `cf workers-vpc services update` (a full `PUT` replacement that requires the service's full configuration):
    
    
    cf workers-vpc services update <YOUR_SERVICE_ID> \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --host-network-tunnel-id <YOUR_TUNNEL_ID> \
      --host-ipv4 <YOUR_DATABASE_IP> \
      --tls-settings-cert-verification-mode verify_ca

Wrangler

Create a VPC Service for a PostgreSQL database with `verify_ca`:
    
    
    npx wrangler vpc service create my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --ipv4 <YOUR_DATABASE_IP> \
      --cert-verification-mode verify_ca

To change the verification mode of an existing VPC Service, use [`wrangler vpc service update`](https://developers.cloudflare.com/workers-vpc/reference/cli-commands/#vpc-service-update):
    
    
    npx wrangler vpc service update <YOUR_SERVICE_ID> \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --ipv4 <YOUR_DATABASE_IP> \
      --cert-verification-mode verify_ca

For the full list of verification modes, refer to [TLS certificate verification mode](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#tls-certificate-verification-mode).

### Private CA and client certificates

If your database uses a certificate signed by a private CA (for example, the Amazon RDS CA bundle), or requires a client certificate, upload the certificates and attach them to the VPC Service instead of weakening verification:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ssl mtls-certificates create --ca --certificates="$(cat ./db-ca.pem)" --name db-ca
    cf ssl mtls-certificates create --ca=false --certificates="$(cat ./client.pem)" --private-key="$(cat ./client-key.pem)" --name db-client
    
    cf workers-vpc services create \
      --name my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --host-resolver-network-tunnel-id <YOUR_TUNNEL_ID> \
      --host-hostname <YOUR_DATABASE_HOSTNAME> \
      --tls-settings-certificate-authority <CA_CERTIFICATE_ID> \
      --tls-settings-client-certificate <CLIENT_CERTIFICATE_ID> \
      --tls-settings-cert-verification-mode verify_full

Wrangler
    
    
    npx wrangler cert upload certificate-authority --ca-cert ./db-ca.pem --name db-ca
    npx wrangler cert upload mtls-certificate --cert ./client.pem --key ./client-key.pem --name db-client
    
    npx wrangler vpc service create my-postgres-db \
      --type tcp \
      --tcp-port 5432 \
      --app-protocol postgresql \
      --tunnel-id <YOUR_TUNNEL_ID> \
      --hostname <YOUR_DATABASE_HOSTNAME> \
      --certificate-authority <CA_CERTIFICATE_ID> \
      --client-certificate <CLIENT_CERTIFICATE_ID> \
      --cert-verification-mode verify_full

Omit the client certificate flag if your database does not require client certificate authentication. Refer to [Custom CA and client certificates](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#custom-ca-and-client-certificates) for all options, including the dashboard, the API, and certificate rotation. In the dashboard, you can upload and select both certificates in the **TLS settings** of the VPC Service.

## 3\. Create a Hyperdrive configuration

Point Hyperdrive at the VPC Service you created instead of providing a public origin host or port. Hyperdrive routes traffic through the VPC Service.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf hyperdrive create \
      --name <YOUR_CONFIG_NAME> \
      --origin-service-id <YOUR_VPC_SERVICE_ID> \
      --origin-database <DATABASE_NAME> \
      --origin-user <DATABASE_USER> \
      --origin-password <DATABASE_PASSWORD> \
      --origin-scheme postgresql

Wrangler
    
    
    npx wrangler hyperdrive create <YOUR_CONFIG_NAME> \
      --service-id <YOUR_VPC_SERVICE_ID> \
      --database <DATABASE_NAME> \
      --user <DATABASE_USER> \
      --password <DATABASE_PASSWORD> \
      --scheme postgresql

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf hyperdrive create \
      --name <YOUR_CONFIG_NAME> \
      --origin-service-id <YOUR_VPC_SERVICE_ID> \
      --origin-database <DATABASE_NAME> \
      --origin-user <DATABASE_USER> \
      --origin-password <DATABASE_PASSWORD> \
      --origin-scheme mysql

Wrangler
    
    
    npx wrangler hyperdrive create <YOUR_CONFIG_NAME> \
      --service-id <YOUR_VPC_SERVICE_ID> \
      --database <DATABASE_NAME> \
      --user <DATABASE_USER> \
      --password <DATABASE_PASSWORD> \
      --scheme mysql

Replace:

  * `<YOUR_VPC_SERVICE_ID>` with the service ID from step 2.
  * `<DATABASE_NAME>` with the name of your database.
  * `<DATABASE_USER>` and `<DATABASE_PASSWORD>` with your database credentials.



If successful, the command will output a Hyperdrive configuration with an `id` field. Copy this ID for the next step.

Note

You cannot combine a VPC Service ID (`--origin-service-id` in `cf`, `--service-id` in Wrangler) with host, port, connection string, or Cloudflare Access flags. To switch an existing Hyperdrive configuration to a VPC Service, run `cf hyperdrive replace <HYPERDRIVE_ID>` with `--origin-service-id` and the full origin fields (or `wrangler hyperdrive update` with `--service-id`).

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
      	compatibilityDate: "2026-12-09",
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
      	compatibilityDate: "2026-12-09",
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

Use [node-postgres ↗︎](https://node-postgres.com/) (`pg`) to send a test query.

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
    	compatibilityDate: "2026-12-09",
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
    	"compatibility_date": "2026-12-09",
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>"
    		}
    	]
    }
    
    
    compatibility_flags = [ "nodejs_compat" ]
    # Set this to today's date
    compatibility_date = "2026-12-09"
    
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

Deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

If you receive a list of `pg_tables` from your database when you access your deployed Worker, Hyperdrive is connected to your private database through Workers VPC.

Use [mysql2 ↗︎](https://github.com/sidorares/node-mysql2) to send a test query.

Install the [mysql2 ↗︎](https://github.com/sidorares/node-mysql2) driver:

npmyarnpnpmbun
    
    
    npm i mysql2@>3.13.0
    
    
    yarn add mysql2@>3.13.0
    
    
    pnpm add mysql2@>3.13.0
    
    
    bun add mysql2@>3.13.0

Note

`mysql2` v3.13.0 or later is required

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
    	compatibilityDate: "2026-12-09",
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
    	"compatibility_date": "2026-12-09",
    	"hyperdrive": [
    		{
    			"binding": "HYPERDRIVE",
    			"id": "<YOUR_HYPERDRIVE_ID>"
    		}
    	]
    }
    
    
    compatibility_flags = [ "nodejs_compat" ]
    # Set this to today's date
    compatibility_date = "2026-12-09"
    
    [[hyperdrive]]
    binding = "HYPERDRIVE"
    id = "<YOUR_HYPERDRIVE_ID>"

Create a new `connection` instance and pass the Hyperdrive parameters:
    
    
    // mysql2 v3.13.0 or later is required
    import { createConnection } from "mysql2/promise";
    
    export default {
    	async fetch(request, env, ctx): Promise<Response> {
    		// Create a new connection on each request. Hyperdrive maintains the underlying
    		// database connection pool, so creating a new connection is fast.
    		const connection = await createConnection({
    			host: env.HYPERDRIVE.host,
    			user: env.HYPERDRIVE.user,
    			password: env.HYPERDRIVE.password,
    			database: env.HYPERDRIVE.database,
    			port: env.HYPERDRIVE.port,
    
    			// Required to enable mysql2 compatibility for Workers
    			disableEval: true,
    		});
    
    		try {
    			// Sample query
    			const [results, fields] = await connection.query("SHOW tables;");
    
    			// Return result rows as JSON
    			return Response.json({ results, fields });
    		} catch (e) {
    			console.error(e);
    			return Response.json(
    				{ error: e instanceof Error ? e.message : e },
    				{ status: 500 },
    			);
    		}
    	},
    } satisfies ExportedHandler<Env>;

Note

The minimum version of `mysql2` required for Hyperdrive is `3.13.0`.

Deploy your Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

If you receive a list of tables from your database when you access your deployed Worker, Hyperdrive is connected to your private database through Workers VPC.

## Next steps

  * Learn more about [how Hyperdrive works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/).
  * Configure [query caching](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/) for Hyperdrive.
  * Review [VPC Service configuration options](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/) including TLS certificate verification.
  * Set up [high availability tunnels](https://developers.cloudflare.com/workers-vpc/configuration/tunnel/hardware-requirements/) for production workloads.
  * [Troubleshoot common issues](https://developers.cloudflare.com/hyperdrive/observability/troubleshooting/) when connecting a database to Hyperdrive.



[PreviousConnection pooling](https://developers.cloudflare.com/hyperdrive/concepts/connection-pooling/)[NextConnect to a private database using Tunnel](https://developers.cloudflare.com/hyperdrive/configuration/connect-to-private-database/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/hyperdrive/configuration/connect-to-private-database-vpc.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
