---
url: https://developers.cloudflare.com/terraform/coming-from-version-management/
title: Coming from Version Management \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.472831+00:00
---

# Coming from Version Management · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/coming-from-version-management/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Coming from Version Management



# Coming from Version Management

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewMove a zone to Terraform

If you use [Version Management](https://developers.cloudflare.com/version-management/) to version, test, and roll back your zone configuration, you can do the same with Terraform and Git:

  * **Terraform** : you describe your zone configuration in files, and Terraform changes Cloudflare to match them.
  * **Git** : keeps every version of those files. You make each change in a merge request, where a teammate reviews it. To roll back, you revert the merge request.
  * **A pipeline** : connects the two. It runs `terraform plan` on each merge request to show what the change does in Cloudflare, and runs `terraform apply` after you merge.



## Move a zone to Terraform

Note

You cannot use Version Management and Terraform on the same zone. Refer to [Terraform is not supported](https://developers.cloudflare.com/version-management/troubleshooting/#terraform-is-not-supported).

  1. [Disable Version Management](https://developers.cloudflare.com/version-management/how-to/enable/#disable-version-management). When you disable it, your zone configuration reverts to Version Zero, so first make sure that Version Zero matches your Production version.

  2. [Bring existing configuration into Terraform](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/).

  3. Set up [versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/).




[PreviousSpot changes made in the dashboard](https://developers.cloudflare.com/terraform/versioning-with-git/spot-changes-made-in-the-dashboard/)[NextBest practices](https://developers.cloudflare.com/terraform/best-practices/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/coming-from-version-management.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
