---
url: https://developers.cloudflare.com/terraform/versioning-with-git/track-history/
title: Track your history \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:47.197698+00:00
---

# Track your history · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/track-history/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/)
  4. /Track your history



# Track your history

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewStore credentials safelyStore configuration in GitLab

After you create or import your configuration, store it in version control for tracking, peer review, and rollback capabilities.

While you can ultimately organize your repository however you like, the examples in this section use a `cf-config` folder with a folder for each account, zone, and product, such as `cf-config/demo_account_a/demo_zone_a/dns`. For the structure Cloudflare recommends, refer to [Directory structure](https://developers.cloudflare.com/terraform/best-practices/#directory-structure).

## Store credentials safely

Do not commit API tokens or other secrets to your repository. In [Create API tokens](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/), you set your API token in the `CLOUDFLARE_API_TOKEN` environment variable, so it is not in your files. Terraform state files and saved plans can also contain sensitive values. The `.gitignore` file in the next section keeps them out of Git.

For more information, refer to [Store credentials safely](https://developers.cloudflare.com/terraform/get-started/create-api-tokens/#store-credentials-safely).

## Store configuration in GitLab

In the `cf-config` folder, create a `.gitignore` file with these contents:
    
    
    .terraform/
    *.tfstate*
    tfplan
    plan.txt

Commit the `.terraform.lock.hcl` file of each folder. The lock file pins the provider version so every plan uses the same one.

Initialize Git and commit your configuration:
    
    
    git init
    git add .
    git commit -m "Initial Terraform configuration"

In GitLab, create a blank, private project, for example `cf-config`, and push:
    
    
    git branch -M main
    git remote add origin https://gitlab.com/<YOUR_NAMESPACE>/cf-config.git
    git push -u origin main

Your Terraform configuration is now version controlled and ready for team collaboration.

[PreviousOverview](https://developers.cloudflare.com/terraform/versioning-with-git/)[NextStore state remotely](https://developers.cloudflare.com/terraform/versioning-with-git/store-state-remotely/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/track-history.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
