---
url: https://developers.cloudflare.com/changelog/post/2026-12-23-grpc-on-workers/
title: Build and run gRPC APIs directly on Cloudflare Workers \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-24T08:29:46.637228+00:00
---

# Build and run gRPC APIs directly on Cloudflare Workers · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-23-grpc-on-workers/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 23, 2026

## Build and run gRPC APIs directly on Cloudflare Workers

[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now build gRPC APIs directly on Cloudflare Workers, call existing gRPC services, and stream messages in both directions in real time. Your clients and servers can keep using native gRPC over HTTP/2.

Here are a few ways to use gRPC on Workers:

  * **Build a mobile backend.** Implement your service in TypeScript while your iOS and Android apps keep using their existing Swift and Kotlin gRPC clients.
  * **Extend an existing gRPC backend.** Authenticate requests, route calls to different services, or move one method at a time to Workers.
  * **Connect a web app to a gRPC service.** Accept an HTTP request from a browser, call a gRPC service from your Worker, and return the result as JSON.
  * **Build interactive APIs.** Send commands back to devices as they stream telemetry, synchronize edits in a shared document, or process live audio as it arrives.



Instead of [running a gRPC server in a Cloudflare Container](https://developers.cloudflare.com/containers/examples/bidirectional-grpc/), you can implement your methods directly in your Worker's `fetch()` handler. You do not need to deploy a container image or configure Spectrum.

#### Stream messages in both directions

Workers support [all four gRPC method types](https://developers.cloudflare.com/workers/runtime-apis/grpc/#supported-features), including full-duplex bidirectional streaming. Neither side has to wait for the other to finish sending messages.

For example, a command-line tool can subscribe to live deployment logs. When an error appears, you can narrow the stream to one instance without starting a new gRPC call:
    
    
    Client → Worker    Subscribe to deployment logs
    Client ← Worker    instance-1: Started
    Client ← Worker    instance-2: Connection failed
    Client → Worker    Show only logs from instance-2
    Client ← Worker    instance-2: Retrying connection
    Client ← Worker    instance-2: Connected

The [Connect-ES example](https://developers.cloudflare.com/workers/runtime-apis/grpc/#implement-the-service) shows how to write a bidirectional streaming method in TypeScript. The `Chat` method sends a greeting as each name arrives:
    
    
    router.service(Greeter, {
    	async *chat(requests) {
    		for await (const { name } of requests) {
    			yield { message: `Hello, ${name}!` };
    		}
    	},
    });
    
    
    router.service(Greeter, {
      async *chat(requests) {
        for await (const { name } of requests) {
          yield { message: `Hello, ${name}!` };
        }
      },
    });

#### Get started

Cloudflare converts between gRPC and gRPC-Web so your Worker can use the Fetch API.

To serve native gRPC requests, [enable gRPC on your zone](https://developers.cloudflare.com/network/grpc-connections/#enable-grpc) and handle gRPC-Web in your Worker's `fetch()` handler.

To call a native gRPC server, set [`cf.grpcWeb`](https://developers.cloudflare.com/workers/runtime-apis/request/#the-cfgrpcweb-property) to `"convert"` on requests from your gRPC-Web client.

Follow the [gRPC on Workers example](https://developers.cloudflare.com/workers/runtime-apis/grpc/) to build the client and server. Then [test full duplex](https://developers.cloudflare.com/workers/runtime-apis/grpc/#test-with-a-native-grpc-client) by waiting for the first greeting before sending the next name.
