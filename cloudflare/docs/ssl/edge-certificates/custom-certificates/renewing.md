---
url: https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/renewing/
title: Renewal and expiration \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:53.905834+00:00
---

# Renewal and expiration · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/renewing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /…

[Edge certificates](https://developers.cloudflare.com/ssl/edge-certificates/)

  4. /[Custom certificates](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/)
  5. /Renewal and expiration



# Renewal and expiration

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRenew custom certificatesExpired certificatesMigrate to other certificate types

## Renew custom certificates

Since Cloudflare cannot renew uploaded certificates, you should ensure that you replace or [update](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/uploading/#update-or-renew-an-existing-custom-certificate) an expiring custom certificate before it expires, otherwise your visitors may not be able to connect.

Cloudflare automatically sends email notifications 30 and 14 days before your custom certificate expires. The email is sent to users who have the SSL/TLS, Administrator, or Super Administrator [roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/).

These notifications are reminders only. Cloudflare cannot renew an uploaded certificate for you — to maintain coverage, upload a replacement before the current certificate expires.

Note

When renewing a custom certificate, you can reuse a [previously generated CSR](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/certificate-signing-requests/).

If you are on an Enterprise plan and want to renew a custom (modern) certificate, consider requesting access to [Staging environment (Beta)](https://developers.cloudflare.com/ssl/edge-certificates/staging-environment/).

Renewing a certificate also rebuilds its certificate chain using Cloudflare's current trust store. Refer to [How Cloudflare builds the certificate chain](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/bundling-methodologies/#how-cloudflare-builds-the-certificate-chain).

## Expired certificates

If another active certificate - custom, [advanced](https://developers.cloudflare.com/ssl/edge-certificates/advanced-certificate-manager/), or [universal](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/) \- already covers some or all of the SANs in the expiring custom certificate, Cloudflare may remove the expiring custom certificate up to 24 hours before its expiration date (`Not After`, in UTC). There is no expected downtime due to certificate transition.

If no other certificate covers these hostnames, Cloudflare keeps the custom certificate until it expires, and then removes it.

Note

This 24-hour window is an automated fallback, not a deadline for renewal. You can [update your custom certificate](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/uploading/#update-or-renew-an-existing-custom-certificate) as soon as your CA issues the renewed certificate.

If the fallback certificate is not the one you want served, update your custom certificate before this window starts.

Affected domains and subdomains will fall back to any other active certificate covering the hostnames on the expiring certificate.

Caution

All certificates in a [certificate pack](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/#certificate-packs) are treated as one object. The expiration date of a certificate pack is equivalent to the soonest `Not After` date among the certificates in the pack.

For example if you have a custom certificate made of an ECSDA and a RSA certificate, if one of them expires the whole pack will be removed.

## Migrate to other certificate types

If you no longer want to use your custom certificate but still want your website or application to be covered with SSL/TLS, you can do the following:

  1. In the Cloudflare dashboard, go to the **Edge Certificates** page.

[ Go to **Edge Certificates** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/ssl-tls/edge-certificates)
  2. Make sure there is already an active [universal](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/) or [advanced](https://developers.cloudflare.com/ssl/edge-certificates/advanced-certificate-manager/) certificate covering the same hostnames.

  3. Delete your custom certificate.




[PreviousManage custom certificates](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/uploading/)[NextBundle methodologies](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/bundling-methodologies/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/edge-certificates/custom-certificates/renewing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
