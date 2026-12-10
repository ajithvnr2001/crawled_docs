---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-br-quick-actions-validation/
title: Browser Run: Quick Actions reject requests that cannot succeed \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:55.915721+00:00
---

# Browser Run: Quick Actions reject requests that cannot succeed · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-br-quick-actions-validation/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## Browser Run: Quick Actions reject requests that cannot succeed

[Browser Run](https://developers.cloudflare.com/browser-run/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Browser Run Quick Actions](https://developers.cloudflare.com/browser-run/quick-actions/) now check two kinds of request that could never succeed and return a `400` with a message that names the field. Before, these requests failed late or returned results that did not match what you asked for.

**`waitForTimeout` must be less than `actionTimeout`**

If `actionTimeout` is not set, the request stops after 60 seconds. A `waitForTimeout` of 60 seconds or more without a larger `actionTimeout` always timed out. The request returned a `422` after about two minutes. It now returns a `400` at once. To wait longer, set `actionTimeout` to more than `waitForTimeout`:
    
    
    {
    	"url": "https://example.com",
    	"waitForTimeout": 60000,
    	"actionTimeout": 90000
    }

This applies to all Quick Actions, including [/snapshot](https://developers.cloudflare.com/browser-run/quick-actions/snapshot/) and [/crawl](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/) jobs. `waitForSelector` timeouts are not checked.

**Viewport values must be ones Chrome can apply**

  * `viewport.width` and `viewport.height` must be whole numbers from 0 to 10,000,000.
  * `viewport.deviceScaleFactor` must be `0` or a number from `0.01` to `100`.



Values outside these ranges now return a `400`.

**`/scrape` and `/links` now apply wait and script options**

[/scrape](https://developers.cloudflare.com/browser-run/quick-actions/scrape-endpoint/) and [/links](https://developers.cloudflare.com/browser-run/quick-actions/links-endpoint/) accepted `addScriptTag`, `addStyleTag`, `waitForSelector` and `waitForTimeout` but did not apply them. Elements that a script adds, or that the page renders late, could be missing from the results. Both endpoints now apply these options after the page loads, as [/content](https://developers.cloudflare.com/browser-run/quick-actions/content-endpoint/) and [/screenshot](https://developers.cloudflare.com/browser-run/quick-actions/screenshot-endpoint/) do.

**Other fixes**

  * [/crawl](https://developers.cloudflare.com/browser-run/quick-actions/crawl-endpoint/) jobs are more reliable on sites with large sitemaps or a `crawl-delay` rule in `robots.txt`.
  * Quick Actions with a very large `data:` URL as the `url` no longer fail.
  * [Session recordings](https://developers.cloudflare.com/browser-run/features/session-recording/) that are very large no longer fail to load.
  * [CDP](https://developers.cloudflare.com/browser-run/cdp/) `/json/*` requests now return `410` instead of a `5xx` error when the browser session closes during the request.



For timer details, refer to [Quick Actions timeouts](https://developers.cloudflare.com/browser-run/reference/timeouts/).
