---
url: https://developers.cloudflare.com/terraform/versioning-with-git/spot-changes-made-in-the-dashboard/
title: Spot changes made in the dashboard \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:47.043716+00:00
---

# Spot changes made in the dashboard · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/versioning-with-git/spot-changes-made-in-the-dashboard/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/)
  4. /Spot changes made in the dashboard



# Spot changes made in the dashboard

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Drift is when Cloudflare no longer matches the files in Git, usually because someone changed a managed item in the dashboard or through the API. The next apply in that folder may undo their change without anyone noticing.

The drift job in the [sample pipeline](https://developers.cloudflare.com/terraform/versioning-with-git/recommended-workflow/#4-add-the-pipeline) plans every folder on a schedule. `-detailed-exitcode` makes the plan exit with code 2 when Cloudflare differs from the files, which fails the job.

When the drift job fails:

  1. Read the plan in the job log to see what changed.
  2. Check [Audit Logs](https://developers.cloudflare.com/fundamentals/account/account-security/review-audit-logs/) to see who changed it and when.
  3. Either update the files to match the change in a merge request, or change Cloudflare back: go to **Build** > **Pipelines** , select **New pipeline** , and run it on main.



To avoid drift, decide which items Terraform manages and which stay in the dashboard, and never manage the same item in both. Refer to [Manage some resources outside of Terraform](https://developers.cloudflare.com/terraform/best-practices/#manage-some-resources-outside-of-terraform).

[PreviousSee what a change removes](https://developers.cloudflare.com/terraform/versioning-with-git/see-what-a-change-removes/)[NextComing from Version Management](https://developers.cloudflare.com/terraform/coming-from-version-management/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/versioning-with-git/spot-changes-made-in-the-dashboard.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
