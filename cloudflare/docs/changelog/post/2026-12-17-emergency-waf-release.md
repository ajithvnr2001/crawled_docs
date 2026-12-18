---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-emergency-waf-release/
title: WAF Emergency Release - 2026-12-17 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.587252+00:00
---

# WAF Emergency Release - 2026-12-17 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-emergency-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## WAF Emergency Release - 2026-12-17

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Updates

  * December 18, 2026, 07:25 UTC:Updated metadata for Cloudflare Managed Ruleset rule and released the same to Cloudflare Free Ruleset as well



This release introduces new rules in the Cloudflare Managed Ruleset and the Cloudflare Free Ruleset for PHP [CVE-2026-150728 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-150728). Supplementary information around the underlying vulnerability is available through Zero Wire [PHP fixes gb18030 SQL injection and Apache module use-after-free in December 2026 release ↗︎](https://radar.cloudflare.com/zero-wire/php-december-2026-security-release)

Ruleset| Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---  
Cloudflare Free Ruleset| ...e13e782e| PHP - Information Disclosure - [CVE-2026-150728 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-150728)| N/A| Block| This is a new detection  
Cloudflare Managed Ruleset| ...79d4c0a8| PHP - Information Disclosure - [CVE-2026-150728 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-150728)| N/A| Block| This is a new detection
