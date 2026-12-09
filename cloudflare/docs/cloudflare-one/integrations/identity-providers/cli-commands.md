---
url: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/
title: Identity provider CLI commands \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:27.762128+00:00
---

# Identity provider CLI commands · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Integrations

  4. /[Identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/)
  5. /Identity provider CLI commands



# Identity provider CLI commands

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overviewzero-trust identity-providerszero-trust identity-providers scimzero-trust identity-providers federation-grantszero-trust identity-providers saml-certificate

Use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) to manage identity providers (IdPs). To get started, install `cf` and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Organizations, Identity Providers, and Groups Read** permission (or **Access: Organizations, Identity Providers, and Groups Write** to make changes).

Note

`cf zero-trust identity-providers` commands operate on remote Cloudflare resources only (`--local` is not supported).

  * `create` and `update` only accept `--body`. Pass the identity provider as inline JSON. If it is stored in `idp.json`, use `--body "$(cat idp.json)"`. The JSON uses the same `name`, `type`, `config`, and `scim_config` fields as the [Identity Providers API](https://developers.cloudflare.com/api/resources/zero_trust/subresources/identity_providers/methods/create/). `config` fields depend on `type`. For the fields of each IdP, refer to the IdP-specific pages, for example [Generic OIDC](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-oidc/) or [Okta](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/okta/).
  * `update` replaces the whole identity provider. If you omit a `config` field, it is removed. To change a setting, save the output of `get` to a file, edit it, and pass the file to `update`. `get` does not return secrets such as `client_secret`. Access keeps the stored secret if you omit it. If you change where Access sends the secret, for example the `token_url` of an OIDC IdP, you must pass the secret again.
  * When you turn on SCIM with `update`, the output includes the SCIM `secret`. Copy it immediately. `get` does not return it again.
  * `create` and `update` do not test the connection to your IdP. To test an IdP, use the dashboard.
  * Pass `-f` (`--force`) to `delete` commands to skip the confirmation prompt in scripts, CI, or coding agents. You cannot delete an IdP that has an [IdP federation grant](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/). Delete the grant first.



## `zero-trust identity-providers`

Add, inspect, update, and delete the [identity providers](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/) that users can sign in with.

### `zero-trust identity-providers list`

Lists all configured identity providers.
    
    
    cf zero-trust identity-providers list [options]

  * `--scim-enabled``string`

Indicates to Access to only retrieve identity providers that have the System for Cross-Domain Identity Management (SCIM) enabled.

  * `--page``number`

Page number of results.

  * `--per-page``number`

Number of results per page.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers get`

Fetches a configured identity provider.
    
    
    cf zero-trust identity-providers get <identity-provider-id>

  * `<IDENTITY-PROVIDER-ID>``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers create`

Adds a new identity provider to Access.
    
    
    cf zero-trust identity-providers create

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust identity-providers update`

Updates a configured identity provider.
    
    
    cf zero-trust identity-providers update <identity-provider-id>

  * `<IDENTITY-PROVIDER-ID>``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust identity-providers delete`

Deletes an identity provider from Access.
    
    
    cf zero-trust identity-providers delete <identity-provider-id>

  * `<IDENTITY-PROVIDER-ID>``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `zero-trust identity-providers scim`

List, inspect, and delete the [SCIM-provisioned users and groups](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/scim-population-viewer/) of an IdP. Deleting a SCIM resource removes it from the IdP's SCIM population in Cloudflare. It does not delete the user or group in your IdP.

### `zero-trust identity-providers scim groups delete`

Deletes a SCIM Group resource from the identity provider's SCIM population.
    
    
    cf zero-trust identity-providers scim groups delete <group-id> [options]

  * `<GROUP-ID>``string` required

Identifier.

  * `--identity-provider-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `zero-trust identity-providers scim groups get`

Returns a SCIM Group resource, including its direct members, synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).
    
    
    cf zero-trust identity-providers scim groups get <group-id> [options]

  * `<GROUP-ID>``string` required

Identifier.

  * `--identity-provider-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers scim groups list`

Lists SCIM Group resources synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).
    
    
    cf zero-trust identity-providers scim groups list [options]

  * `--identity-provider-id``string` required

UUID.

  * `--cf-resource-id``string`

The unique Cloudflare-generated Id of the SCIM Group resource; also known as the "Id". Pass once for a single lookup (`?cf_resource_id=A`) or repeat the parameter (`?cf_resource_id=A&cf_resource_id=B`) to look up multiple groups in one request, up to 50 values. Mutually exclusive with `idp_resource_id`, `name`, `search_contains`, and `search_starts_with`.

  * `--idp-resource-id``string`

The IdP-generated Id of the SCIM Group resource; also known as the "external Id". Pass once for a single lookup (`?idp_resource_id=A`) or repeat the parameter (`?idp_resource_id=A&idp_resource_id=B`) to look up multiple groups in one request, up to 50 values. Mutually exclusive with `cf_resource_id`, `name`, `search_contains`, and `search_starts_with`.

  * `--name``string`

The display name of the SCIM Group resource.

  * `--page``number`

Page number of results.

  * `--per-page``number`

Number of results per page.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers scim users delete`

Deletes a SCIM User resource from the identity provider's SCIM population.
    
    
    cf zero-trust identity-providers scim users delete <user-id> [options]

  * `<USER-ID>``string` required

Identifier.

  * `--identity-provider-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `zero-trust identity-providers scim users get`

Returns a SCIM User resource synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).
    
    
    cf zero-trust identity-providers scim users get <user-id> [options]

  * `<USER-ID>``string` required

Identifier.

  * `--identity-provider-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers scim users list`

Lists SCIM User resources synced to Cloudflare via the System for Cross-domain Identity Management (SCIM).
    
    
    cf zero-trust identity-providers scim users list [options]

  * `--identity-provider-id``string` required

UUID.

  * `--cf-resource-id``string`

The unique Cloudflare-generated Id of the SCIM User resource; also known as the "Id". Pass once for a single lookup (`?cf_resource_id=A`) or repeat the parameter (`?cf_resource_id=A&cf_resource_id=B`) to look up multiple users in one request, up to 50 values. Mutually exclusive with `idp_resource_id`, `username`, `email`, `name`, `search_contains`, and `search_starts_with`.

  * `--idp-resource-id``string`

The IdP-generated Id of the SCIM User resource; also known as the "external Id". Pass once for a single lookup (`?idp_resource_id=A`) or repeat the parameter (`?idp_resource_id=A&idp_resource_id=B`) to look up multiple users in one request, up to 50 values. Mutually exclusive with `cf_resource_id`, `username`, `email`, `name`, `search_contains`, and `search_starts_with`.

  * `--username``string`

The username of the SCIM User resource.

  * `--email``string`

The email address of the SCIM User resource.

  * `--name``string`

The name of the SCIM User resource.

  * `--page``number`

Page number of results.

  * `--per-page``number`

Number of results per page.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `zero-trust identity-providers federation-grants`

Create and manage [IdP federation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/) grants, which permit an IdP to be shared with other accounts in your Cloudflare Organization.

### `zero-trust identity-providers federation-grants create`

Creates an IdP federation grant for the specified identity provider, making it available for federation to other accounts in the same Cloudflare organization. The account must belong to a Cloudflare organization. One-time pin and Cloudflare-managed identity providers cannot be federated. An account can federate at most five identity providers at a time.
    
    
    cf zero-trust identity-providers federation-grants create [options]

  * `--idp-id``string` required

UID of the identity provider to federate. Must be an existing identity provider in this account. One-time pin and Cloudflare-managed identity providers cannot be federated.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust identity-providers federation-grants delete`

Deletes an IdP federation grant. The identity provider remains in the account, but it is no longer available for federation to other accounts.
    
    
    cf zero-trust identity-providers federation-grants delete <grant-id>

  * `<GRANT-ID>``string` required

UID of the IdP federation grant.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `zero-trust identity-providers federation-grants get`

Retrieves a single IdP federation grant by its UID.
    
    
    cf zero-trust identity-providers federation-grants get <grant-id>

  * `<GRANT-ID>``string` required

UID of the IdP federation grant.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust identity-providers federation-grants list`

Lists the IdP federation grants owned by the account.
    
    
    cf zero-trust identity-providers federation-grants list

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `zero-trust identity-providers saml-certificate`

Create the certificate that a SAML IdP uses to [encrypt SAML assertions](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#encrypt-saml-assertions). To rotate the certificate, use [`cf zero-trust access saml-encryption-certificates rotate`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-saml-encryption-certificates-rotate).

### `zero-trust identity-providers saml-certificate create`

Creates a new SAML encryption certificate set and assigns it to the specified SAML Identity Provider. This endpoint is idempotent - if the IdP already has a certificate set assigned, the existing certificate set is returned with a 200 status. **Workflow for enabling SAML encryption:** 1\. Call this endpoint to create and assign a certificate set to the IdP 2. Update the IdP configuration (PUT `/identity_providers/{id}`) with: - `config.enable_encryption: true` \- `saml_certificate_set_id: <uid from step 1>` 3\. Configure the certificate's public key in your external SAML Identity Provider
    
    
    cf zero-trust identity-providers saml-certificate create <identity-provider-id>

  * `<IDENTITY-PROVIDER-ID>``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




[PreviousIdP federation](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/idp-federation/)[NextActive Directory (SAML)](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/adfs/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/integrations/identity-providers/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
