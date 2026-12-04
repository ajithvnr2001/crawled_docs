---
url: https://developers.cloudflare.com/waf/payload-logging/configuration/dashboard/
title: Configure payload logging in the dashboard \u00b7 Cloudflare Web Application Firewall (WAF) docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:42.998443+00:00
---

# Configure payload logging in the dashboard · Cloudflare Web Application Firewall (WAF) docs

> Source: https://developers.cloudflare.com/waf/payload-logging/configuration/dashboard/

  1. [Home](https://developers.cloudflare.com/)
  2. /[WAF](https://developers.cloudflare.com/waf/)
  3. /…

[Payload logging](https://developers.cloudflare.com/waf/payload-logging/)

  4. /[Configuration](https://developers.cloudflare.com/waf/payload-logging/configuration/)
  5. /Dashboard



# Configure payload logging in the dashboard

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConfigure the account defaultConfigure a zone overrideReplace or delete a key

Configure an account default to capture supported payloads across your account. Add a zone override only when a zone needs a different key.

Only users with the [Super Administrator role](https://developers.cloudflare.com/fundamentals/manage-members/roles/) can edit payload logging in the dashboard.

## Configure the account default

  1. In the Cloudflare dashboard, go to **Payload logging**.

[ Go to **Payload logging** ↗ ](https://dash.cloudflare.com/?to=/:account/settings/configurations/payload-logging)
  2. In **Account default** , select **Configure key**.

  3. Enter an existing public key or select **Generate key pair**.

The public key must be a base64-encoded X25519 key that decodes to 32 bytes.

  4. If you generated a key pair, copy the private key and store it safely. Then, select **I have stored my private key securely**.

  5. Select **Save**.




The account key encrypts future payload logs for every zone without an override.

## Configure a zone override

  1. In the Cloudflare dashboard, go to **Payload logging**.

[ Go to **Payload logging** ↗ ](https://dash.cloudflare.com/?to=/:account/settings/configurations/payload-logging)
  2. In **Zone overrides** , select a zone.

  3. Select **Configure key**.

  4. Enter an existing public key or select **Generate key pair**.

  5. If you generated a key pair, copy the private key and store it safely. Then, select **I have stored my private key securely**.

  6. Select **Save**.




The zone key encrypts future payload logs for that zone instead of the account default.

## Replace or delete a key

Use the actions next to a configured public key to replace or delete it. If you delete a zone override, the zone uses the account default, if configured.

Deleting an account or zone key does not delete [legacy managed ruleset keys](https://developers.cloudflare.com/waf/payload-logging/configuration/managed-rules/).

[PreviousOverview](https://developers.cloudflare.com/waf/payload-logging/configuration/)[NextAPI](https://developers.cloudflare.com/waf/payload-logging/configuration/api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/waf/payload-logging/configuration/dashboard.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
