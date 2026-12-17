---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-websocket-upgrade-filtering/
title: Gateway adds WebSocket upgrade filtering and logging \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:43.105240+00:00
---

# Gateway adds WebSocket upgrade filtering and logging · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-websocket-upgrade-filtering/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Gateway adds WebSocket upgrade filtering and logging

[Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Gateway now supports the [`ws.upgrade` Boolean selector](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/#websocket-upgrade) in HTTP Allow and Block policies. The selector matches WebSocket upgrade requests, even when the upgrade fails. Use it to control WebSocket connections before they are established. Blocked upgrade requests receive `403 Forbidden` instead of a `302 Found` redirect to the block page.

For example, use this traffic expression in an HTTP Block policy:
    
    
    ws.upgrade

WebSocket upgrade information is also available in the Gateway HTTP Logpush dataset as [`IsWebSocketUpgrade`](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/gateway_http/#iswebsocketupgrade) and through the [GraphQL Analytics API](https://developers.cloudflare.com/cloudflare-one/insights/analytics/gateway/#graphql-queries) as `isWebsocketUpgrade` on `gatewayL7RequestsAdaptiveGroups`. Gateway does not inspect WebSocket message content.

For more information, refer to [Filter WebSocket traffic](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/common-policies/#filter-websocket-traffic).
