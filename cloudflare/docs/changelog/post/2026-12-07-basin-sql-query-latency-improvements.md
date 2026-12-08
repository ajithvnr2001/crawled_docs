---
url: https://developers.cloudflare.com/changelog/post/2026-12-07-basin-sql-query-latency-improvements/
title: Basin SQL query latency reduced by up to 65% \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:41.922262+00:00
---

# Basin SQL query latency reduced by up to 65% · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-07-basin-sql-query-latency-improvements/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 7, 2026

## Basin SQL query latency reduced by up to 65%

[Basin SQL](https://developers.cloudflare.com/basin-sql/)[Basin](https://developers.cloudflare.com/basin/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Basin SQL](https://developers.cloudflare.com/basin-sql/) read queries now complete significantly faster. Before a query scans any data, Basin SQL loads the table's Apache Iceberg metadata from [Basin Catalog](https://developers.cloudflare.com/basin-catalog/). This step accounted for more than half of total query time, and is now much cheaper:

  * **Only referenced snapshots** : For read queries and `DESCRIBE`, Basin SQL now requests only the snapshots that a branch or tag points to, instead of the table's full snapshot history. Tables with long snapshot histories benefit the most.
  * **Table metadata caching** : Table metadata is cached close to where your query runs. On each query, Basin SQL checks with the catalog whether the table has changed, and reuses the cached metadata when it has not.
  * **Compressed catalog responses** : Metadata responses from the catalog are now gzip-compressed, reducing transfer time for large tables.



Across all successful queries, latency dropped at every percentile:

Percentile | Before | After | Improvement  
---|---|---|---  
p50 | 2.16 s | 950 ms | 56% faster  
p95 | 10.5 s | 3.63 s | 65% faster  
p99 | 17.6 s | 8.36 s | 52% faster  
Average | 3.78 s | 1.55 s | 59% faster  
  
Caching does not introduce a risk of returning stale results. Basin SQL never uses cached metadata without first checking with the catalog. Each query sends the catalog a request that identifies the cached version of the table metadata:

  * If the table has changed, the catalog returns the new metadata, and Basin SQL uses it.
  * If the table has not changed, the catalog confirms that the cached version is still current, and Basin SQL reuses it instead of downloading it again.



As a result, every query plans against the table's latest committed state, just as it did before. Only metadata is cached. Table data is always read directly from R2.

This check also means that every query is still authorized against the catalog with your API token, so caching does not change who can access a table.

These improvements apply automatically. No configuration changes are required.

For tips on writing efficient queries, refer to [Limitations and best practices](https://developers.cloudflare.com/basin-sql/reference/limitations-best-practices/).
