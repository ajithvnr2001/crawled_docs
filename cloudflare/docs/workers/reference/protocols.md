---
url: https://developers.cloudflare.com/workers/reference/protocols/
title: Protocols \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-24T08:29:47.198820+00:00
---

# Protocols · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/reference/protocols/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /Reference
  4. /Protocols



# Protocols

Last updated Dec 23, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewgRPC

Cloudflare Workers support the following protocols and interfaces:

Protocol | Inbound | Outbound  
---|---|---  
**HTTP / HTTPS** | Handle incoming HTTP requests using the [`fetch()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/fetch/). | Make HTTP subrequests using the [`fetch()` API](https://developers.cloudflare.com/workers/runtime-apis/fetch/).  
**Direct TCP sockets** | Handle TCP connections forwarded over a [service binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/) or through a [Spectrum application](https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/) using the [`connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/) (public beta). | Create outbound TCP connections using the [`connect()` API](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/).  
**UDP** | Handle UDP flows from a [Spectrum application](https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/) using the [`connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/#udp-flows) and reply to datagrams on the same flow (public beta). | —  
**gRPC** | [Serve gRPC requests](https://developers.cloudflare.com/workers/runtime-apis/grpc/#serve-grpc-requests) in a `fetch()` handler or forward raw TCP connections to a Container. | [Call a gRPC service](https://developers.cloudflare.com/workers/runtime-apis/grpc/#call-a-grpc-service) using `fetch()`.  
**WebSockets** | Accept incoming WebSocket connections using the [`WebSocket` API](https://developers.cloudflare.com/workers/runtime-apis/websockets/). | —  
**HTTP/3 (QUIC)** | Accept inbound requests over [HTTP/3 ↗︎](https://www.cloudflare.com/learning/performance/what-is-http3/) by enabling it on your [zone](https://developers.cloudflare.com/fundamentals/concepts/accounts-and-zones/#zones) in **Speed** > **Settings** > **Protocol Optimization** in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/). | —  
**SMTP** | Use [Email Workers](https://developers.cloudflare.com/email-service/api/route-emails/email-handler/) to process and forward email without managing TCP connections to SMTP email servers. | Use [Email Workers](https://developers.cloudflare.com/email-service/api/route-emails/email-handler/).  
  
## gRPC

Choose how to handle gRPC traffic based on where your service runs:

  * **In a Worker:** Implement the service in a `fetch()` handler. [gRPC on Workers](https://developers.cloudflare.com/workers/runtime-apis/grpc/) supports all four gRPC method types without Spectrum or a Container.
  * **In a Container:** Use [Spectrum](https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/) and a [`connect()` handler](https://developers.cloudflare.com/workers/runtime-apis/handlers/connect/) (public beta) to forward the raw TCP stream to an existing gRPC server. The server handles HTTP/2 and gRPC. Refer to [Bidirectional gRPC with Workers and Containers](https://developers.cloudflare.com/containers/examples/bidirectional-grpc/).



[PreviousMigrate from Service Workers to ES Modules](https://developers.cloudflare.com/workers/reference/migrate-to-module-workers/)[NextSecurity model](https://developers.cloudflare.com/workers/reference/security-model/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/reference/protocols.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
