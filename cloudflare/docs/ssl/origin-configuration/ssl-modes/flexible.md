---
url: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/
title: Flexible - SSL/TLS encryption modes \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:51.323675+00:00
---

# Flexible - SSL/TLS encryption modes · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /…

Origin server

  4. /[Encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)
  5. /Flexible



# Flexible

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse whenRequired setup Prerequisites ProcessLimitations

With **Flexible** , HTTPS requests on the default port (`443`) are encrypted between the visitor and Cloudflare. Cloudflare uses HTTP to connect to your origin for those requests, so the origin does not need an SSL certificate for that traffic. For other supported HTTPS ports, refer to Limitations.
    
    
    flowchart LR
        accTitle: Flexible SSL/TLS on port 443
        accDescr: For HTTPS requests on port 443, your application encrypts traffic between the visitor and Cloudflare, but not between Cloudflare and your server.
        A[Visitor] <--Encrypted--> B((Cloudflare))<--Unencrypted--> C[(Origin server)]
    

## Use when

Choose this option when you cannot set up an SSL certificate on your origin or your origin does not support SSL/TLS.

## Required setup

### Prerequisites

Depending on your origin configuration, you may have to adjust settings to avoid [Mixed Content errors](https://developers.cloudflare.com/ssl/troubleshooting/mixed-content-errors/) or [redirect loops](https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/).

### Process

To change your encryption mode in the dashboard:

  1. In the Cloudflare dashboard, go to the **SSL/TLS Overview** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/ssl-tls)
  2. Select **Configure**.

  3. Under **Encryption mode** , select the individual mode that you want to use.

  4. Select **Save** in the **Encryption mode** section.




To let Cloudflare manage upgrades, use [Automatic SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/#automatic-ssltls-default). This schedules a scan. It does not switch your zone to a specific mode when you select **Save**.

To manage the mode yourself, first set [Automatic SSL/TLS](https://developers.cloudflare.com/api/resources/ssl/subresources/automatic_upgrader/methods/patch/) to `custom`. This stops automatic upgrades. Changing the zone to a less secure mode also disables automatic upgrades.

Then send a [`PATCH`](https://developers.cloudflare.com/api/resources/zones/subresources/settings/methods/edit/) request to `/zones/{zone_id}/settings/ssl`. Set `value` to `off`, `flexible`, `full`, `strict`, or `origin_pull`. Use `strict` for **Full (strict)**. Only Enterprise zones can use `origin_pull` for **Strict (SSL-Only Origin Pull)**.

## Limitations

Caution

If your origin forces HTTPS by automatically redirecting HTTP requests to HTTPS, do not use Flexible mode. Because Cloudflare connects to your origin over HTTP, this creates a redirect loop that makes your site inaccessible. Use [**Full**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/) or [**Full (strict)**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) mode instead.

Refer to [ERR_TOO_MANY_REDIRECTS](https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/) for troubleshooting guidance, or [Enforce HTTPS connections](https://developers.cloudflare.com/ssl/edge-certificates/encrypt-visitor-traffic/) to redirect traffic to HTTPS at the Cloudflare edge without setting up redirects at your origin.

Flexible mode is only supported for HTTPS connections on port 443 (default port). Other ports using HTTPS will fall back to [**Full** mode](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/).

If your application contains sensitive information (personalized data, user login), use [**Full**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/) or [**Full (Strict)**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) modes instead.

[Authenticated Origin Pull](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/) does not work when your [**SSL/TLS encryption mode**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/) is set to **Off** or **Flexible**.

  


[PreviousOff (no encryption)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/off/)[NextFull](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/origin-configuration/ssl-modes/flexible.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
