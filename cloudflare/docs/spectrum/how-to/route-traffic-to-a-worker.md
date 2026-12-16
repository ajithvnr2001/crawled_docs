---
url: https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/
title: Route TCP or UDP traffic to a Worker \u00b7 Cloudflare Spectrum docs
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:18.788987+00:00
---

# Route TCP or UDP traffic to a Worker · Cloudflare Spectrum docs

> Source: https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Spectrum](https://developers.cloudflare.com/spectrum/)
  3. /How to
  4. /Route TCP or UDP traffic to a Worker



# Route TCP or UDP traffic to a Worker

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesDeploy a Worker Deploy the echo serviceCreate the Spectrum applicationConfiguration constraintsVerify the connectionTerminate TLS with Spectrum Enterprise

Use a Cloudflare Worker as the origin of a Spectrum application to handle TCP connections or UDP packets at Cloudflare's edge with Anycast routing and DDoS protection — without managing Layer 4 servers.

**UDP (receive, process, and reply at the edge):** route multiplayer game messages to [Durable Objects](https://developers.cloudflare.com/durable-objects/) over RPC, batch device telemetry into [Basin Pipelines](https://developers.cloudflare.com/basin-pipelines/), or run lightweight request-response protocols. Workers can reply on the inbound flow, but cannot open outbound UDP sockets to a backend.

**TCP (handle or proxy byte streams):** run lightweight TCP services directly in a Worker, forward [bidirectional gRPC streams](https://developers.cloudflare.com/containers/examples/bidirectional-grpc/) or existing TCP servers (such as MQTT and custom binary protocols) to a [Cloudflare Container](https://developers.cloudflare.com/containers/), or proxy connections to a backend service.

Public beta

Spectrum applications with Worker origins are in public beta.

## Prerequisites

Before you deploy, check that your zone and Worker meet these requirements:

  * **DNS** — Cloudflare is the authoritative DNS provider for your domain.
  * **Spectrum access** — Your zone meets one of the following [plan requirements](https://developers.cloudflare.com/spectrum/protocols-per-plan/): 
    * **Pro or Business without Spectrum Enterprise** — You can create one TCP and one UDP application with a Worker origin per zone. Check that you do not already have one for the protocol you want to use.
    * **Enterprise** — Check that your zone has the Spectrum Enterprise add-on and, for UDP applications, that the add-on includes UDP.
  * **Worker compatibility (UDP only)** — Your Worker uses a compatibility date of `2026-12-16` or later. If you use an earlier date, add the [`udp_ingress`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#udp-ingress) [compatibility flag](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#setting-compatibility-flags).



Cloudflare bills [Workers usage](https://developers.cloudflare.com/workers/platform/pricing/) separately from your Spectrum subscription.

## Deploy a Worker

Create a [Worker project](https://developers.cloudflare.com/cf/get-started/first-worker/) in the same account as your zone. If you already have a deployed Worker with a `connect()` handler, go to Create the Spectrum application.

Spectrum calls the Worker's [`connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/) once per TCP connection or UDP flow (grouped by client IP address and source port). To verify end-to-end delivery with an echo service, replace `src/index.ts` with the following example.

src/index.jsjs
    
    
    export default {
    	async connect(socket) {
    		await socket.readable.pipeTo(socket.writable);
    	},
    };

src/index.tsts
    
    
    export default {
    	async connect(socket: Socket): Promise<void> {
    		await socket.readable.pipeTo(socket.writable);
    	},
    } satisfies ExportedHandler;

For production UDP patterns — including routing messages to a Durable Object over RPC and batching telemetry into Basin Pipelines — refer to [UDP flows in the `connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#udp-flows).

### Deploy the echo service

From your project directory, deploy the Worker with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) or Wrangler:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf deploy

Wrangler

npmyarnpnpm
    
    
    npx wrangler deploy
    
    
    yarn wrangler deploy
    
    
    pnpm wrangler deploy

## Create the Spectrum application

Choose a hostname and a single port for your application (for example, `tcp.example.com` on `tcp/50051`, or `udp.example.com` on `udp/9000`). Substitute your own domain, port, and Worker tag in the examples.

For TCP, this setup passes traffic through without TLS termination.

The dashboard steps depend on whether the zone has Spectrum Enterprise.

**Pro or Business zone without Spectrum Enterprise**

  1. In the Cloudflare dashboard, go to **Spectrum**.

[ Go to **Spectrum** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/spectrum)
  2. Select **Create an Application**.

  3. Under **Application Configuration** , select **Workers** as the **Application Type**. For **Transport** , select **TCP** or **UDP**. If you only see **Workers (tcp)** , you can use that option for TCP.

  4. In **Subdomain** , enter the subdomain that clients will connect to. The dashboard adds your zone name after it.

  5. In **Edge Port** , enter a single port.

  6. In **Origin Worker** , select the Worker that will receive the traffic. The list shows deployed Workers that export a `connect()` handler.

  7. Select **Add Application**.




These applications have no TLS or advanced options. Spectrum passes traffic to the Worker without terminating TLS.

**Zone with Spectrum Enterprise**

  1. In the Cloudflare dashboard, go to **Spectrum**.

[ Go to **Spectrum** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/spectrum)
  2. Select **Create an Application**.

  3. Under **Application Configuration** , select **TCP** or **UDP** as the **Application Type**.

  4. In **Subdomain** , enter the subdomain that clients will connect to. The dashboard adds your zone name after it.

  5. In **Edge Port** , enter a single port.

  6. Under **Origin Configuration** , select **Worker** as the **Origin type**.

  7. In **Origin Worker** , select the Worker that will receive the traffic. The list shows deployed Workers that export a `connect()` handler.

  8. For TCP, leave **Edge TLS Termination** turned off to pass the TCP payload to the Worker without terminating TLS.

  9. Select **Add Application**.




  1. To find the Worker tag, search for the deployed Worker:

npmyarnpnpm
         
         npx cf@latest workers scripts search --name <WORKER_NAME>
         
         yarn dlx cf@latest workers scripts search --name <WORKER_NAME>
         
         pnpx cf@latest workers scripts search --name <WORKER_NAME>

Copy the Worker ID, also called the Worker tag, from the result.

  2. Create a TCP or UDP Spectrum application. Replace the zone, hostname, port, and Worker tag with your values.

**TCP:**

npmyarnpnpm
         
         npx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"tcp.example.com"},"protocol":"tcp/50051","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'
         
         yarn dlx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"tcp.example.com"},"protocol":"tcp/50051","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'
         
         pnpx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"tcp.example.com"},"protocol":"tcp/50051","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'

**UDP:**

npmyarnpnpm
         
         npx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"udp.example.com"},"protocol":"udp/9000","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'
         
         yarn dlx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"udp.example.com"},"protocol":"udp/9000","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'
         
         pnpx cf@latest spectrum apps create --zone example.com --body '{"dns":{"type":"CNAME","name":"udp.example.com"},"protocol":"udp/9000","traffic_type":"worker","origin_worker_id":"<WORKER_TAG>"}'

The explicit `--body` sends only the fields supported without Spectrum Enterprise. Additional CLI defaults, such as `tls` or `proxy_protocol`, require Spectrum Enterprise.




  1. Find the Worker tag with the [List Workers endpoint](https://developers.cloudflare.com/api/resources/workers/subresources/scripts/methods/list/):

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Workers Tail Read`
     * `Workers Scripts Write`
     * `Workers Scripts Read`
     * `Workers Admin`
     * `Workers Editor`
     * `Workers Content Read-Only`
     * `Workers Metadata Read-Only`
     * `Individual Workers Admin`
     * `Individual Workers Editor`
     * `Individual Workers Content Read-Only`
     * `Individual Workers Metadata Read-Only`
List Worker Scriptsbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

In the response, find the Worker by its `id` and copy its `tag`.

  2. Create a TCP or UDP Spectrum application.

**TCP:**

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Zone Settings Write`
Create Spectrum application using a name for the originbash
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/apps" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"dns": {
    				"type": "CNAME",
    				"name": "tcp.example.com"
    		},
    		"protocol": "tcp/50051",
    		"traffic_type": "worker",
    		"origin_worker_id": "<WORKER_TAG>"
    	}'

**UDP:**

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Zone Settings Write`
Create Spectrum application using a name for the originbash
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/apps" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"dns": {
    				"type": "CNAME",
    				"name": "udp.example.com"
    		},
    		"protocol": "udp/9000",
    		"traffic_type": "worker",
    		"origin_worker_id": "<WORKER_TAG>"
    	}'




## Configuration constraints

Spectrum applications with a Worker origin have the following constraints:

  * Each application uses a single port. Port ranges are not supported.
  * `traffic_type` must be `worker`.
  * `origin_worker_id` must contain the target Worker's tag, not its name.
  * On Pro and Business zones without Spectrum Enterprise, omit `tls`. Spectrum does not terminate TLS for these applications.
  * For TCP with Spectrum Enterprise, `tls` can be `off` or `flexible`. For UDP, omit `tls`.
  * Do not set `origin_direct`, `origin_dns`, `origin_port`, `virtual_network_id`, Proxy Protocol, or Argo Smart Routing.



Refer to [Configuration options](https://developers.cloudflare.com/spectrum/reference/configuration-options/#worker-origin) for details.

## Verify the connection

Use Netcat (`nc`) to test your protocol. Replace the example hostname and port with those of your Spectrum application:
    
    
    # TCP
    printf "hello\n" | nc tcp.example.com 50051
    
    # UDP
    printf "hello\n" | nc -u -w 1 udp.example.com 9000
    
    
    hello

If your service terminates TLS behind the Worker, use that service's TLS client instead.

Spectrum [drops fragmented UDP packets](https://developers.cloudflare.com/spectrum/reference/limitations/#udp). Keep UDP payloads under 1,200 bytes to stay safely within the standard 1,500-byte Ethernet MTU. If small messages arrive and larger messages do not, reduce your payload size.

Unlike TCP, UDP does not return a connection error when delivery fails. If you receive no reply, check the protocol, port, Worker tag, and — for UDP — that your compatibility date is `2026-12-16` or later (or that `udp_ingress` is enabled). Review the Worker's [real-time logs](https://developers.cloudflare.com/workers/observability/logs/real-time-logs/) to confirm the handler ran.

If you created the application only for testing, [delete it](https://developers.cloudflare.com/api/resources/spectrum/subresources/apps/methods/delete/) when you finish.

## Terminate TLS with Spectrum Enterprise

This section applies only to TCP. Spectrum does not terminate TLS for UDP.

STARTTLS

Workers cannot upgrade inbound Spectrum sockets with `socket.startTls()`, including when `tls` is `off`. For STARTTLS protocols, proxy the connection to a backend that handles the TLS upgrade. Refer to the [connect handler TLS documentation](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#tls).

Spectrum Enterprise applications can use `tls: "flexible"` to terminate TLS at Cloudflare. Spectrum sends the decrypted TCP payload to the Worker. This mode requires an active [advanced certificate](https://developers.cloudflare.com/ssl/edge-certificates/advanced-certificate-manager/) or [custom certificate](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/) covering the Spectrum hostname. [Universal SSL is not supported](https://developers.cloudflare.com/spectrum/reference/limitations/#universal-ssl).

In the dashboard, turn on **Edge TLS Termination** and select **Flexible** for **Origin TLS Mode**. For API or CLI configuration, add `"tls":"flexible"` to the request body. Do not include this field unless Spectrum Enterprise is enabled.

To test the echo handler with Spectrum TLS termination, run:
    
    
    openssl s_client -connect tcp.example.com:50051 -servername tcp.example.com -quiet

Clients that require Application-Layer Protocol Negotiation (ALPN), such as gRPC clients, need the application to set `edge_alpn_protocols`. With `"edge_alpn_protocols": ["h2"]`, Spectrum negotiates HTTP/2 with the client, and the Worker receives HTTP/2 without TLS, starting with the HTTP/2 connection preface. Spectrum then rejects clients that do not offer `h2`, so add `-alpn h2` to the `openssl s_client` test command. Refer to [ALPN](https://developers.cloudflare.com/spectrum/reference/configuration-options/#alpn).

For an end-to-end bidirectional gRPC example, refer to [Bidirectional gRPC with Workers and Containers](https://developers.cloudflare.com/containers/examples/bidirectional-grpc/).

[PreviousGet started](https://developers.cloudflare.com/spectrum/get-started/)[NextEnable Proxy protocol](https://developers.cloudflare.com/spectrum/how-to/enable-proxy-protocol/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/spectrum/how-to/route-traffic-to-a-worker.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
