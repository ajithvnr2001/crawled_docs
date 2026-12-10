---
url: https://developers.cloudflare.com/cloudflare-one/email-security/settings/submission-settings/phishnet-365/
title: PhishNet Microsoft 365 \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-10T16:34:56.715820+00:00
---

# PhishNet Microsoft 365 · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/settings/submission-settings/phishnet-365/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)Settings

  4. /[Submission settings](https://developers.cloudflare.com/cloudflare-one/email-security/settings/submission-settings/)
  5. /PhishNet Microsoft 365



# PhishNet Microsoft 365

Last updated Dec 10, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCloudy summaries Phishing simulation campaigns Turn off Cloudy summaries

PhishNet is an add-in button that helps users to submit directly to Email security phish samples missed by Email security's detection.

To set up PhishNet Microsoft 365:

  1. Get the customized manifest URL from [Cloudflare One ↗︎](https://one.dash.cloudflare.com/?to=/:account/email-security/settings/email-policy/phish-submission?tab=phish-submission).
  2. Log in to the [Microsoft admin panel ↗︎](https://admin.microsoft.com/).
  3. Go to **Microsoft 365 admin center** > **Settings** > **Integrated Apps**.
  4. Select **Upload custom apps**.
  5. Choose **Provide link to manifest file** and paste the URL you copied from the Cloudflare One dashboard.
  6. Verify and complete the wizard.



## Cloudy summaries

When you review a message in the PhishNet add-in, the panel shows a "Reasons summary by Cloudy" box: an AI-generated explanation of the message assessment, starting with a verdict such as "We think this email is Clean because:".

The verdict reflects the message's stored Email security [disposition](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/). It is not an independent AI scan. Only the explanation is AI-generated, using fields from the stored assessment, such as the sender domain, sending organization and geography, links, attachments and QR codes, detected brands, authentication results (DMARC and SPF), and detection reasons. Cloudflare does not use customer data to generate summaries. For more information on how Cloudy handles data, refer to [Cloudy AI agent](https://developers.cloudflare.com/fundamentals/reference/cloudy-ai-agent/). The panel states that the summary "is not a guarantee of safety" and that the summarization may have inaccuracies.

For the feature announcement, refer to the [Email security changelog](https://developers.cloudflare.com/cloudflare-one/changelog/email-security/#2026-05-06).

### Phishing simulation campaigns

Phishing simulation products send legitimate, authenticated mail. Because these messages pass authentication checks such as DMARC and SPF and contain no detected malicious payload, Email security assesses them as clean. The summary then reports a Clean verdict, even though the message is designed to look like a phishing email. This is expected behavior and applies for the duration of a simulation campaign.

To prevent Email security from scanning simulation mail, configure an [allow policy](https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/allow-policies/) for your phishing simulation sender.

### Turn off Cloudy summaries

There is currently no dashboard or add-in setting to turn off Cloudy summaries.

[PreviousOverview](https://developers.cloudflare.com/cloudflare-one/email-security/settings/submission-settings/)[NextPhishNet for Google Workspace](https://developers.cloudflare.com/cloudflare-one/email-security/settings/submission-settings/phishnet-google-workspace/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/settings/submission-settings/phishnet-365.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
