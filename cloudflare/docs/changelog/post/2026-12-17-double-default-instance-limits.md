---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-double-default-instance-limits/
title: Default single-instance Container limits doubled to 8 vCPU, 24 GiB memory, and 40 GB disk \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:15.672943+00:00
---

# Default single-instance Container limits doubled to 8 vCPU, 24 GiB memory, and 40 GB disk · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-double-default-instance-limits/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Default single-instance Container limits doubled to 8 vCPU, 24 GiB memory, and 40 GB disk

[Containers](https://developers.cloudflare.com/containers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Default per-instance resource limits for [Containers](https://developers.cloudflare.com/containers/) have doubled for all accounts:

Resource | Previous limit | New default limit  
---|---|---  
vCPU per instance | 4 | 8  
Memory per instance | 12 GiB | 24 GiB  
Disk per instance | 20 GB | 40 GB  
  
You can now configure [custom instance types](https://developers.cloudflare.com/containers/platform/limits/#custom-instance-types) up to 8 vCPU, 24 GiB of memory, and 40 GB of disk without requesting a limit increase. Because maximum container image size matches instance disk space, larger disk limits also allow larger images.

For full details on predefined and custom instance sizes, refer to [Limits and Instance Types](https://developers.cloudflare.com/containers/platform/limits/).
