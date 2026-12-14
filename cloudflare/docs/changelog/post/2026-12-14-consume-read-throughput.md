---
url: https://developers.cloudflare.com/changelog/post/2026-12-14-consume-read-throughput/
title: K2 Consume latency down 19% \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-14T17:01:09.909595+00:00
---

# K2 Consume latency down 19% · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-14-consume-read-throughput/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 14, 2026

## K2 Consume latency down 19%

[K2](https://developers.cloudflare.com/k2/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Consume requests now have 19% lower p99 latency. This covers all requests, including polls that return no new records.

Before K2 reads records for a Consume request, it plans which reads to make. We made this read planning phase faster: its p99 latency dropped from 0.90 seconds to 0.51 seconds, 43% lower. This builds on the [Consume latency improvement from December 4](https://developers.cloudflare.com/changelog/post/2026-12-04-consume-latency/).

![p99 latency of K2 Consume requests, 19% lower after the read planning optimization](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1460,height=846,format=webp/_astro/k2-consume-read-throughput.DnvA1uC9.png)

Subscriptions catching up on a backlog see the largest improvement. They consume batches sooner, so they catch up faster.

You do not need to change anything to get this improvement. It applies to every subscription. For more information, refer to [Consume](https://developers.cloudflare.com/k2/features/consume/).
