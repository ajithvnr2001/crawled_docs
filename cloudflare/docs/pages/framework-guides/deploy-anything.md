---
url: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
title: Static HTML \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:51.274520+00:00
---

# Static HTML · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /Framework guides
  4. /Static HTML



# Static HTML

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you continueCreate a GitHub repositoryDeploy with Cloudflare PagesLearn more

For new static HTML sites, use [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/get-started/) or [automatic configuration](https://developers.cloudflare.com/workers/framework-guides/automatic-configuration/) to deploy directly to Cloudflare Workers.

Cloudflare supports deploying any static HTML website to Cloudflare Pages. If you manage your website without using a framework or static site generator, or if your framework is not listed in [Framework guides](https://developers.cloudflare.com/pages/framework-guides/), you can still deploy it using this guide.

## Before you continue

This guide assumes you already have a fundamental understanding of [Git ↗︎](https://git-scm.com/). If you are new to Git, refer to the [GitHub guide to Git ↗︎](https://docs.github.com/en/get-started/using-git/about-git) on how to set up Git on your local machine.

If you clone with SSH, you must [generate SSH keys ↗︎](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) on each computer you use to push or pull from GitHub.

Refer to the [GitHub documentation ↗︎](https://docs.github.com/en/get-started/using-git/about-git) and [Git documentation ↗︎](https://git-scm.com/book/en/v2) for more information.

## Create a GitHub repository

Create a new GitHub repository by visiting [repo.new ↗︎](https://repo.new). After creating a new repository, go to your newly created project directory to prepare and push your local application to GitHub by running the following commands in your terminal:
    
    
    git init
    git remote add origin https://github.com/<your-gh-username>/<repository-name>
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git push -u origin main

## Deploy with Cloudflare Pages

To deploy your site to Pages:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select **Create application** (if prompted).

  3. At the bottom of the page, select the link to continue to Cloudflare Pages (**Get started** or **Continue to Pages**).

  4. Select **Import an existing Git repository**.

  5. Select the new GitHub repository that you created and then select **Begin setup**.

  6. In the **Set up builds and deployments** section, provide the following information:




Configuration option | Value  
---|---  
Production branch | `main`  
Build command (optional) | `exit 0`  
Build output directory | `<YOUR_BUILD_DIR>`  
  
Unlike many of the framework guides, the build command and build output directory for your site are going to be completely custom. If you are not using a preset and do not need to build your site, use `exit 0` as your **Build command**. Cloudflare recommends using `exit 0` as your **Build command** to access features such as Pages Functions. The **Build output directory** is where your application's content lives.

After configuring your site, you can begin your first deploy. Your custom build command (if provided) will run, and Pages will deploy your static site.

Note

For the complete guide to deploying your first site to Cloudflare Pages, refer to the [Get started guide](https://developers.cloudflare.com/pages/get-started/).

After you have deployed your site, you will receive a unique subdomain for your project on `*.pages.dev`. Cloudflare Pages will automatically rebuild your project and deploy it. You will also get access to [preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/) on new pull requests, so you can preview how changes look to your site before deploying them to production.

Getting 404 errors on *.pages.dev?

If you are getting `404` errors when visiting your `*.pages.dev` domain, make sure your website has a top-level file for `index.html`. This `index.html` is what Pages will serve on your apex with no page specified.

## Learn more

By completing this guide, you have deployed your site to Cloudflare Pages. For new projects, refer to [Cloudflare Workers framework guides](https://developers.cloudflare.com/workers/framework-guides/), or refer to the [Pages framework guides](https://developers.cloudflare.com/pages/framework-guides/) for other Pages setups.

[PreviousSphinx](https://developers.cloudflare.com/pages/framework-guides/deploy-a-sphinx-site/)[NextSvelteKit](https://developers.cloudflare.com/pages/framework-guides/deploy-a-svelte-kit-site/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/framework-guides/deploy-anything.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
