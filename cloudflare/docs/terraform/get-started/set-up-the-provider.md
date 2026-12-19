---
url: https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/
title: Set up the provider \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.860148+00:00
---

# Set up the provider · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Get started
  4. /Set up the provider



# Set up the provider

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCustomize the provider

Terraform uses the Cloudflare provider to communicate with the Cloudflare API. To set it up, add the provider to your configuration and initialize Terraform.

Note

Terraform code snippets below refer to the v5 provider only.

If you are upgrading from v4, review the [migration guide ↗︎](https://github.com/cloudflare/terraform-provider-cloudflare/blob/main/docs/guides/version-5-upgrade.md) for breaking changes.

  1. Create a folder for your Terraform configuration and go to it:
         
         mkdir cf-config
         cd cf-config

  2. Create a file named `provider.tf` with the following content:
         
         terraform {
           required_providers {
             cloudflare = {
               source  = "cloudflare/cloudflare"
               version = "~> 5"
             }
           }
         }
         
         provider "cloudflare" {
           # API token will be read from CLOUDFLARE_API_TOKEN environment variable
         }

The provider reads the API token from the `CLOUDFLARE_API_TOKEN` environment variable that you set in [Create API tokens](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/).

  3. Initialize Terraform to download the Cloudflare provider:
         
         terraform init

When the command finishes, it prints `Terraform has been successfully initialized!`.




## Customize the provider

Typically, the only required parameters to the provider are those required to authenticate. However, you may want to customize the provider to your needs.

You can customize the Cloudflare Terraform provider using configuration parameters, specified either in your `.tf` configuration files or via environment variables. Using environment variables may make sense when running Terraform from a CI/CD system or when the change is temporary and does not need to be persisted in your configuration history.

For the list of optional settings, refer to the [Cloudflare provider documentation ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs).

[PreviousCreate API tokens](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/)[NextTerraform basics](https://developers.cloudflare.com/terraform/get-started/terraform-basics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/get-started/set-up-the-provider.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
