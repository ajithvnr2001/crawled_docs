---
url: https://developers.cloudflare.com/changelog/post/2026-12-18-hostname-targets/
title: Connect to Access for Infrastructure targets by hostname instead of IP address (beta) \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.732182+00:00
---

# Connect to Access for Infrastructure targets by hostname instead of IP address (beta) · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-18-hostname-targets/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 18, 2026

## Connect to Access for Infrastructure targets by hostname instead of IP address (beta)

[Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now create [Access for Infrastructure](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/) targets that users connect to by hostname, such as `ssh.internal.local`, instead of by IP address. Previously, a target's hostname was only a label for selecting targets in applications, and users always connected by IP address.

Hostname targets fit infrastructure that changes often, like autoscaling groups and servers that are regularly replaced or re-provisioned. When a server's IP address changes, its target keeps working, so you do not have to update targets to match.

A hostname target works with a hostname route to a Cloudflare Tunnel or Mesh node. The target decides which Access policies apply, and the route carries the traffic to your network. You can use an existing route that already covers the hostname, or create an [exact route](https://developers.cloudflare.com/cloudflare-one/networks/routes/add-routes/#match-types) for that hostname only. Existing infrastructure applications continue to match targets by hostname or tag, so they select hostname targets without any changes.

Users connect by hostname with the Cloudflare One Client:
    
    
    ssh alice@ssh.internal.local

Hostname targets are also compatible with [browser-based RDP](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/use-cases/rdp/rdp-browser/).

Access applies a hostname target only to connections made by its hostname. If the server's IP address is also reachable, for example through a CIDR route, refer to [Other paths to the server](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/#other-paths-to-the-server).

Hostname targets are in beta. For more information, refer to [Hostname targets](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/infrastructure-apps/#hostname-targets).
