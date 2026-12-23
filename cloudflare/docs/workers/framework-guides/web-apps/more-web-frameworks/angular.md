---
url: https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/angular/
title: Angular \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:52.284500+00:00
---

# Angular · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/angular/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

Framework guidesWeb applications

  4. /More guides...
  5. /Angular



# Angular

Last updated Dec 22, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Set up a new project2\. Develop locally3\. Build and deploy your projectStatic assets

This guide shows you how to build an [Angular ↗︎](https://angular.dev/) single-page application and deploy it to Cloudflare Workers as [static assets](https://developers.cloudflare.com/workers/static-assets/) with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/).

## 1\. Set up a new project

[Install `cf`](https://developers.cloudflare.com/cf/get-started/), then use the Angular CLI to create a project without server-side rendering (SSR):

npmyarnpnpm
    
    
    npx @angular/cli@latest new my-angular-app --no-ssr
    
    
    yarn dlx @angular/cli@latest new my-angular-app --no-ssr
    
    
    pnpx @angular/cli@latest new my-angular-app --no-ssr

Change to the project directory and configure it for Workers:
    
    
    cd my-angular-app
    cf init .

Review and confirm the detected settings. `cf` reads the browser output directory from `angular.json` and creates `cloudflare.config.ts` with [single-page application routing](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/) enabled. It leaves `angular.json` unchanged.

For an existing project, run `cf init .` from the workspace root. Automatic setup supports a single client-rendered Angular application with a root `index.html` and no localized builds. For server-rendered applications, use [Wrangler](https://developers.cloudflare.com/workers/wrangler/) instead.

## 2\. Develop locally

Start the Angular development server (`ng serve`) through `cf`:
    
    
    cf dev

Open the local URL printed in your terminal. Stop the server with **Ctrl+C** before building the application.

## 3\. Build and deploy your project

Run the following command to build and deploy your application:
    
    
    cf deploy

`cf deploy` runs `ng build` and uploads only the browser assets (`dist/my-angular-app/browser` in this example). To build without deploying, run `cf build`.

Follow the prompts to sign in if needed, then open the `workers.dev` URL that `cf` prints.

* * *

## Static assets

By default, Cloudflare first tries to match a request path against a static asset path, which is based on the file structure of the uploaded asset directory. This is either the directory specified by `assets.directory` in your Wrangler config or, in the case of the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/), the output directory of the client build. Failing that, we invoke a Worker if one is present. If there is no Worker, or the Worker then uses the asset binding, Cloudflare will fallback to the behaviour set by [`not_found_handling`](https://developers.cloudflare.com/workers/static-assets/#routing-behavior).

Refer to the [routing documentation](https://developers.cloudflare.com/workers/static-assets/routing/) for more information about how routing works with static assets, and how to customize this behavior.

[PreviousAnalog](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/analog/)[NextDocusaurus](https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/docusaurus/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/framework-guides/web-apps/more-web-frameworks/angular.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
