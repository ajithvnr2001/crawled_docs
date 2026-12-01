---
url: https://developers.cloudflare.com/changelog/post/2026-11-30-custom-metadata-limit/
title: Send up to 10 custom metadata entries per request \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:36.352395+00:00
---

# Send up to 10 custom metadata entries per request · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-11-30-custom-metadata-limit/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)November 30, 2026

## Send up to 10 custom metadata entries per request

[AI Gateway](https://developers.cloudflare.com/ai-gateway/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

AI Gateway now saves up to 10 [custom metadata](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/) entries per request, up from five. You can use the extra entries in log filtering, spend limits and dynamic routing conditions.

Metadata that AI Gateway adds, such as the Access user ID [`cf.user_id`](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/#reserved-metadata), no longer counts toward the limit and no longer replaces your last entry.

Custom metadata can be up to 12,288 bytes (12 KB) per request. If it is larger, AI Gateway removes entries from the end until the rest fit.
    
    
    --header 'cf-aig-metadata: {"team": "AI", "user": 12345, "project": "chat", "cost_center": "cc-42", "env": "prod", "region": "us", "tier": "pro"}'

For details, refer to [Custom metadata](https://developers.cloudflare.com/ai-gateway/observability/custom-metadata/).
