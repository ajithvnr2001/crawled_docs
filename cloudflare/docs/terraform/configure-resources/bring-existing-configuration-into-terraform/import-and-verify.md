---
url: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-and-verify/
title: Import and verify \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.720590+00:00
---

# Import and verify · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-and-verify/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /…

[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)

  4. /[Bring existing configuration into Terraform](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/)
  5. /Import and verify



# Import and verify

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewImport your resourcesFix a plan that shows changesAfter you import

When you apply a configuration that contains import blocks, Terraform adds the existing resources to its state. Before you apply, check that the plan only imports. A plan that adds, changes, or destroys a resource would change your configuration in Cloudflare.

## Import your resources

  1. Review the plan:
         
         terraform plan

The last line of the output summarizes the plan. It must show `0 to add, 0 to change, 0 to destroy`, except for [resources that cannot be imported](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/handle-special-cases/#resources-that-cannot-be-imported):
         
         Plan: 45 to import, 0 to add, 0 to change, 0 to destroy.

If it shows any other number, do not continue. Refer to Fix a plan that shows changes.

  2. Apply the configuration in each product folder:
         
         terraform apply

Terraform shows the plan again. Check the summary line, then type `yes`.
         
         Apply complete! Resources: 45 imported, 0 added, 0 changed, 0 destroyed.

  3. Confirm that Terraform and Cloudflare match:
         
         terraform plan
         
         No changes. Your infrastructure matches the configuration.

  4. Delete `imports.tf`. Terraform does not need the import blocks after the resources are in the state.




## Fix a plan that shows changes

In the plan output, find the resources that are not marked `will be imported`. Fix the configuration, and run `terraform plan` again.

The plan shows | Cause | Fix  
---|---|---  
A resource `will be created` | The resource has no import block. | Add an import block for the resource.  
A ruleset `will be updated in-place`, and its rules are removed | Your API token could not read the rules when you generated the configuration. | Add the Read permission for that product to your token, and generate the ruleset again.  
A list `will be updated in-place`, and its `items` change to `null` | The resource block does not contain the items of the list. | Generate the list from an import block. Refer to [Lists](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/handle-special-cases/#lists).  
`cloudflare_managed_transforms` `will be updated in-place`, and adds headers | The resource block lists headers that are turned off. | Remove the headers with `enabled = false`.  
`cloudflare_zone_dns_settings` `will be created` | This resource cannot be imported. | Check that every value matches the current value in Cloudflare. If so, this is the one resource you can apply as `1 to add`.  
  
## After you import

Terraform now manages your configuration. Make every change in your Terraform files, and apply it with Terraform.

  * To track and review changes, refer to [Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/).
  * To add configuration, refer to [Examples by product](https://developers.cloudflare.com/terraform/examples-by-product/).



[PreviousOrganize configuration](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/organize-configuration/)[NextImport with a coding agent](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-with-a-coding-agent/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/bring-existing-configuration-into-terraform/import-and-verify.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
