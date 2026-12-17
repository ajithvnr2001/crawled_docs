---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-mcp-portals-cimd/
title: MCP server portals support OAuth Client ID Metadata Documents \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.574192+00:00
---

# MCP server portals support OAuth Client ID Metadata Documents · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-mcp-portals-cimd/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## MCP server portals support OAuth Client ID Metadata Documents

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) can connect to upstream MCP servers whose OAuth providers support Client ID Metadata Documents (CIMD). The provider reads Cloudflare's client information from an HTTPS URL, so you do not need to register an OAuth application or enter a client secret.

When you add an upstream OAuth server, select **Automatic (recommended)** under **OAuth credentials**. Cloudflare uses CIMD when the provider advertises support and CIMD is available for your account. If CIMD is unavailable, Cloudflare uses Dynamic Client Registration (DCR) when the provider supports it.

For provider requirements and callback URLs, refer to [Automatic OAuth registration](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/#automatic-oauth-registration).
