---
url: https://developers.cloudflare.com/cloudflare-one/email-security/setup/pre-delivery-deployment/partner-domain-tls/
title: Partner domain TLS \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:11.445361+00:00
---

# Partner domain TLS · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/setup/pre-delivery-deployment/partner-domain-tls/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)[Setup](https://developers.cloudflare.com/cloudflare-one/email-security/setup/)

  4. /Pre-delivery deployment
  5. /Partner domain TLS



# Partner domain TLS

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

To add additional TLS (Transport Layer Security) requirements for emails coming from certain domains, you can enforce higher levels of SSL/TLS inspection. If TLS is required, mail without TLS from the specified domain will be dropped.

Note

To enforce TLS across all emails, you will need to enforce TLS requirements when you are onboarding your domain. To only enforce TLS for specific emails, you can do so by going to **Settings** > **Partner domain TLS** > **Add a domain**.

To set up a partner domain:

  1. Log in to [Cloudflare One ↗︎](https://one.dash.cloudflare.com/) and select **Email security**.
  2. Select **Settings** > **Partner domain TLS** > **View**.
  3. Select **Add a domain**.
  4. Enter a valid domain name. You can also exclude subdomains by selecting **Add exclude**.
  5. (Optional) Add an optional note to describe your rule(s).
  6. Select **Save**.



To edit a partner domain, select the three dots > **Edit**.

To delete a partner domain, select the three dots > **Delete**.

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Email Security: Write** permission.

  1. Add the partner domain with [`cf email-security sending-domain-restrictions create`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-sending-domain-restrictions-create):
         
         cf email-security sending-domain-restrictions create \
           --domain "partner.example.com" \
           --exclude "legacy.partner.example.com" \
           --comments "Require TLS from partner"

     * `--domain`: The domain that must send mail over TLS.
     * `--exclude`: Subdomains to exclude from the TLS requirement. Required. To exclude no subdomains, pass `--exclude` without a value.
     * `--comments`: (Optional) A note that describes the rule.
  2. Note the `id` in the output. You need it to edit or delete the partner domain.




To edit a partner domain, run [`cf email-security sending-domain-restrictions edit`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-sending-domain-restrictions-edit) with the options you want to change. To delete a partner domain, run [`cf email-security sending-domain-restrictions delete`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-sending-domain-restrictions-delete). To find the ID, run `cf email-security sending-domain-restrictions list`.

[PreviousEgress IPs](https://developers.cloudflare.com/cloudflare-one/email-security/setup/pre-delivery-deployment/egress-ips/)[NextManage domains](https://developers.cloudflare.com/cloudflare-one/email-security/setup/manage-domains/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/setup/pre-delivery-deployment/partner-domain-tls.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
