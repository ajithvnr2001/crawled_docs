---
url: https://developers.cloudflare.com/terraform/versioning-with-git/make-review-and-undo-a-change/
title: Make, review and undo a change \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.896622+00:00
---

# Make, review and undo a change · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/make-review-and-undo-a-change/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/)
  4. /Make, review and undo a change



# Make, review and undo a change

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewMake a changeUndo a change

## Make a change

This example changes the browser cache TTL to four hours.

  1. Create a branch:
         
         git switch main && git pull
         git switch -c browser-cache-ttl-4h

  2. In `demo_account_a/demo_zone_a/zone_settings/zone_settings.tf`, set `value` to `14400` in the `browser_cache_ttl` resource. If the file has no such resource, add it:
         
         resource "cloudflare_zone_setting" "browser_cache_ttl" {
           setting_id = "browser_cache_ttl"
           value      = 14400
           zone_id    = var.cloudflare_zone_id
         }

  3. Commit, push and open a merge request:
         
         git commit -am "Set browser cache TTL to 4 hours"
         git push -u origin browser-cache-ttl-4h

  4. Read the plan in the plan job for `zone_settings`. It shows exactly what will change:
         
         Plan: 0 to add, 1 to change, 0 to destroy.
         
           # cloudflare_zone_setting.browser_cache_ttl will be updated in-place
               ~ value          = 7200 -> 14400

If you added the resource, the plan shows `1 to add` and `will be created`.

  5. A teammate reviews the plan and approves. Merge. The apply job makes the change.




**If the apply fails** , fix the cause, for example a missing token permission, and retry the apply job. If a newer change has been merged since, run a new pipeline on main instead, because a retry applies the older commit. If the fix needs a change to the files, merge it and the next apply includes it. Until then, the folder may be partly applied, and the drift check reports any difference.

Keep each merge request to one product folder where you can, so a failed apply affects only that folder. Avoid modules and dynamic blocks: they hide what each resource is set to and make plans harder to review.

To add a rule to a ruleset, add an entry to its `rules` list with a `ref` that is unique in that ruleset. Keep the `ref` of existing rules unchanged. Refer to [Rule IDs change when I modify a ruleset](https://developers.cloudflare.com/terraform/troubleshooting/rule-id-changes/).

## Undo a change

  1. Open the merged merge request and select **Revert**. GitLab creates a new merge request that reverses it.
  2. Read the plan. It shows the change being reversed.
  3. Get a review and merge. The apply job puts the previous configuration back.



If the change added a resource that cannot be destroyed, such as a zone setting, undoing it only removes the resource from Terraform. Cloudflare keeps the new value. To restore the old value, change the value instead.

If the change deleted something, undoing it creates it again with a new ID. Anything that refers to the old ID, such as a rule that skips another rule by ID, needs updating.

Undoing restores configuration, not its effects. For example, it does not restore cached content that a change caused to expire.

[PreviousRecommended workflow](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/)[NextRoll out rule changes gradually](https://developers.cloudflare.com/terraform/versioning-with-git/roll-out-rule-changes-gradually/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/make-review-and-undo-a-change.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
