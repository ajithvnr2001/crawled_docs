---
url: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/
title: Bring existing configuration into Terraform \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.586553+00:00
---

# Bring existing configuration into Terraform · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)
  4. /Bring existing configuration into Terraform



# Bring existing configuration into Terraform

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overviewcf-terraformingAfter you importSteps

If you configured Cloudflare in the dashboard or with the API, Terraform does not know about that configuration yet. Terraform can only manage configuration it created or was explicitly told about. To manage your existing Cloudflare configuration with Terraform, you must first import it.

A successful import should not change your Cloudflare configuration. When you finish, `terraform plan` reports no changes, and Terraform manages your configuration from then on.

## cf-terraforming

[`cf-terraforming` ↗︎](https://github.com/cloudflare/cf-terraforming) is a command-line tool that generates the Terraform configuration for your existing Cloudflare resources. It supports most resources, but for some you may need to write the import blocks yourself. For the full list, refer to [supported resources ↗︎](https://github.com/cloudflare/cf-terraforming#supported-resources). The following pages cover both cases.

## After you import

After you import a resource, you must manage it only through Terraform. Every time you run `terraform apply`, Terraform applies the configuration in your files and overwrites any changes made in the dashboard or with the API. For more information, refer to [Best practices](https://developers.cloudflare.com/terraform/best-practices/#manage-terraform-resources-in-terraform).

## Steps

  1. [Before you begin](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/before-you-begin/): install `cf-terraforming`.
  2. [Generate configuration](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/generate-configuration/): generate Terraform configuration from your zone and account.
  3. [Handle special cases](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/handle-special-cases/): fix the resources that the standard commands do not generate or import correctly.
  4. [Organize configuration](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/organize-configuration/): clean up, rename, and structure the generated files.
  5. [Import and verify](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-and-verify/): import the resources into the Terraform state.



To let a coding agent do steps 2 to 4, refer to [Import with a coding agent](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-with-a-coding-agent/).

[PreviousAdd exceptions with Page Rules](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/add-page-rules/)[NextBefore you begin](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/before-you-begin/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/bring-existing-configuration-into-terraform/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
