---
url: https://developers.cloudflare.com/pages/get-started/git-integration/
title: Git integration guide \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:52.388667+00:00
---

# Git integration guide · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/get-started/git-integration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Getting started](https://developers.cloudflare.com/pages/get-started/)
  4. /Git integration



# Git integration

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConnect your Git provider to Pages Select your GitHub repository Select your GitLab repositoryConfigure your deployment Configure your build settings Environment variablesYour first deployManage site Delete a projectAdvanced project settingsRelated resources

For new Git-connected web applications, use [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), which supports automatic project configuration, static assets, and preview URLs on Cloudflare Workers.

In this guide, you will get started with Cloudflare Pages and deploy your first website to the Pages platform through Git integration. The Git integration enables automatic builds and deployments every time you push a change to your connected [GitHub](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/) or [GitLab](https://developers.cloudflare.com/pages/configuration/git-integration/gitlab-integration/) repository.

You cannot switch to Direct Upload later

If you deploy using the Git integration, you cannot switch to [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) later. However, if you already use a Git-integrated project and do not want to trigger deployments every time you push a commit, you can [disable automatic deployments](https://developers.cloudflare.com/pages/configuration/git-integration/#disable-automatic-deployments) on all branches. Then, you can use Wrangler to deploy directly to your Pages projects and make changes to your Git repository without automatically triggering a build.

## Connect your Git provider to Pages

Pages offers support for [GitHub ↗︎](https://github.com/) and [GitLab ↗︎](https://gitlab.com/). To create your first Pages project:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select **Create application** (if prompted).

  3. At the bottom of the page, select the link to continue to Cloudflare Pages (**Get started** or **Continue to Pages**), then select **Import an existing Git repository**.




Select **GitHub** or **GitLab**. If prompted, authenticate with your Git provider. This allows Cloudflare Pages to deploy your projects and update your pull requests with [preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/).

Note

Signing in with GitLab will grant Pages access to all repositories on your account. Additionally, if you are a part of a multi-user Cloudflare account, and you sign in with GitLab, other members will also have the ability to deploy your repositories to Pages.

If you are using GitLab, you must have the **Maintainer** role or higher on the repository to successfully deploy with Cloudflare Pages.

### Select your GitHub repository

You can select a GitHub project from your personal account or an organization you have given Pages access to. This allows you to choose a GitHub repository to deploy using Pages. Both private and public repositories are supported.

The repository list only includes repositories that your GitHub user can access. For more information, refer to [Repository access](https://developers.cloudflare.com/pages/configuration/git-integration/github-integration/#repository-access).

### Select your GitLab repository

If using GitLab, you can select a project from your personal account or from a GitLab group you belong to. This allows you to choose a GitLab repository to deploy using Pages. Both private and public repositories are supported.

## Configure your deployment

After authorizing Cloudflare to access your Git account, select the repository you want to deploy and select **Begin setup**. You can then customize your deployment in **Set up builds and deployments**.

Your **project name** will be used to generate your project's hostname. By default, this matches your Git project name.

**Production branch** indicates the branch that Cloudflare Pages should use to deploy the production version of your site. For most projects, this is the `main` or `master` branch. All other branches that are not your production branch will be used for [preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/).

Note

You must have pushed at least one branch to your GitHub or GitLab project in order to select a **Production branch** from the dropdown menu.

![Set up builds and deployments page with Project name and Production branch filled in](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=984,height=349,format=webp/_astro/configuration.C_N8MiKW.png)

### Configure your build settings

Depending on the framework, tool, or project you are deploying to Cloudflare Pages, you will need to specify the site's **build command** and **build output directory** to tell Cloudflare Pages how to deploy your site. The content of this directory is uploaded to Cloudflare Pages as your website's content.

No framework required

You do not need a framework to deploy with Cloudflare Pages. You can continue with the Get started guide without choosing a framework, and refer to [Deploy your site](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) for more information on deploying your site without a framework.

The dashboard provides a number of framework-specific presets. These presets provide the default build command and build output directory values for the selected framework. If you are unsure what the correct values are for this section, refer to [Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/). If you do not need a build step, leave the **Build command** field blank.

![Build setting fields that need to be filled in](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=966,height=802,format=webp/_astro/build-settings.BREiHFn0.png)

Cloudflare Pages begins by working from your repository's root directory. The entire build pipeline, including the installation steps, will begin from this location. If you would like to change this, specify a new root directory location through the **Root directory (advanced)** > **Path** field.

![Root directory field to be filled in](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1023,height=322,format=webp/_astro/root-directory.CKTDgRpM.png)

Understanding your build configuration

The build command is provided by your framework. For example, a Vite project typically uses `npm run build` as its build command. When you are working without a framework, leave the **Build command** field blank.

The build output directory is generated from the build command. Each [framework](https://developers.cloudflare.com/pages/configuration/build-configuration/#framework-presets) has its own naming convention. For example, the build output directory is `dist` or `public` for many frameworks.

The root directory is where your site's content lives. If not specified, Cloudflare assumes that your linked Git repository is the root directory. The root directory needs to be specified in cases like monorepos, where there may be multiple projects in one repository.

Refer to [Build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/) for more information.

### Environment variables

Environment variables are a common way of providing configuration to your build workflow. While setting up your project, you can specify a number of key-value pairs as environment variables. These can be further customized once your project has finished building for the first time.

For information on overriding default language and tool versions (such as Node.js) with environment variables, refer to [Override default versions](https://developers.cloudflare.com/pages/configuration/build-image/#override-default-versions).

After you have chosen your **Framework preset** or left this field blank if you are working without a framework, configured **Root directory (advanced)** , and customized your **Environment variables (optional)** , you are ready to deploy.

## Your first deploy

After you have finished setting your build configuration, select **Save and Deploy**. Your project build logs will output as Cloudflare Pages installs your project dependencies, builds the project, and deploys it to Cloudflare's global network.

![Deployment details in the Cloudflare dashboard](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1413,height=1689,format=webp/_astro/deploy-log.D8BQ4nzJ.png)

When your project has finished deploying, you will receive a unique URL to view your deployed site.

DNS errors

If you encounter a DNS error after visiting your site after your first deploy, this might be because the DNS has not had time to propagate. To solve the error, wait for the DNS to propagate, or try another device or network to resolve the error.

## Manage site

After your first deploy, select **Continue to project** to see your project's configuration in the Cloudflare Pages dashboard. On this page, you can see your project's current deployment status, the production URL and associated commit, and all past deployments.

![Site dashboard displaying your environments and deployments](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1413,height=1037,format=webp/_astro/site-dashboard.Ct8X8ZRP.png)

### Delete a project

To delete your Pages project:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Pages project > **Settings** > **General** > **Delete project**.




Caution

For projects with a custom domain, you must first delete the CNAME record associated with your Pages project. Failure to do so may leave the DNS records active, causing your domain to point to a Pages project that no longer exists. Refer to [Deleting a custom domain](https://developers.cloudflare.com/pages/configuration/custom-domains/#delete-a-custom-domain) for instructions.

For projects without a custom domain (any project on a `*.pages.dev` subdomain), your project can be deleted in the project's settings.

## Advanced project settings

In the **Settings** section, you can configure advanced settings, such as your production branch, Git configuration, build command, build output directory, and environment variables.

## Related resources

  * Set up a [custom domain for your Pages project](https://developers.cloudflare.com/pages/configuration/custom-domains/).
  * Enable [Cloudflare Web Analytics](https://developers.cloudflare.com/pages/how-to/web-analytics/).
  * Set up Access policies to [manage who can view your deployment previews](https://developers.cloudflare.com/pages/configuration/preview-deployments/#customize-preview-deployments-access).



[PreviousDirect Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)[NextOverview](https://developers.cloudflare.com/pages/framework-guides/nextjs/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/get-started/git-integration.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
