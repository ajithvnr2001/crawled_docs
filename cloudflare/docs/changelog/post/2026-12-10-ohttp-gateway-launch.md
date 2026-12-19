---
url: https://developers.cloudflare.com/changelog/post/2026-12-10-ohttp-gateway-launch/
title: Cloudflare's managed OHTTP Gateway is now available \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.471571+00:00
---

# Cloudflare's managed OHTTP Gateway is now available · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-10-ohttp-gateway-launch/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Cloudflare's managed OHTTP Gateway is now available

[Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/) is now available as an add-on to Pro, Business, and Enterprise CDN plans. It implements an [RFC 9458 ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html) Oblivious HTTP (OHTTP) gateway, making the privacy-preserving technology behind [Flo Health's Anonymous Mode ↗︎](https://www.theverge.com/2022/9/14/23351957/flo-period-tracker-privacy-anonymous-mode) and [Apple's Private Cloud Compute ↗︎](https://security.apple.com/documentation/private-cloud-compute/requestflow#Network-transport) more broadly accessible.

Enable OHTTP Gateway on your zone to start receiving encrypted OHTTP requests. The client sends encrypted requests to a third-party relay; the relay forwards them to your zone's OHTTP Gateway. Cloudflare decrypts them without seeing or exposing client IP addresses, and your servers only see plain HTTP. You will pay $5/million requests, with a free tier of 1 million requests/month.

Turn on the OHTTP Gateway in Cloudflare Dashboard or via API:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Write`

Enable OHTTP Gatewaybash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ohttp-gateway" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Read our [docs](https://developers.cloudflare.com/ohttp/gateway/) for tips on configuring your client and third-party relay. To learn more about OHTTP and why we built a managed Gateway, check out our [announcement blog post ↗︎](https://blog.cloudflare.com/announcing-cloudflare-ohttp-gateway/).
