---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-graphql-canonical-names/
title: Canonical names for GraphQL Analytics API fields and nodes \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:42.990799+00:00
---

# Canonical names for GraphQL Analytics API fields and nodes · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-graphql-canonical-names/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Canonical names for GraphQL Analytics API fields and nodes

[Analytics](https://developers.cloudflare.com/analytics/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

GraphQL Analytics API responses include non-fatal warnings in `extensions.warnings` when a query uses a deprecated field name, legacy node alias, or deprecated dataset. Warnings for field names and node aliases identify the canonical replacement. For deprecated datasets, check `message` for migration guidance, because an exact replacement may not exist.

For example, use `clientIp` instead of `clientIP`.

To update integrations, refer to [Migrate deprecated GraphQL names](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/deprecated-graphql-names/).
