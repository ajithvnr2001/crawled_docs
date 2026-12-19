---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-mcp-portals-events/
title: MCP server portals support Events over MCP \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.764543+00:00
---

# MCP server portals support Events over MCP · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-mcp-portals-events/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## MCP server portals support Events over MCP

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) now support push delivery through the [MCP Events extension ↗︎](https://modelcontextprotocol.io/seps/3415-events-extension). Clients can discover event types with `events/list` and subscribe with `events/stream`. For example, a client can receive incident updates from an authorized upstream server without polling or connecting to the server directly.

Connect to your existing portal URL with a stateless MCP `2026-07-28` client that supports push delivery. Polling and webhooks are not supported through the portal.

For compatibility, permissions, and Gateway inspection details, refer to [Events over MCP](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/#events-over-mcp).
