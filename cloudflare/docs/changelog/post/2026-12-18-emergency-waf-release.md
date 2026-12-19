---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-emergency-waf-release/
title: WAF Emergency Release - 2026-12-18 \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.595816+00:00
---

# WAF Emergency Release - 2026-12-18 · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-emergency-waf-release/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## WAF Emergency Release - 2026-12-18

[WAF](https://developers.cloudflare.com/waf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

This release introduces new rules in the Cloudflare Managed Ruleset for Node.js [CVE-2026-143945 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-143945). Supplementary information around the underlying vulnerability is available through Zero Wire [Node.js 26 JSON.parse() memory corruption lets remote attackers crash apps or run code ↗︎](https://radar.cloudflare.com/zero-wire/node-js-26-json-parse-memory-corruption).

Ruleset| Rule ID| Description| Previous Action| New Action| Comments  
---|---|---|---|---|---  
Cloudflare Managed Ruleset| ...ee639fae| NodeJS - DoS - CVE:[CVE-2026-143945 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-143945)| N/A| Block| This is a new detection.  
Cloudflare Managed Ruleset| ...dfed6ed0| NodeJS - DoS - CVE:[CVE-2026-143945 ↗︎](https://radar.cloudflare.com/zero-wire/cves/CVE-2026-143945)| N/A| Block| This is a new detection.
