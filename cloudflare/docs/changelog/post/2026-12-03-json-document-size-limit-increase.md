---
url: https://developers.cloudflare.com/changelog/post/2026-12-03-json-document-size-limit-increase/
title: Basin SQL JSON functions now support documents up to 16 MiB \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:42.029132+00:00
---

# Basin SQL JSON functions now support documents up to 16 MiB · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-03-json-document-size-limit-increase/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 3, 2026

## Basin SQL JSON functions now support documents up to 16 MiB

[Basin SQL](https://developers.cloudflare.com/basin-sql/)[Basin](https://developers.cloudflare.com/basin/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Basin SQL](https://developers.cloudflare.com/basin-sql/) JSON functions now accept JSON documents up to 16 MiB (16,777,216 bytes), increased from the previous 2,000-byte limit.

The higher limit lets you query full application events, telemetry records, and logs stored as JSON strings in Apache Iceberg tables without preprocessing or splitting fields. It applies across JSON scalar functions, including `json_get`, `json_get_str`, `json_get_int`, `json_contains`, and `json_length`.

For the full list of JSON functions and runtime constraints, refer to [JSON functions](https://developers.cloudflare.com/basin-sql/sql-reference/scalar-functions/#json-functions) and [Limitations and best practices](https://developers.cloudflare.com/basin-sql/reference/limitations-best-practices/).
