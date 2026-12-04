---
url: https://developers.cloudflare.com/pages/how-to/preview-with-cloudflare-tunnel/
title: Preview local projects with Cloudflare Tunnel \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:43.501986+00:00
---

# Preview local projects with Cloudflare Tunnel · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/how-to/preview-with-cloudflare-tunnel/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /How to
  4. /Preview local projects with Cloudflare Tunnel



# Preview local projects with Cloudflare Tunnel

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewInstalling Cloudflare TunnelRun a local serviceStart a Cloudflare TunnelNext steps

[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) runs a lightweight daemon (`cloudflared`) in your infrastructure that establishes outbound connections between your origin web server and the Cloudflare global network. You can use a [Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) to provide temporary access to services running on your local machine.

Cloudflare Pages provides unique [deploy preview URLs](https://developers.cloudflare.com/pages/configuration/preview-deployments/) for new branches and commits. To share a locally running application during development, install `cloudflared` and start a Quick Tunnel. You do not need a Cloudflare account.

## Installing Cloudflare Tunnel

Cloudflare Tunnel can be installed on Windows, Linux, and macOS. To learn about installing Cloudflare Tunnel, refer to the [Install cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/downloads/) page in the Cloudflare One documentation.

Confirm that `cloudflared` is installed correctly by running `cloudflared --version` in your command line:
    
    
    cloudflared --version
    
    
    cloudflared version 2025.2.0 (built 2025-02-04-1420 UTC)

## Run a local service

The easiest way to get up and running with Cloudflare Tunnel is to have an application running locally, such as a [React](https://developers.cloudflare.com/pages/framework-guides/deploy-a-react-site/) or [SvelteKit](https://developers.cloudflare.com/pages/framework-guides/deploy-a-svelte-kit-site/) site. When developing an application with these frameworks, they typically provide a script such as `npm run dev` that mounts the application on a `localhost` port. For example, Vite runs your in-development application on port `5173`, making it accessible at `http://localhost:5173`.

## Start a Cloudflare Tunnel

With a local development server running, start a new Quick Tunnel by running `cloudflared tunnel` in a new terminal window, passing the `--url` flag with your `localhost` URL and port. `cloudflared` outputs logs to your terminal, including a banner with your tunnel URL:
    
    
    cloudflared tunnel --url http://localhost:5173
    
    
    INF Thank you for trying Cloudflare Tunnel. Doing so, without a Cloudflare account, is a quick way to experiment and try it out. However, be aware that these account-less Tunnels have no uptime guarantee.
    INF Requesting new quick Tunnel on trycloudflare.com...
    INF +--------------------------------------------------------------------------------------------+
    INF |  Your quick Tunnel has been created! Visit it at (it may take some time to be reachable):  |
    INF |  https://seasonal-deck-organisms-sf.trycloudflare.com                                        |
    INF +--------------------------------------------------------------------------------------------+

In this example, the randomly generated URL `https://seasonal-deck-organisms-sf.trycloudflare.com` has been created and assigned to your tunnel instance. Visiting this URL in a browser displays your running application, with requests securely forwarded through Cloudflare's global network to `localhost:5173`:

![Cloudflare Tunnel example rendering a randomly-generated URL](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2078,height=1699,format=webp/_astro/tunnel.DK_OjmvC.png)

## Next steps

Cloudflare Tunnel can be configured in a variety of ways and can be used beyond providing access to your in-development applications. For example, you can provide `cloudflared` with a [configuration file](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/) to add more complex routing and tunnel setups beyond a simple `--url` flag. You can also [attach a Cloudflare DNS record](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/dns/) to a domain or subdomain for an easily accessible, long-lived tunnel to your local machine.

Finally, by incorporating Cloudflare Access, you can provide [secure access to your tunnels](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/) without exposing your entire server or compromising on security. Refer to the [Cloudflare One documentation](https://developers.cloudflare.com/cloudflare-one/) to learn more about Cloudflare's Zero Trust tools.

[PreviousInstall private packages](https://developers.cloudflare.com/pages/how-to/npm-private-registry/)[NextRedirect *.pages.dev to a custom domain](https://developers.cloudflare.com/pages/how-to/redirect-to-custom-domain/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/how-to/preview-with-cloudflare-tunnel.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
