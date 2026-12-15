---
url: https://developers.cloudflare.com/ssl/origin-configuration/ssl-tls-recommender/
title: SSL/TLS Recommender \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:51.050808+00:00
---

# SSL/TLS Recommender · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/origin-configuration/ssl-tls-recommender/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /Origin server
  4. /SSL/TLS Recommender



# SSL/TLS Recommender

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewManage encryption mode upgradesHow it works

The SSL/TLS Recommender was designed to suggest a stronger encryption mode by email. The Recommender is deprecated. [Automatic SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/#automatic-ssltls-default) uses origin checks to test and apply upgrades.

## Manage encryption mode upgrades

  1. In the dashboard, go to **SSL/TLS** > **Overview** and select **Configure**.
  2. Under **Encryption mode** , select **Automatic SSL/TLS** to allow upgrades or select an individual mode to manage it yourself.
  3. Select **Save**.



With the API, [check your enrollment](https://developers.cloudflare.com/api/resources/ssl/subresources/automatic_upgrader/methods/get/) or [update it](https://developers.cloudflare.com/api/resources/ssl/subresources/automatic_upgrader/methods/patch/) using the `ssl_automatic_mode` setting. The values are `auto` and `custom`.

## How it works

Automatic SSL/TLS schedules periodic scans. Changing your enrollment does not request an immediate scan. Refer to [scan eligibility and frequency](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/#additional-details) and [Cloudflare site crawling](https://developers.cloudflare.com/fundamentals/reference/cloudflare-site-crawling/) for details.

[PreviousAutomatic key exchange to origins](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/)[NextSetup](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/origin-configuration/ssl-tls-recommender.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
