---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/signed_authn/
title: Signed AuthN requests (SAML) \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:24.773512+00:00
---

# Signed AuthN requests (SAML) · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/signed_authn/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /Signed AuthN requests (SAML)



# Signed AuthN requests (SAML)

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up Signed AuthN requests

In a SAML request flow, Cloudflare Access functions as the service provider (SP) to the identity provider (IdP). Cloudflare Access sends a SAML request to your IdP. The signing certificate that you upload from your SAML provider verifies the response.

In some cases, administrators need to verify that the request from the SP is authentic. By validating both the requests from the SP and the responses from the IdP, teams can ensure that operations in the SAML relationship are signed in both directions.

Cloudflare Access supports this requirement in the form of Signed AuthN requests. When enabled, Access sends a signature embedded in an HTTP POST request that contains the AuthN details.

## Set up Signed AuthN requests

To set up Signed AuthN requests:

  1. In Cloudflare One, go to **Integrations** > **Identity providers**.
  2. Under **Your identity providers** , select **Add new identity provider**.
  3. Choose **SAML** on the next page.
  4. Complete the fields in the dialog, turn on **Sign SAML authentication request** , and save the identity provider.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Create a JSON file with the values that you obtained from your identity provider:

saml-idp.jsonjson
         
         {
         	"name": "Signed SAML example",
         	"type": "saml",
         	"config": {
         		"sso_target_url": "https://idp.example.com/sso/saml",
         		"issuer_url": "https://idp.example.com",
         		"idp_public_certs": [
         			"-----BEGIN CERTIFICATE-----\n<CERTIFICATE>\n-----END CERTIFICATE-----"
         		],
         		"sign_request": true
         	}
         }

     * `sign_request`: Set to `true` to turn on **Sign SAML authentication request**.
     * For the other fields, refer to [Generic SAML 2.0](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/).
  2. Add the identity provider with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
         
         cf zero-trust identity-providers create --body "$(cat saml-idp.json)"

  3. Note the `id` in the output. To turn on signing for an existing SAML identity provider, save the output of `cf zero-trust identity-providers get <IDP_ID>` to `idp.json`, set `config.sign_request` to `true`, and run `cf zero-trust identity-providers update <IDP_ID> --body "$(cat idp.json)"`.




Then configure your IdP to verify the signed requests:

  1. Go to this URL to find the certificate:
         
         https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/public-cert

Ensure that your IdP validation uses the most recent certificate. Cloudflare Access routinely rotates the public key as a security measure.

Cloudflare Access uses a certificate that includes the following 2 distinguished name fields:

     * **Issuer Distinguished Name** \- `CN=cloudflareaccess.com, C=US, ST=Texas, L=Austin, O=Cloudflare`
     * **Subject Distinguished Name** \- `CN=*.cloudflareaccess.com, C=US, ST=Texas, L=Austin, O=Cloudflare`

Most IdP configurations require 3 components to enforce AuthN signature verification:

     * **Certificate issuer[distinguished name (DN) ↗︎](https://knowledge.digicert.com/generalinformation/INFO1745.html)**
     * **Certificate subject distinguished name**
     * **Public certificate**
  2. Configure your IdP to verify SAML authentication request signatures using the public certificate from the previous step. The exact configuration depends on your IdP.




[PreviousPingOne (SAML)](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/pingone-saml/)[NextYandex](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/yandex/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/signed_authn.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
