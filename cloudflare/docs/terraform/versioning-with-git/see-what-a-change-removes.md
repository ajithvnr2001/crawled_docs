---
url: https://developers.cloudflare.com/terraform/versioning-with-git/see-what-a-change-removes/
title: See what a change removes \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:47.222370+00:00
---

# See what a change removes · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/see-what-a-change-removes/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/)
  4. /See what a change removes



# See what a change removes

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Removing something by mistake is the most damaging change Terraform can make. It can happen when a file is deleted, a resource is renamed or a rule is dropped from a ruleset.

Deleted and replaced resources appear in the plan as `will be destroyed` or `must be replaced`. The sample pipeline lists them at the end of each plan job.

**A rule dropped from a ruleset does not appear as a deletion.** Terraform shows it as a change to the ruleset, so it is easy to miss.

To list the rules a plan removes from rulesets, run this in a product folder after planning:
    
    
    terraform plan -lock=false -out=tfplan
    
    terraform show -json tfplan | jq -r '
      .resource_changes[]
      | select(.type == "cloudflare_ruleset" and (.change.actions | index("update")))
      | .address as $a
      | ((.change.after.rules // []) | map(.ref // .description)) as $kept
      | (.change.before.rules // [])[]
      | select((.ref // .description) | IN($kept[]) | not)
      | "\($a): \(.description // .ref) removed"'

Before approving, check that every removal is intended. Common causes of unintended removals are renaming a resource (add a `moved` block instead), changing a rule's `ref` (put it back) and deleting a block by mistake.

[PreviousRoll out rule changes gradually](https://developers.cloudflare.com/terraform/versioning-with-git/roll-out-rule-changes-gradually/)[NextSpot changes made in the dashboard](https://developers.cloudflare.com/terraform/versioning-with-git/spot-changes-made-in-the-dashboard/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/see-what-a-change-removes.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
