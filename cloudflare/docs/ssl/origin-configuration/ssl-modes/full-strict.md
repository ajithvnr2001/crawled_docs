---
url: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/
title: Full (strict) - SSL/TLS encryption modes \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:50.882148+00:00
---

# Full (strict) - SSL/TLS encryption modes · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /…

Origin server

  4. /[Encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)
  5. /Full (strict)



# Full (strict)

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUse whenRequired setup Prerequisites ProcessLimitations

Like [Full mode](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/), **Full (strict)** connects to the origin over HTTP for HTTP requests and HTTPS for HTTPS requests. On HTTPS connections, Cloudflare also validates the origin certificate.
    
    
    flowchart LR
        accTitle: Full - Strict SSL/TLS Encryption
        accDescr: For an HTTPS request, Cloudflare encrypts both connections and validates the origin certificate.
        A[Visitor] <--Encrypted--> B((Cloudflare))<--Encrypted--> C[("Origin server (verified) #9989;")]
    

## Use when

Choose **Full (strict)** when your origin meets the certificate requirements below. Enterprise customers who require HTTPS to the origin even for HTTP visits can use [Strict (SSL-Only Origin Pull)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/ssl-only-origin-pull/).

Your origin certificate must meet all of the following requirements.

  * It is within its validity period, meaning `notBeforeDate < now() < notAfterDate`.
  * It chains to a trusted certificate authority (CA). By default, this can be a [publicly trusted CA ↗︎](https://github.com/cloudflare/cfssl_trust) or [Cloudflare Origin CA](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/). If you upload CAs to a [Custom Origin Trust Store](https://developers.cloudflare.com/ssl/origin-configuration/custom-origin-trust-store/), Cloudflare uses the uploaded CAs in place of the default trust store.
  * A DNS name in the Subject Alternative Name (SAN) extension matches the requested or target hostname. Cloudflare uses the Common Name (CN) only if the certificate has no SAN extension.



Note

You can also set up [Authenticated Origin Pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/). Your origin can then verify the client certificate that Cloudflare presents on HTTPS connections.

## Required setup

### Prerequisites

Before enabling **Full (strict)** mode, make sure your origin:

  * Allows HTTPS connections on port `443`.
  * Presents a certificate matching the requirements above.



Otherwise, your visitors may experience a [526 error](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-526/).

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

Depending on your origin configuration, you may have to adjust settings to avoid [Mixed Content errors](https://developers.cloudflare.com/ssl/troubleshooting/mixed-content-errors/) or [redirect loops](https://developers.cloudflare.com/ssl/troubleshooting/too-many-redirects/).

[PreviousFull](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/)[NextStrict (SSL-Only Origin Pull)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/ssl-only-origin-pull/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/origin-configuration/ssl-modes/full-strict.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
