---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-crawl-owned-zones/
title: Crawl your own site faster with /crawl \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.398574+00:00
---

# Crawl your own site faster with /crawl · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-crawl-owned-zones/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Crawl your own site faster with /crawl

[Browser Run](https://developers.cloudflare.com/browser-run/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

The Browser Run [`/crawl` endpoint](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/) has a new `ownedZoneCrawl` parameter for crawling sites on zones your Cloudflare account owns. Set it to `true`, and the crawler ignores the `crawl-delay` in the site's `robots.txt` and fetches up to ten pages at once.
    
    
    {
    	"url": "https://www.example.com/",
    	"ownedZoneCrawl": true,
    	"limit": 500
    }

The crawler adjusts how many pages it fetches at once to how your origin responds. It slows down on `5xx` errors and timeouts, and pauses for the `Retry-After` time on a `429` error. `robots.txt` `Allow` and `Disallow` rules and Content Signals still apply.

Requests to your site use the User-Agent `CloudflareBrowserRenderingCrawler/1.0 (owned-zone; ...)`, so you can identify these crawls in your logs and rules. Other sites the crawl reaches are crawled at the standard speed, with the standard User-Agent.

For details, refer to [Crawl your own site faster](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/#crawl-your-own-site-faster).
