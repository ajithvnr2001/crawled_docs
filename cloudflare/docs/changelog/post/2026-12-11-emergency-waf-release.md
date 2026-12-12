---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-emergency-waf-release/
title: WAF Emergency Release - 2026-12-11 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:40.949949+00:00
---

# WAF Emergency Release - 2026-12-11 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-emergency-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## WAF Emergency Release - 2026-12-11

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release introduces new rules in the Cloudflare Managed Ruleset and the Cloudflare Free Ruleset to cover out of band Microsoft Internet Information Services Remote Code Execution Vulnerability [CVE-2026-105519 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-105519). Supplementary information around the security advisories covered is available through Zero Wire [Exploited Microsoft IIS flaw bypasses access restrictions in ASP.NET Forms authentication apps ↗︎](https://radar.cloudflare.com/zero-wire/microsoft-iis-forms-authentication-bypass)

Ruleset| Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---  
Cloudflare Free Ruleset| ...c34e398f| Microsoft IIS - Auth Bypass - CVE:[CVE-2026-105519 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-105519)| N/A| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...53d12139| Microsoft IIS - Auth Bypass - CVE:[CVE-2026-105519 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-105519)| N/A| Block| This is a new detection.
