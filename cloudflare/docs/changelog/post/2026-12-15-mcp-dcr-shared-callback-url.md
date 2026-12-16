---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-mcp-dcr-shared-callback-url/
title: MCP Server Portal automatic OAuth now uses the shared callback URL for all new server registrations \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:18.838780+00:00
---

# MCP Server Portal automatic OAuth now uses the shared callback URL for all new server registrations · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-mcp-dcr-shared-callback-url/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## MCP Server Portal automatic OAuth now uses the shared callback URL for all new server registrations

[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

All new [MCP servers](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) use the shared callback URL for administrator authorization. This applies to **Automatic** OAuth servers, which use Dynamic Client Registration (DCR). The **Use the Cloudflare-hosted OAuth callback** setting does not affect which callback URL is used during administrator authorization. Previously, each DCR server was authorized with its own dashboard callback URL. OAuth providers with an allowlist typically needed a separate entry for every server.

Many providers that support DCR accept any redirect URI. These providers do not need to be changed to accept the shared callback URL.

For providers that do use a redirect URI allowlist, add this URL to the allowlist:
    
    
    https://oauth-callbacks.cloudflareaccess.com/cdn-cgi/access/outbound-oauth-callback

The dashboard callback URL will be used to authorize servers whose provider rejects the shared callback URL during DCR.

Existing authorized DCR servers can keep using the dashboard callback URL. Cloudflare recommends moving them to the shared callback URL. To move a server, add the shared callback URL to the provider's allowlist. Then, remove the dashboard callback URL from the allowlist. Reauthenticate the server from the **MCP servers** tab. This step needs a provider that checks redirect URIs during DCR. Otherwise, authorization fails after admin sign-in, so keep the dashboard callback URL in the allowlist.

**Use the Cloudflare-hosted OAuth callback** only affects how portal users authorize. Portal users authorize the same way as before. When on, users authorize using the shared callback URL. When the setting is off, users authorize using the per-portal callback URL:
    
    
    https://<your-portal-hostname>/servers-callback

For more information, refer to [Upstream OAuth callback URLs](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/#upstream-oauth-callback-urls).
