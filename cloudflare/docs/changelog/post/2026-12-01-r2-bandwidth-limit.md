---
url: https://developers.cloudflare.com/changelog/post/2026-12-01-r2-bandwidth-limit/
title: R2 default bandwidth limit \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:52.133636+00:00
---

# R2 default bandwidth limit · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-01-r2-bandwidth-limit/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 1, 2026

## R2 default bandwidth limit

[R2](https://developers.cloudflare.com/r2/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Each Cloudflare account now has a default [R2](https://developers.cloudflare.com/r2/) bandwidth limit of up to 100 Gbps. Upload and download bandwidth are separate limits, so your account can upload at up to 100 Gbps and download at up to 100 Gbps at the same time.

Cloudflare has raised the limit for some accounts based on their historical R2 traffic. To find your account's current bandwidth limit, go to the R2 **Metrics** page in the Cloudflare dashboard.

[ Go to **R2 Metrics** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/metrics) ![R2 Metrics page showing the account bandwidth limit above the bandwidth charts](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2706,height=1260,format=webp/_astro/r2-bandwidth-limit.C7TPMDU6.png)

If your account exceeds its bandwidth limit, R2 throttles requests, which can increase request latency. Requests that are already in progress are not rejected, but new requests can receive a `429 Too Many Requests` response if your account has so many concurrent requests that a new one would not get enough bandwidth to make progress. For more information, refer to [R2 limits](https://developers.cloudflare.com/r2/platform/limits/#bandwidth).

If your workload needs more bandwidth than your current limit, complete the [Limit Increase Request Form ↗︎](https://forms.gle/eX6pXvit1wBv77Yw5) to request a higher limit.
