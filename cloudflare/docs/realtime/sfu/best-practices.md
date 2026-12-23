---
url: https://developers.cloudflare.com/realtime/sfu/best-practices/
title: Best practices \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:52.095439+00:00
---

# Best practices · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/sfu/best-practices/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /[Realtime SFU](https://developers.cloudflare.com/realtime/sfu/)
  4. /Best practices



# Best practices

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewKeep credentials on the backendAuthorize resource operationsCoordinate negotiationDefine recovery explicitly Maintain ICE consent freshnessClose unused resourcesApply application limitsLearn with an example

Your application owns identity, state, and lifecycle around the SFU's media transport. Preserve these boundaries when adapting an example.

## Keep credentials on the backend

Store the SFU App Secret on trusted server infrastructure. In Workers, use a Worker secret. Browsers and devices authenticate to your application backend using credentials scoped to their own responsibilities.

Expose application operations with validated inputs. Avoid an unrestricted SFU proxy that lets a browser select arbitrary sessions, publications, or destructive operations.

WebSocket endpoint credentials are separate from the SFU App Secret. Keep both out of public assets, URLs sent to viewers, and logs.

## Authorize resource operations

Check identity and resource ownership before creating, publishing, subscribing, updating permissions, or closing resources. A room name, session ID, track name, or adapter ID is a locator rather than proof of permission.

An operator role also needs application authorization. For device control, the backend can assign a short controller lease and grant `canReply` only to that selection. Handle lease expiry and revoked access in the application, not just the browser UI.

## Coordinate negotiation

Follow [per-session mutation ordering](https://developers.cloudflare.com/realtime/sfu/concepts/negotiation/#serialize-mutations-per-session). Retain work that arrives during an outstanding exchange, and check per-item results before advancing application state.

## Define recovery explicitly

Decide whether an application keeps its identity while replacing a media connection. Give each connection attempt an ID so old responses cannot alter replacement sessions. Follow the [replacement-connection sequence](https://developers.cloudflare.com/realtime/sfu/concepts/negotiation/#retry-and-reconnect).

Make reconnect visible to the user, bound retries, and provide a recovery action when automatic attempts fail. The correct choice depends on the application: a room can rebuild subscriptions, while a device listener might require an explicit rejoin.

For WebSocket adapters, implement recreation after terminal closure and respect the different ingest and stream reconnect behavior.

### Maintain ICE consent freshness

For native and server-side WebRTC clients, verify that your library performs [Interactive Connectivity Establishment (ICE) consent checks ↗︎](https://datatracker.ietf.org/doc/html/rfc7675#section-5.1) even while media flows. These checks help the SFU recognize your session after a routing change.

Inspect a packet capture for the selected ICE candidate pair. Look for periodic Session Traversal Utilities for NAT (STUN) Binding Requests to the SFU and matching responses.

If your library sends these requests only when idle, upgrade to a version that also checks active connections.

## Close unused resources

Remove unavailable or unauthorized publications from discovery. To stop forwarding on a live session, close the affected tracks or DataChannels and check [individual close results](https://developers.cloudflare.com/realtime/sfu/observability/error-codes/#interpret-close-results).

When finished, close the PeerConnection and [discard its session](https://developers.cloudflare.com/realtime/sfu/concepts/sessions-tracks/#resource-lifetime).

## Apply application limits

Set admission limits, operation rates, and resource lifetimes appropriate to your application. An example's room size or controller policy is an application decision. Refer to [SFU limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/) for product constraints.

Use [observability](https://developers.cloudflare.com/realtime/sfu/observability/) to connect API results, endpoint state, and media delivery. Validate authorization and failure paths alongside the successful flow.

## Learn with an example

The [video-room production guide ↗︎](https://github.com/cloudflare/realtime-examples/blob/main/video-room/PRODUCTION.md) explains identity and room authorization. The [cloud-gaming architecture ↗︎](https://github.com/cloudflare/realtime-examples/blob/main/cloud-gaming/ARCHITECTURE.md) shows controller generations and input release. [Pocket Radio's architecture ↗︎](https://github.com/cloudflare/realtime-examples/blob/main/esp32-radio/ARCHITECTURE.md) explains device credentials, listener membership, and controller leases.

[PreviousSIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/)[NextOverview](https://developers.cloudflare.com/realtime/sfu/platform/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/best-practices/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
