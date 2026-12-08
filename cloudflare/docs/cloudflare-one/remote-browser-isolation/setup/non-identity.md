---
url: https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/non-identity/
title: Non-identity on-ramps \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:11.084070+00:00
---

# Non-identity on-ramps · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/non-identity/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Remote browser isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/)

  4. /[Set up Browser Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/)
  5. /Non-identity on-ramps



# Non-identity on-ramps

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up non-identity browser isolation

On-ramps are the methods used to route traffic from your network to Cloudflare for inspection. With Cloudflare One, you can isolate HTTP traffic from on-ramps such as [proxy endpoints](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy-endpoints/) (which your browser connects to via PAC files to send traffic through Gateway) or [Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/zero-trust/cloudflare-gateway/) (formerly Magic WAN, which connects your network to Cloudflare through GRE or IPsec tunnels). Since these on-ramps do not require users to log in to the Cloudflare One Client, [identity-based policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/identity-selectors/) are not supported.

Note

If you want to apply Isolate policies based on user identity, you will need to either install the [Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/) or manually redirect users to the [Clientless Web Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/clientless-browser-isolation/) URL.

## Set up non-identity browser isolation

  1. [Install a Cloudflare certificate](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/user-side-certificates/) on your devices.

  2. Connect your infrastructure to Gateway using one of the following on-ramps:

     * Configure your browser to forward traffic to a Gateway proxy endpoint with [PAC files](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy-endpoints/) (Proxy Auto-Configuration files that tell the browser which traffic to route through the proxy).
     * Connect your enterprise site router to Gateway with the [anycast GRE or IPsec tunnel on-ramp to Cloudflare WAN](https://developers.cloudflare.com/cloudflare-wan/zero-trust/cloudflare-gateway/) (site-to-site encrypted tunnels between your network and Cloudflare).
  3. Enable non-identity browser isolation:

     1. In [Cloudflare One ↗︎](https://one.dash.cloudflare.com/), go to **Browser isolation** > **Browser isolation settings**.
     2. Turn on **Allow isolated HTTP traffic when user identity is unknown**.

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

     1. Get your current Browser Isolation settings:
            
            cf zero-trust gateway configurations get

Note the value of `settings.browser_isolation.url_browser_isolation_enabled`.

     2. Turn on non-identity browser isolation with [`cf zero-trust gateway configurations edit`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-configurations-edit):
            
            cf zero-trust gateway configurations edit \
              --settings-browser-isolation-non-identity-enabled true \
              --settings-browser-isolation-url-browser-isolation-enabled <CURRENT_VALUE>

`configurations edit` replaces the whole `browser_isolation` settings group, so pass the current value of `--settings-browser-isolation-url-browser-isolation-enabled` (**Allow users to open a remote browser without the device client**) to keep it.

  4. Build a non-identity [HTTP policy](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/) to isolate websites in a remote browser.




[PreviousClientless Web Isolation](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/setup/clientless-browser-isolation/)[NextIsolation policies](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/remote-browser-isolation/setup/non-identity.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
