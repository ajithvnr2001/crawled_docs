---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/
title: IdP federation \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:17.002042+00:00
---

# IdP federation · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /IdP federation



# IdP federation

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow it worksPrerequisitesShare an IdPStop Sharing an IdPLimitations

IdP federation allows organizations with multiple Cloudflare accounts to use a single identity provider (IdP) configuration across accounts. Instead of configuring the same IdP (for example, Okta or Entra ID) separately in every account, you configure it once in a source account and share it with the other accounts in your organization.

Each recipient account gets a read-only IdP connection that routes authentication back to the source account through a bridge — a hidden application in the source account that brokers the cross-account login. End users sign in with their existing IdP credentials, and each account's Access policies evaluate the resulting identity just like any other IdP login.

## How it works

Setting up IdP federation is a two-step process:

  1. **Create a federation grant.** A grant permits an IdP to be shared across accounts. Creating a grant also provisions a hidden bridge application in the source account.
  2. **Share the grant.** Distribute the grant to specific accounts or to your entire organization. Each recipient account is automatically provisioned with a read-only IdP connection that points to the bridge.



When a user in a recipient account authenticates, the request is routed through the bridge to the source IdP. The source IdP handles authentication, and the resulting identity claims are passed back to the recipient account's Access policies.

## Prerequisites

  * You must have permission to edit the source IdP in the source account.
  * You must be a member of a [Cloudflare Organization](https://developers.cloudflare.com/fundamentals/organizations/).
  * The source account must belong to a Cloudflare Organization.



## Share an IdP

The dashboard combines grant creation and sharing into a single flow. If a federation grant already exists for the IdP, it will be reused; otherwise, one is created automatically.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Find the IdP you want to share and select the three dots menu.
  3. Select **Share**.
  4. Select the recipient accounts you want to share the IdP with.
  5. Review the sharing configuration and select **Confirm**.



The IdP is shared to the selected accounts automatically. Each recipient account receives a read-only IdP connection that points to the bridge in the source account.

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Write** permission. Sharing the grant also requires permission to create resource shares in your Cloudflare Organization.

  1. Find the ID of the IdP you want to share:
         
         cf zero-trust identity-providers list

  2. Create a federation grant with [`cf zero-trust identity-providers federation-grants create`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-federation-grants-create):
         
         cf zero-trust identity-providers federation-grants create --idp-id <IDP_ID>

Note the grant `id` in the output. To list the federation grants in your account, run `cf zero-trust identity-providers federation-grants list`.

  3. Share the grant with `cf resource-sharing create`. To share the grant with one or more specific accounts, add one `recipient_account_id` entry per account to `--recipients`:
         
         cf resource-sharing create \
           --name "Identity provider: OpenID Connect" \
           --recipients '[{"recipient_account_id": "<RECIPIENT_ACCOUNT_ID>"}]' \
           --resources '[{"resource_account_id": "<SOURCE_ACCOUNT_ID>", "resource_id": "<GRANT_ID>", "resource_type": "idp-federation-grant", "meta": {}}]'

To share the grant with every account in your Organization, pass `--recipients '[{"organization_id": "<ORGANIZATION_ID>"}]'` instead.




Each recipient account is automatically provisioned with a read-only IdP connection that points to the bridge.

Sharing an IdP via the API is a two-step process: create a federation grant, then share it with specific accounts or your entire organization.

#### 1\. Create a federation grant
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"idp_id": "<IDP_UUID>"
    	}'

The response includes the grant `id`, which you will use in the next step. To list all federation grants in your account:
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

#### 2\. Share the grant

You can share the grant with specific accounts or with your entire Cloudflare Organization. In the `recipients` array, target each recipient with one of the following fields:

  * `recipient_account_id`: Shares the IdP with a single account. Repeat the field for each account you want to add.
  * `organization_id`: Shares the IdP with every account in your Cloudflare Organization.



Specify only one of these fields per recipient. If you provide neither, the grant is shared with your entire Organization by default.

To share the grant with one or more specific accounts:
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Identity provider: OpenID Connect",
    		"recipients": [
    				{
    						"recipient_account_id": "<RECIPIENT_ACCOUNT_ID>"
    				}
    		],
    		"resources": [
    				{
    						"resource_account_id": "<SOURCE_ACCOUNT_ID>",
    						"resource_id": "<GRANT_ID>",
    						"resource_type": "idp-federation-grant",
    						"meta": {}
    				}
    		]
    	}'

To share the grant with every account in your Organization, replace the `recipients` array with your Organization ID:
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Identity provider: OpenID Connect",
    		"recipients": [
    				{
    						"organization_id": "<ORGANIZATION_ID>"
    				}
    		],
    		"resources": [
    				{
    						"resource_account_id": "<SOURCE_ACCOUNT_ID>",
    						"resource_id": "<GRANT_ID>",
    						"resource_type": "idp-federation-grant",
    						"meta": {}
    				}
    		]
    	}'

Each recipient account is automatically provisioned with a read-only IdP connection that points to the bridge. When you share with an Organization, every account in the Organization receives the connection.

## Stop Sharing an IdP

To stop sharing an IdP, delete the federation grant, as well as the share.

Caution

Deleting the federation grant immediately removes the IdP connection from all recipient accounts. Any Access policies in those accounts that reference the federated IdP will no longer match, which may lock users out. Verify that recipient accounts have alternative authentication methods before you stop sharing.

The dashboard handles both grant and share deletion in a single flow.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Integrations** > **Identity providers**.
  2. Find the shared IdP and select the three dots menu.
  3. Select **Unshare**.
  4. Confirm the action.



  1. Delete the federation grant with [`cf zero-trust identity-providers federation-grants delete`](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/#cf-zero-trust-identity-providers-federation-grants-delete). Deleting the grant stops the sharing and removes the read-only IdP from recipient accounts.
         
         cf zero-trust identity-providers federation-grants delete <GRANT_ID>

To find the grant ID, run `cf zero-trust identity-providers federation-grants list`.

  2. (Optional) Find and delete the share record:
         
         cf resource-sharing list --kind sent --resource-types idp-federation-grant
         cf resource-sharing delete <SHARE_ID>




Both `delete` commands ask you to confirm. Add `-f` to skip the prompt.

Unfederating an IdP via the API is a two-step process. Deleting the grant stops the sharing and removes the read-only IdP from recipient accounts. You can optionally clean up the share record afterward.

#### 1\. Delete the federation grant
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/idp_federation_grants/$GRANT_ID" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

#### 2\. (Optional) Delete the share
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

## Limitations

  * An account can federate at most one IdP as a source.
  * A source IdP cannot be deleted while it has a federation grant associated with it. Delete the grant first.



[PreviousGeneric SAML 2.0](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/)[NextIdentity provider CLI commands](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/idp-federation.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
