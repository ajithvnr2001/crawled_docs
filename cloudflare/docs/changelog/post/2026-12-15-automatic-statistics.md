---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-automatic-statistics/
title: Basin SQL now supports automatic table statistics \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:44.053606+00:00
---

# Basin SQL now supports automatic table statistics · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-automatic-statistics/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## Basin SQL now supports automatic table statistics

[Basin SQL](https://developers.cloudflare.com/basin-sql/)[Basin](https://developers.cloudflare.com/basin/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Basin SQL](https://developers.cloudflare.com/basin-sql/) now supports automatic table statistics to improve query performance and reduce memory usage. Statistics help the query planner estimate how many rows each stage of a query will produce and choose a more efficient execution plan. This is particularly useful for queries that join multiple large tables.

To enable automatic table statistics for your warehouse, run the following statement.
    
    
    SET stats.enabled = true;

With stats enabled, Basin SQL is able to complete all 103 queries derived from a TPC-DS benchmark at scale factor 1,000 (1 TB dataset). In Cloudflare's internal benchmark, the average performance improvement with stats enabled was 1.34×. The following queries had the most notable improvements.

Query | Without statistics | With statistics | Improvement  
---|---|---|---  
Rank web sales by category and class (Q86) | 53.92 seconds | 4.68 seconds | 11.5×  
Total store sales by brand (Q55) | 21.39 seconds | 3.53 seconds | 6.1×  
Average inventory by product with subtotals (Q22) | 28.91 seconds | 5.50 seconds | 5.3×  
Total store sales by category (Q42) | 20.25 seconds | 4.04 seconds | 5.0×  
Total store sales by year and brand (Q52) | 22.48 seconds | 4.49 seconds | 5.0×  
  
For details on how to check, disable, or reset automatic table statistics, refer to [Warehouse settings](https://developers.cloudflare.com/basin-sql/sql-reference/#warehouse-settings).
