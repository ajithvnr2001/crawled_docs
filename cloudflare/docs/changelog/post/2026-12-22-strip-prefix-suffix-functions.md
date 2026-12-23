---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-strip-prefix-suffix-functions/
title: Remove a known prefix or suffix with strip functions \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.226234+00:00
---

# Remove a known prefix or suffix with strip functions · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-strip-prefix-suffix-functions/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## Remove a known prefix or suffix with strip functions

[Rules](https://developers.cloudflare.com/rules/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Rules supports two new functions for removing a known value from the start or end of a string. All HTTP products support these functions on all plans:

  * `strip_prefix()` removes a prefix from the start of a value.
  * `strip_suffix()` removes a suffix from the end of a value.



Each function removes the prefix or suffix once, and returns the value unchanged if it does not match. Matching is exact and case-sensitive. If the input value is nil, these functions return nil.

For example, this expression removes your domain from the hostname to compare only the subdomain:
    
    
    strip_suffix(http.host, ".example.com") in {"shop" "store"}

For details, refer to the [`strip_prefix()`](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#strip_prefix) and [`strip_suffix()`](https://developers.cloudflare.com/ruleset-engine/rules-language/functions/#strip_suffix) function references.
