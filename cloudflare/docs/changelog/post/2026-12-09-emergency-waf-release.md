---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-emergency-waf-release/
title: WAF Emergency Release - 2026-12-09 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:55.937959+00:00
---

# WAF Emergency Release - 2026-12-09 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-emergency-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## WAF Emergency Release - 2026-12-09

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release introduces new Microsoft HTTP.sys and Microsoft ASP.NET security advisory mapped rules in the Cloudflare Managed Ruleset and the Cloudflare Free Ruleset. It also renames an existing rule in each ruleset to identify [CVE-2026-142748 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-142748), with no change to its detection or action. Supplementary information around the security advisories covered is available through Zero Wire [iis2bleed: HTTP.sys over-read leaks IIS web.config and, on some sites, leads to code execution ↗︎](https://radar.cloudflare.com/zero-wire/iis2bleed-http-sys-over-read) and [.NET Framework flaw lets unauthenticated attackers run code through ASP.NET applications ↗︎](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce).

Ruleset| Rule ID| Legacy Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---|---  
Cloudflare Free Ruleset| ...9b19a3c6| N/A| Code Injection - Anomalous URL Path| Block| N/A| Rule description and metadata updated to Microsoft ASP.NET - Code Injection - CVE:[CVE-2026-142748 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-142748)  
Cloudflare Free Ruleset| ...667b7886| N/A| Microsoft ASP.NET - Code Injection - CVE:[CVE-2026-142748 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-142748) \- 2| N/A| Block| This is a new detection.  
Cloudflare Free Ruleset| ...0b5dd1c7| N/A| Microsoft HTTP.sys - Information Disclosure - CVE:[CVE-2026-145705 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-145705)| N/A| Block| This is a new detection.  
Cloudflare Free Ruleset| ...1cff6050| N/A| Microsoft HTTP.sys - Information Disclosure - CVE:[CVE-2026-145705 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-145705) \- 2| N/A| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...e82384ae| N/A| Code Injection - Anomalous URL Path| Block| N/A| Rule description and metadata updated to Microsoft ASP.NET - Code Injection - CVE:[CVE-2026-142748 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-142748)  
Cloudflare Managed Ruleset| ...2fb9f299| N/A| Microsoft ASP.NET - Code Injection - CVE:[CVE-2026-142748 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-142748) \- 2| N/A| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...19b07483| N/A| Microsoft HTTP.sys - Information Disclosure - CVE:[CVE-2026-145705 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-145705)| N/A| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...45fe2401| N/A| Microsoft HTTP.sys - Information Disclosure - CVE:[CVE-2026-145705 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-145705) \- 2| N/A| Block| This is a new detection.
