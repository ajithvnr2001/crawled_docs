---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-arr-wan-to-wan/
title: Automatic Return Routing for traffic between WAN sites \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.379642+00:00
---

# Automatic Return Routing for traffic between WAN sites · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-arr-wan-to-wan/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Automatic Return Routing for traffic between WAN sites

[Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Automatic Return Routing (ARR) is now available for TCP and UDP traffic between Cloudflare WAN connections.

When ARR is enabled for a WAN on-ramp and traffic is routed to a WAN off-ramp, Cloudflare translates the source IP to an address in your Cloudflare Source IP range and ensures replies return over the tunnel or interconnect where the flow started. Cloudflare does not need a route back to the originating site, but the destination network must route your Cloudflare Source IP range back to Cloudflare. This feature enables dynamic support for overlapping IP space and also maintains symmetry when a site is connected through multiple on-ramps.

This is a change in behavior. If your account used ARR before this release, contact your account team to enable it.

For details, refer to [Configure Automatic Return Routing](https://developers.cloudflare.com/cloudflare-wan/configuration/how-to/configure-routes/#configure-automatic-return-routing).
