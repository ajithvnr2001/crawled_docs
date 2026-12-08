---
url: https://developers.cloudflare.com/changelog/post/2026-12-07-learned-schema-analytics/
title: Investigate learned schema violations with Schema analytics (beta) \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:41.944488+00:00
---

# Investigate learned schema violations with Schema analytics (beta) · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-07-learned-schema-analytics/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 7, 2026

## Investigate learned schema violations with Schema analytics (beta)

[API Shield](https://developers.cloudflare.com/api-shield/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Schema analytics is now available in beta for API Shield. You can inspect requests that violate automatically learned schema for a saved operation before enforcing schema validation.

In **Web Assets** > **Operations** , open the details view for a saved operation to explore **Schema analytics**. You can track daily violation percentages, inspect observed violations grouped by request field and constraint alongside the current learned schema, and filter sampled request examples by field or constraint.

Schema analytics is currently in beta and is read-only. Counts and request examples are estimates based on sampled data and include only violations against the automatically learned schema.

For more information about schema learning and reviewing detections, refer to [Learn request schemas](https://developers.cloudflare.com/api-shield/management-and-monitoring/endpoint-management/schema-learning/) and [Analyze profile detections](https://developers.cloudflare.com/waf/detections/application-profiles/analyze-profile-detections/).
