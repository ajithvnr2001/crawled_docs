---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/centrify-saml/
title: Centrify (SAML) \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:28.322242+00:00
---

# Centrify (SAML) · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/centrify-saml/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /Centrify (SAML)



# Centrify (SAML)

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up Centrify as a SAML provider1\. Create an application in Centrify 2\. Add Centrify to Cloudflare OneDownload SP metadata (optional)Example API configuration

Use Centrify as a SAML identity provider for Cloudflare Access.

## Set up Centrify as a SAML provider

## 1\. Create an application in Centrify

  1. Log in to your **Centrify** admin portal and select **Apps**.

  2. Select **Add Web Apps**.

  3. Select the **Custom** tab.

  4. Next to the **SAML** icon, select **Add**.

![Centrify Settings Add Application details page with template text](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1496,height=1508,format=webp/_astro/saml-centrify-3.CEH90Xdy.png)
  5. Enter the required information for your application.

  6. Select **Save**.

  7. Select **Settings** in the left pane.

  8. In the middle menu pane, select **Trust**.

  9. Choose the **Manual Configuration** option.

  10. In the **SP Entity ID** and **Assertion Consumer Service (ACS) URL fields** , enter the following URL:
         
         https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/callback

You can find your team name in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com) under **Zero Trust** > **Settings** > **Team name and domain** > **Team name**.

  11. Select **Save**.

  12. In the middle menu pane, select **User Access**.

  13. Select **Add**. The **Select Role** dialog displays.

  14. Complete your roles access assignments. The Role rules display on the **User Access** card.

  15. In the **User Access** card's middle menu pane, select **SAML Response**.

  16. Select **Active** > **Add** to create a new **Attribute Name** , **Email**.

![Centrify SAML Response card with Settings Email Attribute selected](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1999,height=1388,format=webp/_astro/saml-centrify-9.BpHIxUlM.png)
  17. Enter the user email addresses in the **Attribute Value** field.

  18. Select **Save**.

  19. Select **Settings** again from the left menu pane, and **Trust**.

  20. Select the **Manual Configuration** option.




### 2\. Add Centrify to Cloudflare One

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Under **Your identity providers** , select **Add new identity provider**.
  3. Select **SAML**.
  4. Copy and paste the corresponding information from Centrify into the fields.
  5. (Optional) To enable SCIM, refer to [Synchronize users and groups](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#synchronize-users-and-groups).
  6. (Optional) Under **Optional configurations** , configure [additional SAML options](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#optional-configurations).
  7. Select **Save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Create a JSON file with the values that you obtained from Centrify:

centrify-saml-idp.jsonjson
         
         {
         	"name": "Centrify SAML",
         	"type": "saml",
         	"config": {
         		"sso_target_url": "https://<TENANT_ID>.my.centrify.com/applogin/appKey/<APP_KEY>/customerId/<TENANT_ID>",
         		"issuer_url": "https://<TENANT_ID>.my.centrify.com/<APP_KEY>",
         		"idp_public_certs": [
         			"-----BEGIN CERTIFICATE-----\n<CERTIFICATE>\n-----END CERTIFICATE-----"
         		]
         	}
         }

     * `sso_target_url`: The single sign-on URL from Centrify.
     * `issuer_url`: The IdP entity ID or issuer URL from Centrify.
     * `idp_public_certs`: The signing certificate from Centrify, in PEM format with line breaks escaped as `\n`.
     * (Optional) To configure [additional SAML options](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#optional-configurations), add fields such as `sign_request`, `email_attribute_name`, `attributes`, and `header_attributes` to `config`.
  2. Add the identity provider with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
         
         cf zero-trust identity-providers create --body "$(cat centrify-saml-idp.json)"

  3. Note the `id` in the output. To enable SCIM, refer to [Synchronize users and groups](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#synchronize-users-and-groups).




To test that your connection is working, go to **Integrations** > **Identity providers** and select **Test** next to the identity provider you want to test.

## Download SP metadata (optional)

Some IdPs allow administrators to upload metadata files from their SP (service provider).

To get your Cloudflare metadata file:

  1. Download your unique SAML metadata file at the following URL:
         
         https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/saml-metadata

  2. Save the file in XML format.

  3. Upload the XML document to your **Centrify** account.




## Example API configuration
    
    
    {
    	"config": {
    		"issuer_url": "https://abc123.my.centrify.com/baaa2117-0ec0-4d76-84cc-abccb551a123",
    		"sso_target_url": "https://abc123.my.centrify.com/applogin/appKey/baaa2117-0ec0-4d76-84cc-abccb551a123/customerId/abc123",
    		"attributes": ["email"],
    		"email_attribute_name": "",
    		"sign_request": false,
    		"idp_public_cert": "MIIDpDCCAoygAwIBAgIGAV2ka+55MA0GCSqGSIb3DQEBCwUAMIGSMQswCQYDVQQGEwJVUzETMBEG\nA1UEC.....GF/Q2/MHadws97cZg\nuTnQyuOqPuHbnN83d/2l1NSYKCbHt24o"
    	},
    	"type": "saml",
    	"name": "centrify saml example"
    }

[PreviousCentrify](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/centrify/)[NextCitrix ADC (SAML)](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/citrixadc-saml/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/centrify-saml.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
