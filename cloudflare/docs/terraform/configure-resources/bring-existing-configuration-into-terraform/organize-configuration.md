---
url: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/organize-configuration/
title: Organize configuration \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.630105+00:00
---

# Organize configuration · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/organize-configuration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /…

[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)

  4. /[Bring existing configuration into Terraform](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/)
  5. /Organize configuration



# Organize configuration

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRename resourcesUse variables for IDsSplit the configuration into folders

The generated configuration works as it is, but it is hard to read and maintain. Nothing is in the Terraform state yet, so you can change names and move files freely. This is the easiest time to organize your configuration.

After each change, run `terraform plan` to check that the change does not change anything in Cloudflare:
    
    
    terraform plan

The last line must still show `0 to add, 0 to change, 0 to destroy`, except for [resources that cannot be imported](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/handle-special-cases/#resources-that-cannot-be-imported). After you split the configuration into folders, run it in each folder.

## Rename resources

`cf-terraforming` names each resource `terraform_managed_resource_<ID>_<NUMBER>`. Give each resource a name that says what it is. Change the name in two places: the resource block, and the `to` line of its import block.

dns.tfhcl
    
    
    resource "cloudflare_dns_record" "terraform_managed_resource_<DNS_RECORD_ID_1>_0" {
    resource "cloudflare_dns_record" "a_apex" {

imports.tfhcl
    
    
    import {
      to = cloudflare_dns_record.terraform_managed_resource_<DNS_RECORD_ID_1>_0
      to = cloudflare_dns_record.a_apex
      id = "<ZONE_ID>/<DNS_RECORD_ID_1>"
    }

Renaming a resource in Terraform does not change its name in Cloudflare.

## Use variables for IDs

`cf-terraforming` writes your zone ID and account ID into every resource. Replace them with variables.

  1. Create a file named `vars.tf`:

vars.tfhcl
         
         variable "cloudflare_zone_id" {
           description = "Cloudflare zone ID"
           type        = string
         }
         
         variable "cloudflare_account_id" {
           description = "Cloudflare account ID"
           type        = string
         }

  2. Create a file named `terraform.tfvars` with your IDs:

terraform.tfvarshcl
         
         cloudflare_zone_id    = "<ZONE_ID>"
         cloudflare_account_id = "<ACCOUNT_ID>"

  3. In your resource blocks and import blocks, replace each quoted ID with the variable:
         
         zone_id  = "<ZONE_ID>"
           zone_id  = var.cloudflare_zone_id
           id = "<ZONE_ID>/<DNS_RECORD_ID_1>"
           id = "${var.cloudflare_zone_id}/<DNS_RECORD_ID_1>"




Replace only the quoted values. Some generated resource names also contain the zone ID.

## Split the configuration into folders

Cloudflare recommends a folder for each account, zone, and product, each with its own state. This lets you plan and apply one product at a time. For more information, refer to [Directory structure](https://developers.cloudflare.com/terraform/best-practices/#directory-structure).

Splitting is easiest now, because you only move files. After you import, moving a resource to another folder means importing it there and removing it from the first state.
    
    
    demo_account_a/
    ├── lists/                 # account-level lists
    ├── load_balancing/        # account-level pools and monitors
    ├── workers/               # account-level Workers scripts
    └── demo_zone_a/
        ├── dns/               # DNS records, DNS settings
        ├── load_balancing/    # load balancers
        ├── zone_settings/     # zone settings, Universal SSL
        ├── rulesets/
        ├── page_rules/
        ├── access_rules/
        ├── workers/           # Workers routes
        └── zone_features/     # Managed Transforms, URL normalization, Tiered Cache, bot management

  1. Create the folders, and move each resource block into the folder for its product, together with its import block.

  2. Copy `provider.tf`, `vars.tf`, and `terraform.tfvars` into every folder.

  3. Run `terraform init` in every folder. To download the provider once instead of once for each folder, set a shared plugin cache first:
         
         mkdir -p "$HOME/.terraform.d/plugin-cache"
         export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"

  4. Delete the files that remain in the zone folder: the generated `.tf` files you emptied, `provider.tf`, `vars.tf`, `terraform.tfvars`, `.terraform.lock.hcl`, and the `.terraform` folder. Each product folder now has its own copies.




[PreviousHandle special cases](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/handle-special-cases/)[NextImport and verify](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-and-verify/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/bring-existing-configuration-into-terraform/organize-configuration.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
