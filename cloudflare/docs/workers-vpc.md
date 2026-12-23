---
url: https://developers.cloudflare.com/workers-vpc/
title: Overview \u00b7 Cloudflare Workers VPC
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:50.794177+00:00
---

# Overview · Cloudflare Workers VPC

> Source: https://developers.cloudflare.com/workers-vpc/

  1. [Home](https://developers.cloudflare.com/)
  2. /Workers VPC



# Cloudflare Workers VPC

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse cases Access private APIs from Workers applications API gateway Internal tooling, agents, dashboards Apply Zero Trust controls to Worker egressGet startedRelated products

Securely connect your private cloud to Cloudflare to build cross-cloud apps.

Available on Free and Paid plans

Workers VPC allows you to connect your Workers to your private APIs, services, and databases in external clouds (AWS, Azure, GCP, on-premise, and others) that are not accessible from the public Internet.

**[VPC Services](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/)** let you bind to a specific host and port in your private network. Connect a [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) to your infrastructure, register each target as a VPC Service, and use the [binding API](https://developers.cloudflare.com/workers-vpc/api/) from your Worker. VPC Services support HTTP via `fetch()`, and TCP via [`connect()`](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/) or through [Hyperdrive](https://developers.cloudflare.com/hyperdrive/) for databases.

**[VPC Networks](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/)** give Workers broader access — bind to an entire [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/), [Cloudflare Mesh](https://developers.cloudflare.com/mesh/) network, or [Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/) on-ramp (GRE, IPsec, CNI) without pre-registering individual hosts. Use `cf1:network` to select your account's default virtual network, or `cf1:vnet:<UUID>` to select a specific configured virtual network. The URL or address you pass at runtime determines the destination. VPC Networks support HTTP via `fetch()` and TCP via [`connect()`](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/), with or without TLS, for non-HTTP services like Redis, MQTT, and custom protocols. The same binding can also egress to public Internet destinations through [Cloudflare Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/), with your Zero Trust policies and logs applied.

[Worker](https://developers.cloudflare.com/workers/)

Bind via [`vpc_services`](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/)or[`vpc_networks`](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/)

[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)

Reach private applications or networks through `cloudflared`

[Cloudflare Mesh](https://developers.cloudflare.com/mesh/)

Workers VPC can use the default or a specific virtual network

[Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/)

Reach destinations through GRE, IPsec, or CNI on-ramps

[Cloudflare Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)

Public Internet, Mesh, and WAN traffic flows through Gateway, with policies enforced and traffic [logged](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/gateway-logs/).

[DNS](https://developers.cloudflare.com/cloudflare-one/traffic-controls/dns-policies/)[HTTP](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/)[Network](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/)

Private services

APIs, databases, hosts in your network — reachable via any on-ramp

Public Internet

Reachable directly through Gateway with `cf1:network`, no on-ramp required

Note

Workers VPC is currently in beta. Features and APIs may change before general availability. While in beta, Workers VPC is available for free to all Workers plans.

Public Internet egress does not need an on-ramp

A Cloudflare Tunnel, Cloudflare Mesh node, or Cloudflare WAN on-ramp is only required to reach **private** destinations. To send a Worker's traffic to public Internet destinations through Cloudflare Gateway, bind to `cf1:network` and call the binding's `fetch()`. You do not need to deploy a Tunnel, Mesh node, or WAN on-ramp first. Refer to [Egress to the public Internet](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/#egress-to-the-public-internet).

src/index.jsjs
    
    
    export default {
    	async fetch(request, env, ctx) {
    		// Access your private API through the service binding
    		const response = await env.PRIVATE_API.fetch(
    			"http://internal-api.company.local/data",
    		);
    
    		// Process the response from your private network
    		const data = await response.json();
    
    		return new Response(JSON.stringify(data), {
    			headers: { "content-type": "application/json" },
    		});
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(request, env, ctx): Promise<Response> {
    		// Access your private API through the service binding
    		const response = await env.PRIVATE_API.fetch(
    			"http://internal-api.company.local/data",
    		);
    
    		// Process the response from your private network
    		const data = await response.json();
    
    		return new Response(JSON.stringify(data), {
    			headers: { "content-type": "application/json" },
    		});
    	},
    } satisfies ExportedHandler<Env>;

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
      worker: {
      	name: "my-worker",
      	entrypoint,
      	// Set this to today's date
      	compatibilityDate: "2026-12-23",
      	env: {
      		PRIVATE_API: bindings.vpcService({
      			id: "<YOUR_SERVICE_ID>",
      			dev: { remote: true },
      		}),
      	},
      },
    });

Wrangler
    
    
    {
    	"$schema": "./node_modules/wrangler/config-schema.json",
    	"name": "my-worker",
    	"main": "src/index.ts",
    	"upload_source_maps": true,
    	// Set this to today's date
    	"compatibility_date": "2026-12-23",
    	"vpc_services": [
    		{
    			"binding": "PRIVATE_API",
    			"service_id": "<YOUR_SERVICE_ID>",
    			"remote": true
    		}
    	]
    }
    
    
    "$schema" = "./node_modules/wrangler/config-schema.json"
    name = "my-worker"
    main = "src/index.ts"
    upload_source_maps = true
    # Set this to today's date
    compatibility_date = "2026-12-23"
    
    [[vpc_services]]
    binding = "PRIVATE_API"
    service_id = "<YOUR_SERVICE_ID>"
    remote = true

Choosing a connector

[Cloudflare Mesh](https://developers.cloudflare.com/mesh/) is the default connector for private access and private networks. To publish an HTTP application on the public Internet, use [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/). For code on Cloudflare, use [Workers VPC](https://developers.cloudflare.com/workers-vpc/). For whole sites, use [Cloudflare WAN](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-wan/). To compare them, refer to [Connector selection](https://developers.cloudflare.com/cloudflare-one/networks/connectors/choose-a-connector/).

## Use cases

### Access private APIs from Workers applications

Deploy APIs or full-stack applications to Workers that connect to private authentication services, CMS systems, internals APIs, and more. Your Workers applications run globally with optimized access to the backend services of your private network.

### API gateway

Route requests to internal microservices in your private network based on URL paths. Centralize access control and load balancing for multiple private services on Workers.

### Internal tooling, agents, dashboards

Build employee-facing applications and MCP servers that aggregate data from multiple private services. Create unified dashboards, admin panels, and internal tools without exposing backend systems.

### Apply Zero Trust controls to Worker egress

Route public Internet traffic from your Workers through [Cloudflare Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/) so existing DNS, HTTP, Network, and egress policies — and the corresponding logs — apply to programmatic compute the same way they apply to your workforce. Stop a Worker from reaching unwanted destinations without writing custom proxy logic.

## Get started

### [Set up Workers VPC](https://developers.cloudflare.com/workers-vpc/get-started/)

Connect your first Worker to a service in your private network.

### [Explore examples](https://developers.cloudflare.com/workers-vpc/examples/)

Connect to private APIs, databases, S3 buckets, and Cloudflare Mesh.

### [Configure Workers VPC](https://developers.cloudflare.com/workers-vpc/configuration/)

Configure VPC Services, VPC Networks, and Cloudflare Tunnel.

### [Review the API](https://developers.cloudflare.com/workers-vpc/api/)

Use VPC Service and VPC Network bindings in your Worker.

## Related products

[Workers](https://developers.cloudflare.com/workers/)

Build serverless applications and deploy instantly across the globe for exceptional performance, reliability, and scale.

[Hyperdrive](https://developers.cloudflare.com/hyperdrive/)

Connect to PostgreSQL and MySQL databases from Workers with connection pooling and caching built-in, available to all Workers plans.

[NextConnector selection ↗︎](https://developers.cloudflare.com/cloudflare-one/networks/connectors/choose-a-connector/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-vpc/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
