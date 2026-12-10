---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-traffic-profiles/
title: Reuse Gateway policy conditions with traffic profiles \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:56.109843+00:00
---

# Reuse Gateway policy conditions with traffic profiles · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-traffic-profiles/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## Reuse Gateway policy conditions with traffic profiles

[Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Gateway now supports **traffic profiles** , named groups of selector conditions that you can reuse across policies. For example, define your office IP ranges or a set of device posture checks once, then reference that profile wherever those conditions apply. Update the profile to update every referencing policy.

Each profile contains conditions from one section: traffic, identity, or device posture. The profile editor shows compatible policy types and the policies using the profile. You can also detach a profile from an individual policy to keep its current conditions and edit them independently.

To get started, go to **Traffic controls** > **Traffic profiles** in Cloudflare One, or refer to [Traffic profiles](https://developers.cloudflare.com/cloudflare-one/traffic-controls/traffic-profiles/).
