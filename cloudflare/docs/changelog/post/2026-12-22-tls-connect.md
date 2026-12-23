---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-tls-connect/
title: TLS for connect() over Workers VPC \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.208103+00:00
---

# TLS for connect() over Workers VPC · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-tls-connect/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 22, 2026

## TLS for connect() over Workers VPC

[Workers VPC](https://developers.cloudflare.com/workers-vpc/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Workers can now open TLS connections to private services with [`connect()`](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/) through Workers VPC. Previously, `connect()` over [VPC Networks](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/) carried plaintext TCP only, so services that require TLS, such as Redis, Valkey, MQTT brokers, or SMTP on port 465, either rejected the connection or ran unencrypted.

`connect()` is now also available on TCP [VPC Services](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/). Bind a Worker to a cataloged TCP service and open a socket to it, without hardcoding its address or reaching it through Hyperdrive.

Pass `secureTransport: "on"` to connect over TLS. The same call works on VPC Network bindings, where the address determines the destination, and on TCP VPC Service bindings, where the service configuration does:

src/index.jsjs
    
    
    export default {
    	async fetch(_request, env) {
    		const socket = env.PRIVATE_NETWORK.connect("redis.internal.example:6380", {
    			secureTransport: "on",
    		});
    
    		// Resolves after the TLS handshake with the destination succeeds
    		await socket.opened;
    
    		const writer = socket.writable.getWriter();
    		await writer.write(new TextEncoder().encode("PING\r\n"));
    		await writer.close();
    
    		return new Response(socket.readable);
    	},
    };

src/index.tsts
    
    
    export default {
    	async fetch(_request: Request, env: Env): Promise<Response> {
    		const socket = env.PRIVATE_NETWORK.connect("redis.internal.example:6380", {
    			secureTransport: "on",
    		});
    
    		// Resolves after the TLS handshake with the destination succeeds
    		await socket.opened;
    
    		const writer = socket.writable.getWriter();
    		await writer.write(new TextEncoder().encode("PING\r\n"));
    		await writer.close();
    
    		return new Response(socket.readable);
    	},
    } satisfies ExportedHandler<Env>;

Workers VPC completes the TLS handshake with your service before `socket.opened` resolves, and holds any data you write until then. If the handshake fails, `socket.opened` rejects, and the connection never falls back to plaintext.

  * **VPC Services** use their TLS settings, so you can verify services that use certificates from your own CA and present a client certificate for mTLS. Refer to [Custom CA and client certificates](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#custom-ca-and-client-certificates).
  * **VPC Networks** verify certificates against publicly trusted CAs, using the hostname you pass to `connect()`.



Your Worker does not need any compatibility flags. Opportunistic TLS (`secureTransport: "starttls"`) is not supported.

For details, refer to [Connect to TCP services with `connect()`](https://developers.cloudflare.com/workers-vpc/configuration/vpc-services/#connect-to-tcp-services-with-connect), [TCP via `connect()`](https://developers.cloudflare.com/workers-vpc/configuration/vpc-networks/#tcp-via-connect), and the [Workers Binding API](https://developers.cloudflare.com/workers-vpc/api/#connect).
