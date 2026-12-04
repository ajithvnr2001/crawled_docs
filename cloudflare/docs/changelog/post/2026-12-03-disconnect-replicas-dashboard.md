---
url: https://developers.cloudflare.com/changelog/post/2026-12-03-disconnect-replicas-dashboard/
title: Disconnect Cloudflare Tunnel replicas from the dashboard \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.787760+00:00
---

# Disconnect Cloudflare Tunnel replicas from the dashboard · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-03-disconnect-replicas-dashboard/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 3, 2026

## Disconnect Cloudflare Tunnel replicas from the dashboard

[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)[Cloudflare Tunnel for SASE](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now disconnect [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) replicas from the Cloudflare dashboard. Before, this required the API.

On a tunnel's **Overview** tab, the **Replicas** section has two new actions:

  * **Disconnect all** disconnects every `cloudflared` replica of the tunnel.
  * The disconnect button in a replica's row disconnects only that replica.



Rotating a tunnel token stops `cloudflared` from opening new connections with the old token, but replicas that are already connected stay active. If your token is compromised, select **Also disconnect existing replicas** when you rotate the token. Cloudflare rotates the token first and then disconnects every replica, so they cannot reconnect with the old token.

![The Rotate Tunnel Token dialog with the Also disconnect existing replicas option](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=937,height=672,format=webp/_astro/tunnel-rotate-token-disconnect-replicas.aXUh9uA6.png)

For more information, refer to [Rotate a compromised token](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/remote-tunnel-permissions/#rotate-a-compromised-token) and [Disconnect replicas](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/remote-tunnel-permissions/#disconnect-replicas).
