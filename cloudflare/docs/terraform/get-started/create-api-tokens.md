---
url: https://developers.cloudflare.com/terraform/get-started/create-api-tokens/
title: Create API tokens \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.831219+00:00
---

# Create API tokens · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/get-started/create-api-tokens/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Get started
  4. /Create API tokens



# Create API tokens

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCreate API tokensUse environment variables for authenticationStore credentials safely

Terraform creates and changes resources in Cloudflare by calling the Cloudflare API on your behalf. To do this, it needs an API token with permissions for the resources you want it to manage.

## Create API tokens

Cloudflare has two types of API tokens:

  * [**User API tokens**](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) act on behalf of your user. Use one when you run Terraform yourself, for example from your computer.
  * [**Account API tokens**](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/#create-an-account-owned-token) belong to an account rather than to any individual user. Use them for automation, such as a CI pipeline. Not all products support account API tokens. Refer to the [compatibility matrix](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/#compatibility-matrix).



Create the token with the permissions Terraform needs, limited to the account and zones you want it to manage.

Do not use the Global API key

Cloudflare recommends against using your [Global API key](https://developers.cloudflare.com/fundamentals/api/get-started/keys/) with Terraform. The Global API key has full access to every resource your user can access, and you cannot limit it to specific accounts, zones, or permissions.

A few resources require the Global API key because API tokens do not support them yet. Terraform supports these resources, but Cloudflare recommends that you manage them in the dashboard until API tokens support them.

Keep the token in a password manager. Do not put it in a file in your repository.

## Use environment variables for authentication

The Cloudflare provider v5 reads authentication from environment variables automatically. Set your API token as an environment variable, then test it:
    
    
    export CLOUDFLARE_API_TOKEN="your-api-token-here"
    
    curl "https://api.cloudflare.com/client/v4/user/tokens/verify" \
    --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

A working token returns `"status": "active"`. The variable only lasts for the current terminal session.

This command only tests user API tokens. To test an account API token, refer to [Verify an Account API token](https://developers.cloudflare.com/fundamentals/api/get-started/account-owned-tokens/#verify-an-account-api-token).

If Terraform returns one of the following errors, check the variable and the token:

  * `Missing X-Auth-Email header` and `Missing X-Auth-Key header`: `CLOUDFLARE_API_TOKEN` is not set in the current terminal session.
  * `Invalid access token`: the value of `CLOUDFLARE_API_TOKEN` is not a valid token.
  * `Unauthorized to access requested resource` or `Authentication error`: the token does not have a permission that Terraform needs. If the token can read a resource but not edit it, `terraform plan` succeeds and the error appears when you run `terraform apply`.



## Store credentials safely

Do not store Cloudflare credentials as plaintext.

Locally, you can use a third-party tool like [cf-vault ↗︎](https://github.com/jacobbednarz/cf-vault/) to store your Cloudflare credentials.

For CI pipelines, use an internal or secret storage tool (such as [Vault ↗︎](https://www.hashicorp.com/products/vault/secrets-management)).

[PreviousInstall Terraform](https://developers.cloudflare.com/terraform/get-started/install-terraform/)[NextSet up the provider](https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/get-started/create-api-tokens.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
