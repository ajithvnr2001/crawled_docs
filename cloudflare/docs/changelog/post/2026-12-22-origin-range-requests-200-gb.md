---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-origin-range-requests-200-gb/
title: Cache files up to 200 GB with Origin Range Requests on Enterprise plans \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-24T08:29:46.681542+00:00
---

# Cache files up to 200 GB with Origin Range Requests on Enterprise plans · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-origin-range-requests-200-gb/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 22, 2026

## Cache files up to 200 GB with Origin Range Requests on Enterprise plans

[Cache / CDN](https://developers.cloudflare.com/cache/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

On Enterprise plans, [Origin Range Requests](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/#origin-range-requests) now let you cache files up to **200 GB** without asking for a limit increase. Other requests keep the **5 GB** default.

Cloudflare checks the size of the entire file, even when a client requests only part of it. If [your origin supports range requests](https://developers.cloudflare.com/cache/reference/range-requests/#test-origin-range-support), Cloudflare can fetch and cache just the ranges it needs, such as when a viewer skips ahead in a 20 GB video. [Cache Reserve](https://developers.cloudflare.com/cache/advanced-configuration/cache-reserve/#limits) does not support Origin Range Requests, so Cloudflare still fetches files that are eligible for it in full.

This [Cache Rule](https://developers.cloudflare.com/cache/how-to/cache-rules/create-api/) makes files under `/public/videos/` eligible for caching and turns on Origin Range Requests:
    
    
    {
    	"expression": "starts_with(http.request.uri.path, \"/public/videos/\")",
    	"action": "set_cache_settings",
    	"action_parameters": {
    		"cache": true,
    		"origin_range_requests": {
    			"mode": "on"
    		}
    	}
    }

In a Worker, you can also set [`cf.originRangeRequests`](https://developers.cloudflare.com/workers/runtime-apis/request/#the-cf-property-requestinitcfproperties) to `"on"` for an eligible `fetch()`. Cloudflare ignores it when you fetch a hostname on another Cloudflare zone.

**A custom limit on your zone overrides both defaults.** To switch to the [default limits](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/#cacheable-size-limits), first turn on Origin Range Requests for every file larger than 5 GB that you want to cache. Then ask your account team or [Cloudflare Support](https://developers.cloudflare.com/support/contacting-cloudflare-support/) to remove the custom limit.
