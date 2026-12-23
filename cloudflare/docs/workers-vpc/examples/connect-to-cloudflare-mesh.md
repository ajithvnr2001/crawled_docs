---
url: https://developers.cloudflare.com/workers-vpc/examples/connect-to-cloudflare-mesh/
title: Connect Workers to Cloudflare Mesh \u00b7 Cloudflare Workers VPC
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:50.079873+00:00
---

# Connect Workers to Cloudflare Mesh · Cloudflare Workers VPC

> Source: https://developers.cloudflare.com/workers-vpc/examples/connect-to-cloudflare-mesh/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers VPC](https://developers.cloudflare.com/workers-vpc/)
  3. /Examples
  4. /Connect Workers to Cloudflare Mesh



# Connect Workers to Cloudflare Mesh

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Configure your Worker2\. Implement the Worker TCP connections3\. Deploy and testNext steps

This example uses a VPC Network binding with [Cloudflare Mesh](https://developers.cloudflare.com/mesh/) (formerly WARP Connector) to connect through your account's default [virtual network](https://developers.cloudflare.com/cloudflare-one/networks/virtual-networks/). It does not require pre-registering individual hosts or specifying a Cloudflare Tunnel UUID.

The `cf1:network` selector uses your account's default virtual network. Your Worker can reach destinations routed through that network, including Mesh nodes, client devices, subnet or hostname routes announced through Cloudflare Tunnel or Cloudflare Mesh, and destinations connected through a [Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/) on-ramp (GRE, IPsec, or CNI). To select another configured virtual network, refer to [VPC Networks configuration](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/).

## Prerequisites

  * Credentials with [Connectivity Directory Admin](https://developers.cloudflare.com/workers-vpc/api/#required-roles) on the Worker's account
  * A [Cloudflare Mesh](https://developers.cloudflare.com/mesh/) node connected to your private network
  * Private services running behind your Mesh node (for example, an internal API, database, or web application)



## 1\. Configure your Worker

Bind your Worker to Cloudflare Mesh using `cf1:network` in your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.js" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "mesh-gateway",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-23",
    	env: {
    		MESH: bindings.vpcNetwork({
    			networkId: "cf1:network",
    			dev: { remote: true },
    		}),
    	},
    },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "mesh-gateway",
    	"main": "src/index.js",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-23",
    	"vpc_networks": [
    		{
    			"binding": "MESH",
    			"network_id": "cf1:network",
    			"remote": true
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "mesh-gateway"
    main = "src/index.js"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-23"
    
    [[vpc_networks]]
    binding = "MESH"
    network_id = "cf1:network"
    remote = true

This binding can reach services routed through your account's default virtual network, including services behind Cloudflare Tunnel, Mesh nodes, and Cloudflare WAN on-ramps.

## 2\. Implement the Worker

Use the VPC Network binding to access services by private IP address. Cloudflare Mesh currently supports IP-based routing only.

index.jsjs
    
    
    // You can target a Mesh node directly by its Mesh IP or any private IP
    // on a subnet route behind the node
    const SERVICE_IP = "10.0.1.50";
    const SERVICE_PORT = 8080;
    
    export default {
    	async fetch(request, env, ctx) {
    		try {
    			const response = await env.MESH.fetch(
    				`http://${SERVICE_IP}:${SERVICE_PORT}/api/data`,
    			);
    			return response;
    		} catch (error) {
    			// fetch() throws if the VPC Network cannot connect to the target
    			return new Response("Service unavailable", { status: 503 });
    		}
    	},
    };

Unlike [VPC Services](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/), the URL you pass to `fetch()` or the address you pass to `connect()` determines the actual destination. You can reach any IP and port accessible through your Mesh network without creating separate bindings for each service.

### TCP connections

You can also use `connect()` to open raw TCP sockets to non-HTTP services through the same binding:

index.jsjs
    
    
    // You can target a Mesh node directly by its Mesh IP or any private IP
    // on a subnet route behind the node
    const REDIS_IP = "10.0.1.50";
    const REDIS_PORT = 6379;
    
    export default {
    	async fetch(request, env, ctx) {
    		try {
    			const socket = env.MESH.connect(`${REDIS_IP}:${REDIS_PORT}`);
    
    			// Rejects if the VPC Network cannot connect to the target
    			await socket.opened;
    
    			const writer = socket.writable.getWriter();
    			await writer.write(new TextEncoder().encode("PING\r\n"));
    			await writer.close();
    
    			return new Response(socket.readable);
    		} catch (error) {
    			// The VPC Network could not connect to the target
    			return new Response("Service unavailable", { status: 503 });
    		}
    	},
    };

## 3\. Deploy and test

Deploy your Worker and verify it can reach your private services:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy
    
    
    # Test accessing the internal user API
    curl https://mesh-gateway.workers.dev/api/users
    
    # Test accessing metrics by private IP
    curl https://mesh-gateway.workers.dev/api/metrics

## Next steps

  * Learn more about [VPC Networks](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/) configuration options
  * Refer to the [Workers Binding API](https://developers.cloudflare.com/workers-vpc/api/) reference
  * [Set up Cloudflare Mesh](https://developers.cloudflare.com/mesh/get-started/) for your account
  * Explore [other examples](https://developers.cloudflare.com/workers-vpc/examples/)



[PreviousConnect to a private database](https://developers.cloudflare.com/workers-vpc/examples/private-database/)[NextRoute to private services from Workers](https://developers.cloudflare.com/workers-vpc/examples/route-across-private-services/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-vpc/examples/connect-to-cloudflare-mesh.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
