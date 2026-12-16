---
url: https://developers.cloudflare.com/changelog/post/2026-12-15-waf-release/
title: WAF Release - 2026-12-15 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:18.853711+00:00
---

# WAF Release - 2026-12-15 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-15-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 15, 2026

## WAF Release - 2026-12-15

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release introduces new detections and updates to existing production rules (metadata update to older production rules).

Ruleset| Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---  
Cloudflare Free Ruleset| ...8a1681fb| Generic Rules - Authentication Bypass| Block| Block| Rule description and metadata are being updated to "EmDash - Auth Bypass - Dev endpoints"  
Cloudflare Free Ruleset| ...63c3ebd4| Anomaly - Embedded Application Request| Block| Block| Rule description and metadata are being updated to "EmDash - Auth Bypass - OAuth endpoint"  
Cloudflare Managed Ruleset| ...3f53db3c| Generic Rules - Authentication Bypass| Block| Block| Rule description and metadata are being updated to "EmDash - Auth Bypass - Dev endpoints"  
Cloudflare Managed Ruleset| ...36ba9f71| Anomaly - Embedded Application Request| Block| Block| Rule description and metadata are being updated to "EmDash - Auth Bypass - OAuth endpoint"  
Cloudflare Managed Ruleset| ...9e1a4be4| Generic Rules - Auth Bypass| N/A| Log| This is a new detection
