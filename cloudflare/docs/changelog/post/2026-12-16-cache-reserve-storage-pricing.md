---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-cache-reserve-storage-pricing/
title: Cache Reserve storage price increase in 2027 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.418504+00:00
---

# Cache Reserve storage price increase in 2027 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-cache-reserve-storage-pricing/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Cache Reserve storage price increase in 2027

[Cache / CDN](https://developers.cloudflare.com/cache/)[Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare is raising the price of standalone [Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/) storage from **$0.015 to $0.0185 per GB-month**. Cache Reserve uses R2 to store cached files. The increase reflects higher hardware costs and matches the [price change for R2 Standard storage](https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/).

The timing depends on your subscription:

Subscription | When the price changes  
---|---  
Existing pay-as-you-go | If you subscribed before January 1, 2027, the new rate starts **March 15, 2027**.  
New pay-as-you-go | If you subscribe or resubscribe on or after **January 1, 2027** , you pay the new rate from the start.  
Contract | Your current contract rates apply until renewal.  
  
At the new rate, storing 100 GB for 30 days costs **$1.85 instead of $1.50** , an increase of $0.35. If you store no data, your storage charge stays at $0.

Prices stay at $0.36 per million reads and $4.50 per million writes. This change does not affect [Smart Shield Advanced](https://developers.cloudflare.com/smart-shield/configuration/cache-reserve/).

No action is required. You can [check your usage in the dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/:zone/caching/cache-reserve) or refer to [Cache Reserve pricing](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/#pricing).
