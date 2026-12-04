---
url: https://developers.cloudflare.com/changelog/post/2026-12-02-static-route-redistribution/
title: Control static route redistribution to BGP peers \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.807427+00:00
---

# Control static route redistribution to BGP peers · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-02-static-route-redistribution/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 2, 2026

## Control static route redistribution to BGP peers

[Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/)[Magic Transit](https://developers.cloudflare.com/magic-transit/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare WAN and Magic Transit accounts can now control whether Cloudflare advertises static WAN routes to BGP peers over IPsec and GRE tunnels.

Static route redistribution is on by default, so existing BGP sessions keep their current behavior. When you turn it off, your BGP peers still receive routes learned from your other BGP peers and the prefixes in each tunnel's **Additional Advertised prefix list**.

The setting applies to every BGP session over IPsec and GRE tunnels in your account. Changes apply without resetting BGP sessions.

You can change the setting in the dashboard, under **Routes** > **BGP settings** , or through the API. The **BGP settings** tab replaces the **WAN configuration** tab and also contains the **CF Account ASN** setting.

For configuration details, refer to:

  * [Configure route redistribution for Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/configuration/how-to/configure-routes/#configure-route-redistribution)
  * [Configure route redistribution for Magic Transit](https://developers.cloudflare.com/magic-transit/how-to/configure-routes/#configure-route-redistribution)


