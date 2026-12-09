---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/
title: Generic SAML 2.0 \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:26.943221+00:00
---

# Generic SAML 2.0 · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /Generic SAML 2.0



# Generic SAML 2.0

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create an application in your identity provider (Optional) Upload SAML metadata2\. Add a SAML identity provider to Cloudflare One3\. Test the connectionDiscover IdP signing certificates Metadata endpoint requirements Configure discovery through the API Rotate signing certificatesSynchronize users and groups Prerequisites 1\. Enable SCIM in Cloudflare One 2\. Configure SCIM in the IdP 3\. Verify SCIM provisioningOptional configurations Encrypt SAML assertions Sign SAML authentication request Require fresh authentication at the identity provider Email attribute name SAML headers and attributes

Cloudflare One integrates with any identity provider that supports SAML 2.0. If your identity provider is not listed in the integration list of login methods in Cloudflare One, it can be configured using SAML 2.0 (or OpenID if OIDC based). Generic SAML can also be used if you would like to pass additional SAML headers or claims for an IdP in the integration list.

## Prerequisites

Minimum requirements for identity providers:

  * The IdP must conform to SAML 2.0.
  * The IdP must provide a **Single sign-on URL** , an **Entity ID or Issuer URL** , and either a **Signing certificate** or an IdP metadata URL.
  * The IdP must include the signing public key in the SAML response.



## 1\. Create an application in your identity provider

Most identity providers allow users to create an **Application**. In this context, an application is a set of parameters that the identity provider will then pass on to Cloudflare to establish an integration.

The typical setup requirements are:

  1. Create a new integration in the identity provider with the type set as **SAML**.
  2. Set both the **Entity/Issuer ID** and the **Single sign-on URL** to: 
         
         https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/callback

You can find your team name in the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com) under **Zero Trust** > **Settings** > **Team name and domain** > **Team name**.

  3. Set the **Name ID/Email format** to `emailAddress`.
  4. (Optional) Set the signature policy to _Always Sign_.



### (Optional) Upload SAML metadata

If your identity provider supports metadata file configuration, you can use the default or identity provider specific metadata endpoint:

  * **Default:** `https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/saml-metadata`
  * **Identity provider specific:** `https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/<identity-provider-id>/saml-metadata`, where `<identity-provider-id>` is the `id` value obtained from [List Access identity providers](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/list/). Use this endpoint if your IdP requires a configuration not defined in the default metadata file.



To download the SAML metadata file, copy-paste the metadata endpoint into a web browser and save the page as an `.xml` file. Upload this XML file to the identity provider.

## 2\. Add a SAML identity provider to Cloudflare One

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Select **Add new identity provider** and select **SAML**.
  3. Choose a descriptive name for your identity provider.
  4. Enter the **Single Sign on URL** and **IdP Entity ID or Issuer URL** obtained from your identity provider.
  5. Under **Signing certificate source** , choose one of the following: 
     * **Enter signing certificates manually** : Enter the **Signing certificate** obtained from your identity provider.
     * **Fetch certificates from IdP metadata** : Enter the public HTTPS endpoint in **IdP metadata URL**. Refer to Discover IdP signing certificates for endpoint requirements and rotation behavior.
  6. (Optional) To enable SCIM, refer to Synchronize users and groups.
  7. (Optional) Under **Optional configurations** , configure additional SAML options.
  8. Select **Save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Create a JSON file with the values that you obtained from your identity provider:

saml-idp.jsonjson
         
         {
         	"name": "Generic SAML example",
         	"type": "saml",
         	"config": {
         		"sso_target_url": "https://idp.example.com/sso/saml",
         		"issuer_url": "https://idp.example.com",
         		"idp_public_certs": [
         			"-----BEGIN CERTIFICATE-----\n<CERTIFICATE>\n-----END CERTIFICATE-----"
         		],
         		"sign_request": false,
         		"email_attribute_name": "email",
         		"attributes": ["employeeID", "groups"]
         	}
         }

     * `sso_target_url`: The **Single Sign on URL** from your identity provider.
     * `issuer_url`: The **IdP Entity ID or Issuer URL** from your identity provider.
     * `idp_public_certs`: The **Signing certificate** from your identity provider, in PEM format with line breaks escaped as `\n`. To fetch certificates from IdP metadata instead, replace `idp_public_certs` with `"metadata_url": "<METADATA_URL>"`.
     * `sign_request`, `email_attribute_name`, `attributes`: (Optional) Refer to Optional configurations.
  2. Add the identity provider with [`cf zero-trust identity-providers create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-create):
         
         cf zero-trust identity-providers create --body "$(cat saml-idp.json)"

  3. Note the `id` in the output. To enable SCIM, refer to Synchronize users and groups.




  1. Add the following permission to your [`cloudflare_api_token` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/api_token):

     * `Access: Organizations, Identity Providers, and Groups Write`
  2. Configure the [`cloudflare_zero_trust_access_identity_provider` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/zero_trust_access_identity_provider) resource:
         
         resource "cloudflare_zero_trust_access_identity_provider" "generic_saml_example" {
         	account_id = var.cloudflare_account_id
         	name       = "Generic SAML example"
         	type       = "saml"
         	config 		 = {
         		sso_target_url = "https://example.com/1234/sso/saml"
         		issuer_url = "https://example.com/1234"
         		idp_public_certs = ["-----BEGIN CERTIFICATE-----\nXXXXX\n-----END CERTIFICATE-----"]
         		sign_request = false
         		email_attribute_name = "email"
         		attributes = ["employeeID", "groups"]
         	}
         }




Caution

If you enter signing certificates manually, set a reminder for their expiration dates. Replace each certificate in Cloudflare before it expires. To let Access retrieve replacement certificates from your IdP, use IdP signing certificate discovery.

## 3\. Test the connection

You can now [test the IdP integration](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/#test-idps-in-cloudflare-one). A success response should return the configured SAML attributes.

## Discover IdP signing certificates

Access can retrieve signing certificates from your IdP's SAML 2.0 metadata endpoint. This lets your IdP rotate signing certificates without a manual certificate update in Access. Existing manually configured certificates remain supported.

Note

The endpoint must return SAML metadata XML, not a JSON Web Key Set (JWKS). This feature retrieves your IdP's signing certificates. It does not rotate the Access certificates used to encrypt SAML assertions.

### Metadata endpoint requirements

Use a publicly reachable HTTPS endpoint that returns the metadata directly, without authentication or redirects. The URL must use a hostname, not an IP address or a single-label hostname. Embedded credentials and URL fragments are not supported.

The metadata must meet these requirements:

  * Return HTTP `200`.
  * Use a single SAML `EntityDescriptor` as the root element. Its `entityID` must exactly match the configured **IdP Entity ID or Issuer URL**. Aggregate `EntitiesDescriptor` documents are not supported.
  * Include X.509 certificates in a SAML 2.0 `IDPSSODescriptor`, under a `KeyDescriptor` with `use="signing"` or no `use` attribute.
  * Do not include a `DOCTYPE` or entity declaration.



### Configure discovery through the API

To configure discovery through the [Access identity provider API](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/create/), set `metadata_url` in the SAML configuration. For example:
    
    
    {
    	"name": "Example SAML IdP",
    	"type": "saml",
    	"config": {
    		"issuer_url": "https://idp.example.com",
    		"sso_target_url": "https://idp.example.com/sso",
    		"metadata_url": "https://idp.example.com/metadata.xml"
    	}
    }

Configure either `metadata_url` or manual certificates (`idp_public_certs` or the legacy `idp_public_cert`), not both. For an existing IdP, [retrieve its configuration](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/get/), preserve its other settings, and [update the IdP](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/update/) with the chosen certificate source.

### Rotate signing certificates

For a planned rotation, publish both the old and new certificates in the metadata before changing the signing key. Allow time for Access to retrieve the new certificate. Keep the old certificate available for in-flight SAML responses and rollback, then remove it when it is no longer needed.

Emergency certificate replacement

Removing a certificate from metadata does not immediately remove it from the Access cache. Re-saving an unchanged IdP configuration does not force a refresh. To stop using a compromised cached certificate, switch the IdP to manual certificates and configure only a trusted replacement certificate.

Changing signing certificates does not revoke existing Access sessions or application tokens. Revoke those separately when responding to a compromise.

## Synchronize users and groups

The generic SAML integration allows you to synchronize user groups and automatically deprovision users using [SCIM](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/scim/).

SCIM affects Access and Gateway policy evaluation differently.

Access evaluates a user's identity and group membership from the SAML assertion or OIDC token returned by the identity provider during authentication. SCIM provides readable group names in the Access policy builder, but Access does not use SCIM group membership to evaluate a login. If you turn on **Enable user deprovisioning** , removing a user from the SCIM application revokes their active Access sessions. You can also configure SCIM to revoke sessions after group membership changes. Access evaluates the updated identity provider data when the user authenticates again.

Gateway evaluates identity-based policies against the [User Registry identity](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/users/). SCIM updates this identity when users or group memberships change, without waiting for the user to authenticate again. Cloudflare One Client device profiles use the same synchronized identity.

### Prerequisites

Your identity provider must support SCIM version 2.0.

### 1\. Enable SCIM in Cloudflare One

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.

  2. Find the IdP integration and select **Edit**.

  3. Turn on **Enable SCIM**.

  4. (Optional) Configure the following settings:

     * **Enable user deprovisioning** : [Revoke a user's active session](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/#per-user) when they are removed from the SCIM application in IdP. This will invalidate all active Access sessions and prompt for reauthentication for any [Cloudflare One Client session policies](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/client-sessions/).
     * **Remove user seat on deprovision** : [Remove a user's seat](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/) from your Cloudflare One account when they are removed from the SCIM application in IdP.
     * **SCIM identity update behavior** : Choose what happens in Cloudflare One when the user's identity updates in IdP. 
       * _Automatic identity updates_ : Automatically update the [User Registry identity](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/users/) when IdP sends an updated identity or group membership through SCIM. This identity is used for Gateway policies and Cloudflare One Client [device profiles](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/device-profiles/); Access will read the user's updated identity when they reauthenticate.
       * _Group membership change reauthentication_ : [Revoke a user's active session](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/#per-user) when their group membership changes in IdP. This will invalidate all active Access sessions and prompt for reauthentication for any [Cloudflare One Client session policies](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/client-sessions/). Access will read the user's updated group membership when they reauthenticate.
       * _No action_ : Update the user's identity the next time they reauthenticate to Access or the Cloudflare One Client.
  5. Select **Regenerate Secret**. Copy the **SCIM Endpoint** and **SCIM Secret**. You will need to enter these values into IdP.

  6. Select **Save**.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission.

  1. Find the ID of the IdP integration:
         
         cf zero-trust identity-providers list

  2. Save the current configuration of the identity provider to a file:
         
         cf zero-trust identity-providers get <IDP_ID> > idp.json

  3. In `idp.json`, set the `scim_config` object. For example:

idp.jsonjson
         
         "scim_config": {
         	"enabled": true,
         	"user_deprovision": true,
         	"seat_deprovision": true,
         	"identity_update_behavior": "automatic"
         }

     * `user_deprovision`: Corresponds to **Enable user deprovisioning**.
     * `seat_deprovision`: Corresponds to **Remove user seat on deprovision**.
     * `identity_update_behavior`: Corresponds to **SCIM identity update behavior**. Use `automatic` (_Automatic identity updates_), `reauth` (_Group membership change reauthentication_), or `no_action` (_No action_).

Keep all other fields from the `get` output. You do not need to add the `client_secret`.

  4. Update the identity provider with [`cf zero-trust identity-providers update`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-update):
         
         cf zero-trust identity-providers update <IDP_ID> --body "$(cat idp.json)"

  5. In the output, copy the `scim_base_url` (**SCIM Endpoint**) and `secret` (**SCIM Secret**) values from `scim_config`. You will need to enter these values into IdP. The secret is only shown when SCIM is first turned on. To regenerate the secret later, use the dashboard.




The SCIM secret never expires, but you can manually regenerate the secret at any time.

### 2\. Configure SCIM in the IdP

Setup instructions vary depending on the identity provider. In your identity provider, you will either need to edit the original SSO application or create a new SCIM application. Refer to your identity provider's documentation for more details. For example instructions, refer to our [Okta](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/okta/#synchronize-users-and-groups) or [JumpCloud](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/jumpcloud-saml/#synchronize-users-and-groups) guides.

#### IdP groups

If you would like to build policies based on IdP groups:

  * Ensure that your IdP sends a `groups` field. The naming must match exactly (case insensitive). All other values will be sent as a SAML attribute.
  * If your IdP requires a new SCIM application, ensure that its groups match the groups in the [original SSO application](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#1-create-an-application-in-your-identity-provider). Matching the groups keeps the Gateway identity synchronized with the groups that the IdP returns when the user authenticates to Access.



### 3\. Verify SCIM provisioning

To check if user identities were updated in Cloudflare One, view your [SCIM provisioning logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/scim-logs/).

Note

New users must first [register the Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment/) or authenticate to an Access application before SCIM provisioning can begin.

## Optional configurations

SAML integrations support additional security and configuration options.

### Encrypt SAML assertions

SAML assertion encryption ensures that SAML assertions sent from your identity provider to Cloudflare Access are encrypted end-to-end.

Without encryption, SAML assertions are transmitted in plaintext after TLS termination, which means they could be visible to browser extensions or client-side malware. With encryption turned on, your IdP encrypts the assertion using a public certificate from Cloudflare, and only Access can decrypt it with the corresponding private key.

Note

SAML assertion encryption is separate from [signed AuthN requests](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/signed_authn/). Signing verifies the authenticity of SAML messages, while encryption adds an additional layer of security by protecting assertion contents. You can use both features together.

To turn on SAML assertion encryption:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Select your SAML identity provider and select **Edit**.
  3. Under **SAML encryption** , turn on the **Enable SAML encryption** toggle. Access will automatically generate an encryption certificate.
  4. Copy the displayed certificate (in PEM format) or the certificate set ID.
  5. In your identity provider, upload the Cloudflare encryption certificate and turn on assertion encryption. Refer to your IdP documentation for the exact configuration steps.
  6. Select **Save**.



  1. Find the ID of your SAML identity provider:
         
         cf zero-trust identity-providers list

  2. Generate the encryption certificate with [`cf zero-trust identity-providers saml-certificate create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-saml-certificate-create):
         
         cf zero-trust identity-providers saml-certificate create <IDP_ID>

The output includes the certificate set ID (`uid`) and the certificate in PEM format (`current_certificate.public_certificate`). If the identity provider already has an encryption certificate, the command returns the existing certificate.

  3. Save the current configuration of the identity provider to a file:
         
         cf zero-trust identity-providers get <IDP_ID> > idp.json

  4. In `idp.json`, set `config.enable_encryption` to `true` and `saml_certificate_set_id` to the `uid` from step 2.

  5. Turn on encryption with [`cf zero-trust identity-providers update`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-update):
         
         cf zero-trust identity-providers update <IDP_ID> --body "$(cat idp.json)"

`update` replaces the whole identity provider, so keep all other fields from the `get` output.

  6. In your identity provider, upload the Cloudflare encryption certificate and turn on assertion encryption. Refer to your IdP documentation for the exact configuration steps.




After you turn on encryption, Access will reject any unencrypted assertions from the configured IdP. If you turn off encryption, Access will reject any encrypted assertions until encryption is turned back on.

#### Supported encryption algorithms

Access supports the following encryption algorithms:

Algorithm type | Supported values  
---|---  
Content encryption | AES-128-CBC, AES-256-CBC, AES-128-GCM, AES-256-GCM  
Key transport | RSA-OAEP (XML Encryption 1.0 and 1.1), RSA-1.5  
  
Caution

RSA-1.5 is supported for compatibility but is considered insecure. Use RSA-OAEP when your identity provider supports it.

FedRAMP environments

FedRAMP High environments enforce stricter algorithm requirements. RSA-1.5 and RSA-OAEP 1.0 (`rsa-oaep-mgf1p`) are rejected. Use RSA-OAEP 1.1 with SHA-256 for key transport and AES-256-GCM or AES-256-CBC for content encryption.

#### Rotate encryption certificates

Encryption certificates are valid for one year. Thirty days before a certificate expires, Access automatically generates a replacement certificate. The expiring certificate remains valid until its expiration date, giving you time to upload the new certificate to your IdP.

To manually rotate a certificate:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Select your SAML identity provider and select **Edit**.
  3. Under **SAML encryption** , select **Rotate certificate**.
  4. Upload the new certificate to your identity provider.



  1. Get the certificate set ID of your SAML identity provider from the `saml_certificate_set_id` field:
         
         cf zero-trust identity-providers get <IDP_ID>

  2. Rotate the certificate with [`cf zero-trust access saml-encryption-certificates rotate`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-saml-encryption-certificates-rotate):
         
         cf zero-trust access saml-encryption-certificates rotate <CERTIFICATE_SET_ID>

  3. Get the new certificate from the `current_certificate.public_certificate` field:
         
         cf zero-trust access saml-encryption-certificates get <CERTIFICATE_SET_ID>

  4. Upload the new certificate to your identity provider.




Caution

If you rotate again before updating your IdP with the current certificate, the previous certificate will be immediately invalidated. This may break authentication for users whose IdP is still encrypting assertions with the old certificate.

### Sign SAML authentication request

This option signs the SAML authentication request that Access sends to your identity provider. Access signs the request with its private key. Your IdP verifies the signature with the corresponding public certificate. This setting does not control Access JWT signing. For setup instructions, refer to [Signed AuthN requests](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/signed_authn/).

### Require fresh authentication at the identity provider

You can ask your identity provider to reauthenticate the user for every SAML authentication request. This option applies whether the request is signed or unsigned.

This setting is available through the API. First, retrieve the identity provider's current configuration from the [Access identity provider endpoint](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/get/). Then, send the complete configuration to the [update identity provider endpoint](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/update/) with `force_authn` set to `true` in the `config` object. The default value is `false`.

When this option is turned on, Access sets `ForceAuthn` to `true` in each SAML authentication request. Access may also set `ForceAuthn` to `true` when a security check requires the user to reauthenticate, even if `force_authn` is `false`.

### Email attribute name

Many [Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) depend on a user's email address. Some identity providers have a different naming for the email address attribute (for example, `Email`, `e-mail`, `emailAddress`). This can typically be checked in the identity provider's SAML test option.

Example in Okta:

![Preview the SAML assertion from the Okta dashboard](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1818,height=1016,format=webp/_astro/saml-assertion.z-CnJcdz.png)![Determine the email attribute name from the SAML assertion](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2512,height=960,format=webp/_astro/saml-attributes.B1LfosVi.png)

### SAML headers and attributes

Cloudflare Access supports SAML (Security Assertion Markup Language) attributes and SAML headers for all SAML IdP integrations.

**SAML attributes** refer to specific data points or characteristics that the IdP shares about the authenticated user. These attributes often include details like email address, name, or role, and are passed along to the service provider upon successful authentication.

**SAML headers** are metadata in the SAML protocol communication which convey information about the sender, recipient, and the message itself. These headers can be leveraged to provide extra context or control over the communication.

#### SAML attributes

SAML attributes are added to the [Access JWT](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/authorization-cookie/). These attributes can then be consumed by self-hosted or SaaS applications connected to Access. Any SAML attribute configured in the SAML integration must also be sent from the IdP.

Example in Okta:

![Configure Okta to send SAML attributes](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1928,height=1292,format=webp/_astro/attribute-statements.CXJ3Jtln.png)

How to receive these SAML attributes in Cloudflare:

![Configure Cloudflare to receive SAML attributes](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1066,height=886,format=webp/_astro/attributes-cloudflare.Dpoa5y0H.png)

#### SAML headers

If an application specifically requires SAML attributes upon sign-in, then the attributes can be passed as headers. The **Attribute name** should be the value coming from your IdP (for example, `department`). You can assign any **Header name** to the attribute. The header name will appear in the response headers when Access makes the initial authorization request to `https://<your-team-name>.cloudflareaccess.com/cdn-cgi/access/callback`.

#### Multi-record SAML attributes

Cloudflare Access extends support for multi-record SAML attributes such as groups. These attributes are parsed out and can be individually referenced in policies. This feature enables granular access control and precise user authorization in applications.

Cloudflare Access does not currently support partial attribute value references.

[PreviousGeneric OIDC](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-oidc/)[NextIdP federation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/generic-saml.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
