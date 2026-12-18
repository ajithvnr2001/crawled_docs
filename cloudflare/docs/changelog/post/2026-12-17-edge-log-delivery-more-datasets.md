---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-edge-log-delivery-more-datasets/
title: Edge Log Delivery supports 27 datasets, including Zero Trust logs \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.508549+00:00
---

# Edge Log Delivery supports 27 datasets, including Zero Trust logs · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-edge-log-delivery-more-datasets/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Edge Log Delivery supports 27 datasets, including Zero Trust logs

[Logpush](https://developers.cloudflare.com/logs/logpush/)[Logs](https://developers.cloudflare.com/logs/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Edge Log Delivery](https://developers.cloudflare.com/logs/logpush/logpush-job/edge-log-delivery/) now supports 27 Logpush datasets. Supported Zero Trust datasets include Gateway DNS, HTTP, and Network logs, Access requests, Browser Isolation user actions, and Digital Experience Monitoring (DEX) tests. Other supported datasets include DNS logs, Spectrum events, Page Shield events, and Workers Trace Events.

Edge Log Delivery sends logs directly from Cloudflare's edge to your destination. Compared to Logpush, it delivers smaller batches with lower latency.

In the dashboard, expand **Advanced Options** when you create a Logpush job. If **Log delivery method** appears, select **Edge**. With the API, set `"kind": "edge"` when you create the job.

For the full list, refer to [Supported datasets](https://developers.cloudflare.com/logs/logpush/logpush-job/edge-log-delivery/#supported-datasets).
