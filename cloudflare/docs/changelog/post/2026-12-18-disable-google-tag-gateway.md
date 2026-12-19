---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-disable-google-tag-gateway/
title: Turn off Google tag gateway for specific hostnames with Configuration Rules \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.610863+00:00
---

# Turn off Google tag gateway for specific hostnames with Configuration Rules · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-disable-google-tag-gateway/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Turn off Google tag gateway for specific hostnames with Configuration Rules

[Google tag gateway for advertisers](https://developers.cloudflare.com/google-tag-gateway/)[Rules](https://developers.cloudflare.com/rules/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Configuration Rules](https://developers.cloudflare.com/rules/configuration-rules/) now include a [Disable Google tag gateway](https://developers.cloudflare.com/rules/configuration-rules/settings/#disable-google-tag-gateway) setting, so you can choose which hostnames in a zone use [Google tag gateway for advertisers](https://developers.cloudflare.com/google-tag-gateway/).

Google tag gateway is configured for the whole zone, and until now it applied to every hostname. If some of your hostnames run their own Google Tag Manager setup, you can keep Google tag gateway enabled for the zone and create a configuration rule that turns it off where it should not run. On matching requests, Google tag gateway does not inject the tag and does not proxy requests to the measurement path.

For example, a rule with this expression and the Disable Google tag gateway setting keeps Google tag gateway running only on `shop.example.com`:
    
    
    (http.host ne "shop.example.com")

The setting is available on all plans, in the dashboard and through the API (`"disable_google_tag_gateway": true`). If your own page code loads the Google tag from a hostname's measurement path, keep Google tag gateway on for that hostname; otherwise those requests go to your origin and the tags stop reporting.

For details, refer to [Zone-level configuration](https://developers.cloudflare.com/google-tag-gateway/#zone-level-configuration).
