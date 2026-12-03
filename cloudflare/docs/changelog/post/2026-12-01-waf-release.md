---
url: https://developers.cloudflare.com/changelog/post/2026-12-01-waf-release/
title: WAF Release - 2026-12-01 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:51.975010+00:00
---

# WAF Release - 2026-12-01 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-01-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 1, 2026

## WAF Release - 2026-12-01

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release introduces new detections and updates to existing production rules (both beta and older production rules).

Ruleset| Rule ID| Legacy Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---|---  
Cloudflare Managed Ruleset| ...1e7aed1e| N/A| Drupal - Anomaly:Header:X-Forwarded-For - CVE:[CVE-2018-14774 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2018-14774)| Block| Disabled| This rule is being deprecated.  
Cloudflare Managed Ruleset| ...fd1bf420| N/A| Generic Rules - Remote Code Execution| Block| Block| This rule description is being updated to "Next.js - Remote Code Execution in Image Optimization"  
Cloudflare Managed Ruleset| ...5ea9966d| N/A| Broken Access Control - Directory Traversal (Beta)| Log| Disabled| This rule is merged into the original rule "Broken Access Control - Directory Traversal" (ID: ...cb14ded8).  
Cloudflare Managed Ruleset| ...7178209b| N/A| Next.js - Dangerous File Upload - CVE:[CVE-2026-119347 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-119347)| Log| Disabled| This is a new detection.  
Cloudflare Managed Ruleset| ...8c710a44| N/A| Magento - Template Injection - CVE:[CVE-2026-103849 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-103849)| Log| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...ba332ed3| N/A| PHP - Code Injection #3| Log| Disabled| This is a new detection.
