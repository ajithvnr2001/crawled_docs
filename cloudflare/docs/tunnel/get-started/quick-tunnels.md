---
url: https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/
title: Quick Tunnels \u00b7 Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:51.314889+00:00
---

# Quick Tunnels · Cloudflare Docs

> Source: https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)
  3. /[Get started](https://developers.cloudflare.com/tunnel/get-started/)
  4. /Quick Tunnels



# Quick Tunnels

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesCreate a Quick TunnelRestrict access by email Repeat the flag Use a comma-separated list Allow an email domainLimitations

Quick Tunnels create a temporary `trycloudflare.com` URL for a local service. You do not need a Cloudflare account or domain.

Note

Quick Tunnels are for testing and development. For production, [create a Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/).

## Prerequisites

  * [Install the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) or [install `cloudflared`](https://developers.cloudflare.com/tunnel/downloads/). You do not need to sign in to `cf` to create a Quick Tunnel. If `cloudflared` is not installed, `cf` offers to download it.
  * Start a local HTTP server. This example uses `http://localhost:8080`.



## Create a Quick Tunnel

  1. In a terminal, start a Quick Tunnel:
         
         cf tunnels quick-start http://localhost:8080
         
         cloudflared tunnel --url http://localhost:8080

  2. Open the `trycloudflare.com` URL printed in the terminal.




Anyone with the URL can access your local service. The URL stops working when you stop the `cf` or `cloudflared` process.

## Restrict access by email

Use `--allowed-mail` to require email authentication. Visitors receive a one-time PIN before they can access your service.

`--allowed-mail` requires `cloudflared` 2026.9.2 or later. If you use `cf` and an older `cloudflared` is in your `PATH`, [update `cloudflared`](https://developers.cloudflare.com/tunnel/guides/update-cloudflared/) first.

  1. Start a Quick Tunnel with an allowed email address:
         
         cf tunnels quick-start http://localhost:8080 --allowed-mail alice@example.com
         
         cloudflared tunnel --url http://localhost:8080 --allowed-mail alice@example.com

  2. Share the generated URL with the allowed visitor.

  3. The visitor opens the URL and enters their email address.

  4. The visitor enters the one-time PIN sent to their email.




The visitor does not need a Cloudflare account.

### Repeat the flag

Repeat `--allowed-mail` to allow multiple email addresses:
    
    
    cf tunnels quick-start http://localhost:8080 \
      --allowed-mail alice@example.com \
      --allowed-mail bob@example.com
    
    
    cloudflared tunnel --url http://localhost:8080 \
      --allowed-mail alice@example.com \
      --allowed-mail bob@example.com

### Use a comma-separated list

Separate multiple email addresses with commas:
    
    
    cf tunnels quick-start http://localhost:8080 \
      --allowed-mail 'alice@example.com,bob@example.com'
    
    
    cloudflared tunnel --url http://localhost:8080 \
      --allowed-mail 'alice@example.com,bob@example.com'

### Allow an email domain

Use `*@example.com` to allow every address from a domain. Enclose wildcard values in quotes to prevent shell expansion:
    
    
    cf tunnels quick-start http://localhost:8080 --allowed-mail '*@example.com'
    
    
    cloudflared tunnel --url http://localhost:8080 --allowed-mail '*@example.com'

To change who can access the service, stop the process and start a new Quick Tunnel. Access ends for everyone when the process stops.

## Limitations

  * Quick Tunnels have no uptime guarantee.
  * Each Quick Tunnel supports up to 200 in-flight requests. Additional requests return a `429` response.
  * Quick Tunnels do not support Server-Sent Events (SSE).
  * Email authentication requires an interactive browser session. It does not support non-interactive clients.
  * The hostname changes each time you create a Quick Tunnel.



For stable hostnames and production traffic, [create a Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/).

[PreviousOverview](https://developers.cloudflare.com/tunnel/get-started/)[NextOverview](https://developers.cloudflare.com/tunnel/concepts/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/tunnel/get-started/quick-tunnels/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
