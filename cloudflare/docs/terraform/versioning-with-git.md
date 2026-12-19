---
url: https://developers.cloudflare.com/terraform/versioning-with-git/
title: Versioning with Git \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:47.015224+00:00
---

# Versioning with Git · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Versioning with Git



# Versioning with Git

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow it worksWhat a CI/CD pipeline adds

With your Cloudflare configuration in Terraform files, you can manage it the same way you manage code: keep every version in Git, review each change before it is applied, and roll back when you need to.

Cloudflare provides a [recommended workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/) that you can copy or adapt. You can adopt it in two stages:

  1. [Store your configuration in Git](https://developers.cloudflare.com/terraform/versioning-with-git/track-history/) to track history, review changes, and roll back.
  2. [Add a CI/CD pipeline](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/) that plans and applies changes for you.



The examples use GitLab, but the workflow works with any Git service and CI/CD system.

## How it works

In this example, a team edits a Terraform file (`rules.tf`) to increase a rate limit from 100 to 200 requests per minute, then rolls back the change. The team reviews changes through merge requests (called pull requests on GitHub).
    
    
    block-beta
      columns 4
      s["Your actions"] g["Version control (Git)"] t["<b>Terraform</b><br/><i>Can run automatically via CI/CD</i>"] c["Cloudflare"]
      s1["<b>Initial configuration</b><br/>Start on the main branch"]
      v1["<b>v1 · Current</b><br/>rules.tf<br/>requests_per_period = 100"]
      space
      l1["<b>Live</b><br/>100 requests/min"]
      s2["<b>Draft a change</b><br/>Create a branch and<br/>open a merge request"]
      v2["<b>v2 · Draft</b><br/>rules.tf<br/>requests_per_period = 200"]
      p["<b>Preview changes</b><br/>100 → 200"]
      l2["<b>Unchanged</b><br/>100 requests/min"]
      s3["<b>Review and approve</b><br/>Merge into main"]
      v3["<b>v2 · Approved</b><br/>rules.tf<br/>requests_per_period = 200"]
      a["<b>Apply changes →</b>"]
      l3["<b>Updated</b><br/>200 requests/min"]
      s4["<b>Roll back</b><br/>Revert the merge and<br/>merge the revert"]
      v4["<b>v3 · Revert v2</b><br/>rules.tf<br/>requests_per_period = 100"]
      r["<b>Apply changes →</b>"]
      l4["<b>Restored</b><br/>100 requests/min"]
      classDef heading fill:#334155,color:#fff,stroke:none
      classDef step fill:transparent,stroke:none
      classDef draft stroke-dasharray:5 4
      classDef cf stroke:#f6821f,stroke-width:2px
      class s,g,t,c heading
      class s1,s2,s3,s4 step
      class v2,p draft
      class l1,l2,l3,l4 cf
    

Changes to your Terraform files do not affect your live configuration until Terraform applies them. Reverting a change creates a new version in Git, preserving the change history. The rule in this example uses a `period` of 60 seconds, and the version numbers are illustrative labels for Git revisions.

You can run Terraform manually or use the [recommended CI/CD workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/) to automatically preview and apply changes as part of your Git workflow.

## What a CI/CD pipeline adds

A pipeline can add:

  * **A plan in every merge request** : the pipeline runs `terraform plan`, so reviewers see what will change in Cloudflare, not only the changed files.
  * **Controlled access** : only the pipeline holds the token that applies changes, so nobody applies changes from their own computer.
  * **Consistent applies** : after you merge, the pipeline runs `terraform apply` from the main branch, one change at a time.
  * **Drift detection** : a scheduled check tells you when someone changes Cloudflare outside Git.



If you use a different Git service or CI/CD system, refer to [Use your own pipeline](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/#use-your-own-pipeline).

  * [Track your history](https://developers.cloudflare.com/terraform/versioning-with-git/track-history/)
  * [Store state remotely](https://developers.cloudflare.com/terraform/versioning-with-git/store-state-remotely/)
  * [Recommended workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/)
  * [Make, review and undo a change](https://developers.cloudflare.com/terraform/versioning-with-git/make-review-and-undo-a-change/)
  * [Roll out rule changes gradually](https://developers.cloudflare.com/terraform/versioning-with-git/roll-out-rule-changes-gradually/)
  * [See what a change removes](https://developers.cloudflare.com/terraform/versioning-with-git/see-what-a-change-removes/)
  * [Spot changes made in the dashboard](https://developers.cloudflare.com/terraform/versioning-with-git/spot-changes-made-in-the-dashboard/)



[PreviousImport with a coding agent](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/import-with-a-coding-agent/)[NextTrack your history](https://developers.cloudflare.com/terraform/versioning-with-git/track-history/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
