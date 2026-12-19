---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-exact-hostname-routes/
title: Route a single hostname without its subdomains with Cloudflare Tunnel and Mesh \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.626671+00:00
---

# Route a single hostname without its subdomains with Cloudflare Tunnel and Mesh · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-exact-hostname-routes/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Route a single hostname without its subdomains with Cloudflare Tunnel and Mesh

[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)[Cloudflare Tunnel for SASE](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)[Cloudflare Mesh](https://developers.cloudflare.com/mesh/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Hostname routes to a Cloudflare Tunnel or Mesh node now support two match types:

  * **Hostname and subdomains** (suffix): Covers the hostname and every subdomain. This is the default, and existing routes keep this behavior.
  * **Only this hostname** (exact): Covers the hostname only.



Use an exact route to send one hostname to a different tunnel or Mesh node than its parent domain. For example, with a suffix route for `internal.local` to tunnel A and an exact route for `ssh.internal.local` to tunnel B, traffic for `ssh.internal.local` goes to tunnel B and traffic for `db.internal.local` goes to tunnel A.

When more than one route covers a hostname, an exact route takes precedence, followed by the longest suffix route. To check which route handles a hostname, use **Test a route** on the **Routes** page, which now accepts hostnames.

Set the match type in **Match** when you add or edit a route, or with the `match_type` field in the API.

For more information, refer to [Add a hostname route](https://developers.cloudflare.com/cloudflare-one/networks/routes/add-routes/#add-a-hostname-route).
