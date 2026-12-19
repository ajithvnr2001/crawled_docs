---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-mcp-portals-ema/
title: MCP server portals support Enterprise-Managed Authorization \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.682650+00:00
---

# MCP server portals support Enterprise-Managed Authorization · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-mcp-portals-ema/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## MCP server portals support Enterprise-Managed Authorization

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) support Enterprise-Managed Authorization (EMA) for compatible upstream MCP servers. Users sign in to the portal through Cloudflare Access and can connect to servers they are authorized to use without signing in to each server separately.

The upstream authorization server must support EMA and trust the identity provider that issues the grant. Cloudflare Access supports [Okta Cross App Access (XAA)](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/enterprise-managed-authorization/#configure-okta-cross-app-access-xaa) through the Okta OIDC integration.

For compatibility requirements and setup, refer to [Enterprise-Managed Authorization](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/enterprise-managed-authorization/).
