---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-waf-release/
title: WAF Release - 2026-12-09 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:56.062629+00:00
---

# WAF Release - 2026-12-09 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## WAF Release - 2026-12-09

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release moves a new detection from Log to Block and merges a beta rule into its original rule.

Ruleset| Rule ID| Legacy Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---|---  
Cloudflare Managed Ruleset| ...c85ea8a1| N/A| Microsoft ASP.NET - Deserialization - CVE:[CVE-2026-131914 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-131914)| Log| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...6f1885f2| N/A| Atlassian - Arbitrary File Access - CVE:[CVE-2026-21589 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-21589) \- Beta| Log| Block| This rule is merged into the original rule "Atlassian - Arbitrary File Access - CVE:[CVE-2026-21589 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-21589)" (ID: ...e919cd31).
