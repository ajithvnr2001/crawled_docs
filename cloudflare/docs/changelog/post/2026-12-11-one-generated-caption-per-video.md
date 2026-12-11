---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-one-generated-caption-per-video/
title: One generated caption per Stream video \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:11.990941+00:00
---

# One generated caption per Stream video · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-one-generated-caption-per-video/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## One generated caption per Stream video

[Stream](https://developers.cloudflare.com/stream/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Stream now limits each video to one generated caption. Requests for another language return a `409 Conflict` response.

Generated captions transcribe spoken audio. They do not translate it. To replace a generated caption, delete it and generate a new one. To add translations, upload separate caption files.

If caption generation fails, retry the request. You do not need to delete the failed caption.

For more information, refer to [Add captions](https://developers.cloudflare.com/stream/edit-videos/adding-captions/).
