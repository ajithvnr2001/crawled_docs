---
url: https://developers.cloudflare.com/cloudflare-one/email-security/reference/regional-processing/
title: Regional processing \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-21T08:35:49.777117+00:00
---

# Regional processing · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/reference/regional-processing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)

  4. /Reference
  5. /Regional processing



# Regional processing

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConfigure your processing location

Email security uses Cloudflare's [Data Localization Suite (DLS)](https://developers.cloudflare.com/data-localization/) to allow you to control where your emails are processed. You do not need Data Localization Suite with Email security to choose the different locations.

Note

Regional processing is only available for customers who deploy Email security via MX/Inline or BCC/Journaling.

Currently, you can process emails in the following regions:

  * US
  * Germany
  * India
  * Australia



## Configure your processing location

You choose a processing location when you connect a domain to Email security. To configure a location for an MX/Inline deployment, select your region under **Your mail processing location** when you update MX records. For more information, refer to [Set up MX/Inline deployment](https://developers.cloudflare.com/cloudflare-one/email-security/setup/pre-delivery-deployment/mx-inline-deployment-setup/).

To configure a location for a BCC/Journaling deployment with Gmail, select your region under **Select your processing location**. For more information, refer to [Connect your domains](https://developers.cloudflare.com/cloudflare-one/email-security/setup/post-delivery-deployment/bcc-journaling/bcc-setup/gmail-bcc-setup/connect-domains/).

[PreviousDispositions and attributes](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/)[NextTroubleshoot Email security](https://developers.cloudflare.com/cloudflare-one/email-security/troubleshooting/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/reference/regional-processing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
