---
url: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/before-you-begin/
title: Before you begin \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.917642+00:00
---

# Before you begin · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/before-you-begin/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /…

[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)

  4. /[Bring existing configuration into Terraform](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/)
  5. /Before you begin



# Before you begin

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAPI token permissionsInstall cf-terraformingCreate a folder for your zoneSet environment variables

Before you generate configuration, complete [Get started](https://developers.cloudflare.com/terraform/get-started/install-terraform/). You need:

  * Terraform 1.6 or later. To check your version, run `terraform version`.
  * An API token set in the `CLOUDFLARE_API_TOKEN` environment variable. To create it, refer to [Create API tokens](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/). For the permissions it needs, refer to API token permissions.
  * The folder you created in [Set up the provider](https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/), with its `provider.tf` file.



## API token permissions

To bring existing configuration into Terraform, your token needs Read access to every resource you want to import. To make sure nothing is missed, create the token from the **Read All Resources** [template](https://developers.cloudflare.com/fundamentals/api/reference/template/), limited to the account and zones you want to import.

## Install cf-terraforming

If you use Homebrew on macOS, open a terminal and run the following commands:
    
    
    brew tap cloudflare/cloudflare
    brew install cloudflare/cloudflare/cf-terraforming

If you are using a different OS, [download the latest release ↗︎](https://github.com/cloudflare/cf-terraforming/releases) from the `cf-terraforming` GitHub repository.

To confirm that `cf-terraforming` is installed, run the following command. The examples in this guide need version 0.32.0 or later.
    
    
    cf-terraforming version

## Create a folder for your zone

In the folder you created in [Set up the provider](https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/), create a folder for your zone, copy `provider.tf` into it, and initialize Terraform. Name the folders after your own account and zone.
    
    
    mkdir -p demo_account_a/demo_zone_a
    cp provider.tf demo_account_a/demo_zone_a/
    cd demo_account_a/demo_zone_a
    terraform init

`cf-terraforming` only works in an initialized folder. Use a separate folder for each zone.

## Set environment variables

Set the following variables:
    
    
    export ZONE_ID="<ZONE_ID>"
    export ACCOUNT_ID="<ACCOUNT_ID>"
    export CLOUDFLARE_TERRAFORM_BINARY_PATH="$(command -v terraform)"

  * `ZONE_ID` and `ACCOUNT_ID` are used in the commands on the following pages. To find them, refer to [Find account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).
  * `CLOUDFLARE_TERRAFORM_BINARY_PATH` makes `cf-terraforming` use your installed Terraform. Without it, `cf-terraforming` downloads its own copy of Terraform into your folder.



[PreviousOverview](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/)[NextGenerate configuration](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/generate-configuration/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/bring-existing-configuration-into-terraform/before-you-begin.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
