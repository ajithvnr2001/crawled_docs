---
url: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/gitlab-integration/
title: GitLab integration \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:44.038257+00:00
---

# GitLab integration · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/gitlab-integration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[CI/CD](https://developers.cloudflare.com/workers/ci-cd/)[Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)

  4. /[Git integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/)
  5. /GitLab integration



# GitLab integration

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewFeatures Merge request comment Commit StatusManage access Organizational access Remove access Reinstall the Cloudflare GitLab App

Cloudflare supports connecting your GitLab repository to your Cloudflare Worker, and will automatically deploy your code every time you push a change.

## Features

Beyond automatic builds and deployments, the Cloudflare GitLab integration lets you monitor builds directly in GitLab, keeping you informed without leaving your workflow.

### Merge request comment

If a commit is on a merge request, Cloudflare will automatically post a comment on the merge request with the status of the build.

![GitLab merge request comment](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1890,height=586,format=webp/_astro/gitlab-pull-request-comment.CQVsQ21r.png)

A [Preview URL](https://developers.cloudflare.com/workers/previews/) will be provided for builds which perform `wrangler preview`. This is useful when reviewing your merge request, as it lets you test the code changes in an isolated copy of your Worker.

Subsequent pushes to the same branch update the same Preview URL. Each deployment also gets an immutable Deployment URL for testing one exact deployment.

The comment lists URLs for every host enabled for Previews on your Worker. This can be a [custom domain, `workers.dev`, or both](https://developers.cloudflare.com/workers/previews/custom-domains/). A custom domain alone is enough.

If the comment shows **No Preview URL** for a successful build, refer to [Troubleshooting](https://developers.cloudflare.com/workers/ci-cd/builds/troubleshoot/#pull-request-comment-shows-no-preview-url).

Enabling GitLab Merge Request events for existing connections

New GitLab connections are automatically configured to receive merge request events, which enable commenting functionality. For existing connections, you will need to manually enable `Merge request events` in the Webhooks tab of your project's settings. You can follow GitLab's documentation for guidance on [managing webhooks ↗︎](https://docs.gitlab.com/user/project/integrations/webhooks/#manage-webhooks).

### Commit Status

If you have one or multiple Workers connected to a repository (for example, a [monorepo](https://developers.cloudflare.com/workers/ci-cd/builds/advanced-setups/#monorepos)), you can check on the status of each build within GitLab via [GitLab commit status ↗︎](https://docs.gitlab.com/api/commits/#set-commit-pipeline-status).

You can view the statuses by selecting the status icon next to a commit or by going to **Build** > **Pipelines** within your GitLab repository. In the following example, you can select the green check mark to view the results of the check run.

![GitLab Status](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2510,height=152,format=webp/_astro/gl-status-checks.B9jgSbf7.png)

Check runs will appear like the following in your repository. You can select one of the statuses to view the build on the Cloudflare Dashboard.

![GitLab Commit Status](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=610,height=270,format=webp/_astro/gl-commit-status.BghMWpYX.png)

Note that when using [build watch paths](https://developers.cloudflare.com/workers/ci-cd/builds/build-watch-paths/), only projects that trigger a build will generate a commit status.

## Manage access

You can deploy projects to Cloudflare Workers from your company or side project on GitLab using the Cloudflare GitLab integration.

### Organizational access

When you authorize Cloudflare Workers to access your GitLab account, you automatically give Cloudflare Workers access to organizations, groups, and namespaces accessed by your GitLab account. Managing access to these organizations and groups is handled by GitLab.

### Remove access

You can remove Cloudflare Workers' access to your GitLab account by going to the [Authorized Applications page ↗︎](https://gitlab.com/-/profile/applications) on GitLab. Find the application called **Cloudflare Workers** (or **Cloudflare Pages**) and select **Revoke** to revoke access.

The GitLab application is shared between Workers and Pages projects. Removing access to GitLab disables new builds for both Workers and Pages, though your previous deployments will continue to be hosted by Cloudflare.

### Reinstall the Cloudflare GitLab App

  1. Go to your application settings page on GitLab at [GitLab Authorized Applications ↗︎](https://gitlab.com/-/profile/applications).

  2. Select **Revoke** on your **Cloudflare Workers** (or **Cloudflare Pages**) installation if it exists.

  3. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  4. Select **Create application** > **GitLab**.

  5. Select **\+ Add account** , choose the GitLab account you want to add, and select **Install & Authorize**.

  6. You will be redirected to the create project page with your GitLab account or organization in the account list.

  7. Trigger a new deployment for the affected project.




[PreviousGitHub integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/github-integration/)[NextCursor Origin integration](https://developers.cloudflare.com/workers/ci-cd/builds/git-integration/cursor-origin-integration/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/ci-cd/builds/git-integration/gitlab-integration.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
