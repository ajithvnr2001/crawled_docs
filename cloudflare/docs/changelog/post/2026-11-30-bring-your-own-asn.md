---
url: https://developers.cloudflare.com/changelog/post/2026-11-30-bring-your-own-asn/
title: Bring your own ASN with BYOIP \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:36.402010+00:00
---

# Bring your own ASN with BYOIP · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-11-30-bring-your-own-asn/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)November 30, 2026

## Bring your own ASN with BYOIP

[BYOIP](https://developers.cloudflare.com/byoip/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Bring Your Own IP (BYOIP)](https://developers.cloudflare.com/byoip/) now supports self-service onboarding with your own autonomous system number (ASN). You can use your ASN as the origin for your prefixes instead of Cloudflare's AS13335, retaining your routing identity while using Cloudflare's services.

To get started, select your ASN when adding a prefix and verify ownership by publishing your validation token in the ASN's `aut-num` record. ASN verification is reused for additional prefixes in the same Cloudflare account. Self-service ASN verification supports AFRINIC, APNIC, ARIN, and RIPE. For a LACNIC-registered ASN, contact your account team.

BYOIP also validates Autonomous System Provider Authorization (ASPA) data for your ASN. Publishing an ASPA is optional. If you publish one, its provider list must include AS13335. You can keep other authorized providers.

Follow the [BYOIP onboarding guide](https://developers.cloudflare.com/byoip/get-started/) to configure your prefix and verify ownership. For help interpreting validation results, refer to [Troubleshoot prefix validation](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/).
