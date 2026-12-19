---
url: https://developers.cloudflare.com/terraform/get-started/terraform-basics/
title: Terraform basics \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.982395+00:00
---

# Terraform basics · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/get-started/terraform-basics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Get started
  4. /Terraform basics



# Terraform basics

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConceptsCommandsNext steps

With Terraform, you describe your Cloudflare configuration in files, and Terraform makes the changes in Cloudflare for you. This page explains the concepts and commands used in the rest of this documentation.

## Concepts

  * **Providers** are the modules that Terraform uses to communicate with APIs such as Cloudflare's. For more information, refer to the [Cloudflare provider ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs).
  * **Configuration files** (ending in `.tf`) define the resources for Terraform to manage, such as a DNS record or a ruleset. For more information, refer to the [Terraform language documentation ↗︎](https://developer.hashicorp.com/terraform/language).
  * **The state file** maps the resource names defined in your configuration files to the resources that exist in Cloudflare. By default, Terraform uses the `terraform.tfstate` file in your directory, but this can also be a [remote location ↗︎](https://developer.hashicorp.com/terraform/language/state/remote). For more information, refer to [State ↗︎](https://developer.hashicorp.com/terraform/language/state).



Terraform can only manage configuration it created or was explicitly told about. To manage configuration you created in the Cloudflare dashboard or with the API, refer to [Bring existing configuration into Terraform](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/).

When you apply your configuration, Terraform changes Cloudflare to match your files. Manage each resource only in Terraform. For more information, refer to [Best practices](https://developers.cloudflare.com/terraform/best-practices/).

## Commands

Command | Description  
---|---  
`terraform init` | Downloads the providers that your configuration uses.  
`terraform plan` | Shows the changes Terraform would make, without making them.  
`terraform apply` | Shows the same changes and makes them after you confirm.  
`terraform show` | Shows the resources in the state file.  
  
For more information, refer to the [Terraform documentation ↗︎](https://developer.hashicorp.com/terraform/docs).

## Next steps

To start managing your Cloudflare resources with Terraform, refer to [Configure resources](https://developers.cloudflare.com/terraform/configure-resources/).

[PreviousSet up the provider](https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/)[NextOverview](https://developers.cloudflare.com/terraform/configure-resources/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/get-started/terraform-basics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
