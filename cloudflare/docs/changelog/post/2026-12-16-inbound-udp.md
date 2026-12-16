---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-inbound-udp/
title: Inbound UDP for Workers is now in public beta \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:18.881146+00:00
---

# Inbound UDP for Workers is now in public beta · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-inbound-udp/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Inbound UDP for Workers is now in public beta

[Spectrum](https://developers.cloudflare.com/spectrum/)[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now use a Cloudflare Worker as the origin of a [Spectrum](https://developers.cloudflare.com/spectrum/) UDP application. This lets you collect telemetry from devices or handle multiplayer game messages without running a UDP server.
    
    
    flowchart LR
        Client["UDP client<br/>(IP and port)"] <-->|UDP packets| Spectrum
        Spectrum <-->|One UDP flow| Worker["Worker connect()<br/>Read, route, reply"]
        Worker <-->|Workers RPC| DO["Durable Object<br/>Stateful room or session"]
    

#### Route UDP messages to a Durable Object

Spectrum groups packets from the same client IP address and source port into a single UDP flow and invokes your Worker's [`connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#udp-flows) once for that flow. Each chunk from `socket.readable` is one complete UDP packet (`Uint8Array`), and each write to `socket.writable` sends one packet back to the client.

Because UDP sockets cannot be transferred over RPC, the Worker reads each packet, routes the payload to a [Durable Object](https://developers.cloudflare.com/durable-objects/) by an application-level room ID, and sends any reply back to the client. Each game room or session runs in its own Durable Object, so traffic scales horizontally across sessions:

src/index.jsjs
    
    
    import { DurableObject } from "cloudflare:workers";
    
    const encoder = new TextEncoder();
    
    export class GameRoom extends DurableObject {
    	packets = 0;
    
    	async handleMessage(client, payload) {
    		this.packets += 1;
    		return encoder.encode(
    			`room ack #${this.packets} for ${client} (${payload.byteLength} bytes)\n`,
    		);
    	}
    }
    
    export default {
    	async connect(socket, env) {
    		const { remoteAddress } = await socket.opened;
    		const writer = socket.writable.getWriter();
    
    		try {
    			for await (const packet of socket.readable) {
    				// First byte identifies the room; remaining bytes are the payload
    				if (packet.byteLength < 2) {
    					continue;
    				}
    				const room = env.GAME_ROOM.getByName(`room-${packet[0]}`);
    				const reply = await room.handleMessage(
    					remoteAddress ?? "unknown",
    					packet.subarray(1),
    				);
    				if (reply) {
    					await writer.write(reply);
    				}
    			}
    		} finally {
    			writer.releaseLock();
    		}
    	},
    };

src/index.tsts
    
    
    import { DurableObject } from "cloudflare:workers";
    
    interface Env {
    	GAME_ROOM: DurableObjectNamespace<GameRoom>;
    }
    
    const encoder = new TextEncoder();
    
    export class GameRoom extends DurableObject<Env> {
    	packets = 0;
    
    	async handleMessage(
    		client: string,
    		payload: Uint8Array,
    	): Promise<Uint8Array | null> {
    		this.packets += 1;
    		return encoder.encode(
    			`room ack #${this.packets} for ${client} (${payload.byteLength} bytes)\n`,
    		);
    	}
    }
    
    export default {
    	async connect(socket: Socket, env: Env): Promise<void> {
    		const { remoteAddress } = await socket.opened;
    		const writer = socket.writable.getWriter();
    
    		try {
    			for await (const packet of socket.readable) {
    				// First byte identifies the room; remaining bytes are the payload
    				if (packet.byteLength < 2) {
    					continue;
    				}
    				const room = env.GAME_ROOM.getByName(`room-${packet[0]}`);
    				const reply = await room.handleMessage(
    					remoteAddress ?? "unknown",
    					packet.subarray(1),
    				);
    				if (reply) {
    					await writer.write(reply);
    				}
    			}
    		} finally {
    			writer.releaseLock();
    		}
    	},
    } satisfies ExportedHandler<Env>;

For high-volume telemetry ingestion, buffer packets in memory and flush them in batches to [Basin Pipelines](https://developers.cloudflare.com/basin-pipelines/) rather than making a subrequest per packet.

#### Availability and compatibility

UDP ingress is enabled by default for compatibility dates on or after `2026-12-16`. For earlier dates, add the [`udp_ingress`](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#udp-ingress) [compatibility flag](https://developers.cloudflare.com/workers/configuration/compatibility-flags/#setting-compatibility-flags).

Worker-origin Spectrum UDP applications are available on Pro and Business zones without Spectrum Enterprise (one UDP and one TCP Worker-origin application per zone, each on a single port) and on Enterprise zones with the Spectrum Enterprise add-on.

To test UDP `connect()` handlers locally with `cf dev` or `wrangler dev`, refer to [Local development](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#local-development). For setup instructions and more examples, refer to [UDP flows in the `connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#udp-flows) and [Route TCP or UDP traffic to a Worker](https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/).
