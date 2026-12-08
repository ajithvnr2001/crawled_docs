---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/
title: Identity providers \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:19.301773+00:00
---

# Identity providers · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /Integrations
  4. /Identity providers



# Identity providers

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up IdPs in Cloudflare OneTest IdPs in Cloudflare One Your provider is connected Your provider is not connectedUse The API

Cloudflare One integrates with your organization's identity provider to apply Cloudflare One and Secure Web Gateway policies. If you work with partners, contractors, or other organizations, you can integrate multiple identity providers simultaneously.

When you create a new Zero Trust organization, Cloudflare automatically configures the [Cloudflare identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/) as your default login method. Your users can authenticate with their existing Cloudflare account credentials without any additional setup, and you can add more identity providers at any time.

With [passkeys](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/), users can sign in to Access without an independent IDP or one-time PIN. Configure passkeys as a login method to let users enroll their own passkeys.

You can also send a [one-time PIN (OTP)](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/) to approved email addresses without a third-party identity provider. First add the OTP login method and allow it for your application, then create an [Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) for the permitted users. You can offer OTP alongside other identity providers so users can choose an allowed authentication method.

Adding an identity provider as a login method requires configuration both in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) under **Zero Trust** > **Integrations** > **Identity providers** and with the identity provider itself. Consult our IdP-specific documentation to learn more about what you need to set up.

Note

Cloudflare One supports social identity providers that do not require administrator accounts, open source providers, and corporate providers. Cloudflare also supports using signed AuthN requests with SAML providers.

## Set up IdPs in Cloudflare One

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.

  2. In the **Your identity providers** card, select **Add new identity provider**.

  3. Select the identity provider you want to add.

If you do not see your identity provider listed, these providers can typically still be enabled. If they support OIDC or OAuth, select the [generic OIDC](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-oidc/) option. If they support SAML, select the [generic SAML](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/) option. Cloudflare supports all SAML and OIDC providers and can integrate with the majority of OAuth providers. If your provider supports both SAML and OIDC, we recommend OIDC for ease of configuration.

  4. Fill in the necessary fields to set up your identity provider.

Each identity provider will have different required fields for you to fill in. Step-by-step instructions are shown in the dashboard side panel. Alternatively, refer to the [IdP-specific documentation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/).

  5. Once you have filled in the necessary fields, select **Save**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Create a JSON file with the identity provider's `name`, `type`, and `config`. Each identity provider type has different required `config` fields, which you obtain from your identity provider. For example, to add a Microsoft Entra ID integration:

idp.jsonjson
         
         {
         	"name": "Entra ID example",
         	"type": "azureAD",
         	"config": {
         		"client_id": "<CLIENT_ID>",
         		"client_secret": "<CLIENT_SECRET>",
         		"directory_id": "<DIRECTORY_ID>",
         		"support_groups": true
         	}
         }

For the `type` and `config` fields of each identity provider, refer to the [IdP-specific documentation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/).

  2. Add the identity provider with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
         
         cf zero-trust identity-providers create --body @idp.json
         rm idp.json

  3. Note the `id` in the output. You need it to update the identity provider or to allow it in an Access application.




  1. Add the following permission to your [`cloudflare_api_token` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/api_token):

     * `Access: Organizations, Identity Providers, and Groups Write`
  2. Add an identity provider to Cloudflare One using the [`cloudflare_zero_trust_access_identity_provider` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/zero_trust_access_identity_provider) resource. For example, to add a Microsoft Entra ID integration:
         
         resource "cloudflare_zero_trust_access_identity_provider" "microsoft_entra_id" {
         	account_id = var.cloudflare_account_id
         	name       = "Entra ID example"
         	type       = "azureAD"
         	config 		 = {
         		client_id                  = var.entra_id_client_id
         		client_secret              = var.entra_id_client_secret
         		directory_id               = var.entra_id_directory_id
         		support_groups             = true
         		}
         }

Each identity provider integration has different required attributes. You will need to obtain these attribute values from your identity provider. For more information, refer to the [IdP-specific documentation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/).

If you do not see your identity provider listed, these providers can typically still be enabled. If they support OIDC or OAuth, use the [generic OIDC](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-oidc/) option. If they support SAML, use the [generic SAML](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/) option. Cloudflare supports all SAML and OIDC providers and can integrate with the majority of OAuth providers. If your provider supports both SAML and OIDC, we recommend OIDC for ease of configuration.




Your IdP will now be listed in the **Login methods** card.

## Test IdPs in Cloudflare One

To test if an IdP is correctly configured:

  1. Go to **Integrations** > **Identity providers**.
  2. Select **Test** next to the IdP you would like to test. This will attempt to connect to the IdP to verify if a valid connection is established.



### Your provider is connected

If your provider is connected, another window will open in your browser, with this message:

!["Your connection works!" message displayed for a successful IdP test](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1724,height=1020,format=webp/_astro/connected-idp.Dc_ZasM0.png)

### Your provider is not connected

If your provider is not connected, another window will open in your browser. Along with an error message, you will receive a detailed explanation of why the test has failed.

## Use The API

We recommend that you use our dashboard to configure your identity providers. However, if you would like to use the [Cloudflare API ↗︎](https://api.cloudflare.com/), each of the identity provider topics covered here include an example API configuration snippet as well.

You can also add and configure identity providers with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/). To manage identity providers from a terminal, a script, or a coding agent, refer to [Identity provider CLI commands](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/).

[PreviousZoom](https://developers.cloudflare.com/cloudflare-one/integrations/cloud-and-saas/zoom/)[NextCloudflare as identity provider](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cloudflare/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
