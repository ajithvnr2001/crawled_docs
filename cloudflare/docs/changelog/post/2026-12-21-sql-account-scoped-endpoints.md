---
url: https://developers.cloudflare.com/changelog/post/2026-12-21-sql-account-scoped-endpoints/
title: CLI SQL commands use account-scoped endpoints \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:15.473390+00:00
---

# CLI SQL commands use account-scoped endpoints · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-21-sql-account-scoped-endpoints/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 21, 2026

## CLI SQL commands use account-scoped endpoints

[Analytics](https://developers.cloudflare.com/analytics/)[Cloudflare CLI](https://developers.cloudflare.com/cf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

The Cloudflare CLI now calls the account-scoped SQL API endpoints for `cf sql query` and `cf sql datasets`:

  * `POST /accounts/<ACCOUNT_TAG>/analytics/sql`
  * `GET /accounts/<ACCOUNT_TAG>/analytics/sql/introspection`



Both commands use your configured account, resolved the same way as other account-scoped CLI commands. To target a different account for one invocation, set `CLOUDFLARE_ACCOUNT_ID`:
    
    
    CLOUDFLARE_ACCOUNT_ID="<ACCOUNT_TAG>" cf sql datasets

The `--account-tag` flag on `cf sql datasets` is removed. The `--scope-account` flag on `cf sql query` is deprecated. It no longer selects the account and must match the resolved account when supplied. Update scripts to use the configured account instead. A zone-scoped query with `--scope-zone` now also requires the resolved account to own that zone.

The legacy `/analytics/sql` and `/analytics/sql/introspection` endpoints are deprecated but continue to work. The `--include-custom-attributes` flag is also deprecated. Use `--include-attributes` instead.

For more information, refer to [Get started with the SQL API](https://developers.cloudflare.com/analytics/sql-api/get-started/) and [Discover datasets](https://developers.cloudflare.com/analytics/sql-api/datasets/#discover-datasets).
