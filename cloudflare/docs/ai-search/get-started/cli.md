---
url: https://developers.cloudflare.com/ai-search/get-started/cli/
title: CLI \u00b7 Cloudflare AI Search docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:42.078024+00:00
---

# CLI · Cloudflare AI Search docs

> Source: https://developers.cloudflare.com/ai-search/get-started/cli/

  1. [Home](https://developers.cloudflare.com/)
  2. /[AI Search](https://developers.cloudflare.com/ai-search/)
  3. /Get started
  4. /CLI



# CLI

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview1\. Install the CLI2\. Create an AI Search instance Connect a data source (optional)3\. Check indexing status4\. Test your instanceAdd to your application

This guide walks you through creating an AI Search instance from the command line using the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) or [Wrangler](https://developers.cloudflare.com/workers/wrangler/).

## 1\. Install the CLI

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) globally:

npmyarnpnpmbun
    
    
    npm install --global cf
    
    
    yarn global add cf
    
    
    pnpm add --global cf
    
    
    bun add --global cf

Wrangler

Install [Wrangler](https://developers.cloudflare.com/workers/wrangler/), the command-line tool for Cloudflare Workers and developer platform products:

npmyarnpnpmbun
    
    
    npm i wrangler
    
    
    yarn add wrangler
    
    
    pnpm add wrangler
    
    
    bun add wrangler

Authenticate with your Cloudflare account:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf auth login

Wrangler

npmyarnpnpm
    
    
    npx wrangler login
    
    
    yarn wrangler login
    
    
    pnpm wrangler login

## 2\. Create an AI Search instance

Create a new instance in the `default` namespace with [built-in storage](https://developers.cloudflare.com/ai-search/configuration/data-source/built-in-storage/):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create my-instance

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search create my-instance
    
    
    yarn wrangler ai-search create my-instance
    
    
    pnpm wrangler ai-search create my-instance

To create the instance in another [namespace](https://developers.cloudflare.com/ai-search/concepts/namespaces/), pass `--namespace` (or `-n` in Wrangler):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create my-instance --namespace my-namespace

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search create my-instance --namespace my-namespace
    
    
    yarn wrangler ai-search create my-instance --namespace my-namespace
    
    
    pnpm wrangler ai-search create my-instance --namespace my-namespace

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Upload files to the instance using `cf ai-search items upload my-instance --file <PATH>`, the [dashboard](https://developers.cloudflare.com/ai-search/get-started/dashboard/#upload-content), or the [REST API](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/upload/).

Wrangler

Upload files to the instance using the [dashboard](https://developers.cloudflare.com/ai-search/get-started/dashboard/#upload-content) or the [REST API](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/upload/).

### Connect a data source (optional)

You can connect a website or R2 bucket when creating the instance.

**Website:**

Automatically crawl and index a [website](https://developers.cloudflare.com/ai-search/configuration/data-source/website/) that you own:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create my-instance --type web-crawler --source developers.cloudflare.com

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search create my-instance --type web-crawler --source developers.cloudflare.com
    
    
    yarn wrangler ai-search create my-instance --type web-crawler --source developers.cloudflare.com
    
    
    pnpm wrangler ai-search create my-instance --type web-crawler --source developers.cloudflare.com

**R2 bucket:**

Index documents stored in an [R2 bucket](https://developers.cloudflare.com/ai-search/configuration/data-source/r2/):

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search create my-instance --type r2 --source my-bucket

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search create my-instance --type r2 --source my-bucket
    
    
    yarn wrangler ai-search create my-instance --type r2 --source my-bucket
    
    
    pnpm wrangler ai-search create my-instance --type r2 --source my-bucket

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

If your account does not yet have a [service API token](https://developers.cloudflare.com/ai-search/configuration/indexing/service-api-token/) registered with AI Search, register one first with `cf ai-search tokens create` and pass `--token-id <TOKEN_ID>`, or create your first R2-backed instance in the dashboard.

Wrangler

Wrangler creates and registers a [service API token](https://developers.cloudflare.com/ai-search/configuration/indexing/service-api-token/) automatically if your account does not have one yet.

## 3\. Check indexing status

Check if your content has finished indexing by running the `stats` command:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search stats my-instance

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search stats my-instance
    
    
    yarn wrangler ai-search stats my-instance
    
    
    pnpm wrangler ai-search stats my-instance

## 4\. Test your instance

Once indexing is complete, run a search query against your instance:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    cf ai-search search my-instance "What is Cloudflare?"

Wrangler

npmyarnpnpm
    
    
    npx wrangler ai-search search my-instance --query "What is Cloudflare?"
    
    
    yarn wrangler ai-search search my-instance --query "What is Cloudflare?"
    
    
    pnpm wrangler ai-search search my-instance --query "What is Cloudflare?"

For the full list of available commands, refer to [CLI commands](https://developers.cloudflare.com/ai-search/cli-commands/).

## Add to your application

### [Workers binding](https://developers.cloudflare.com/ai-search/api/search/workers-binding/)

Query AI Search directly from your Workers code.

### [REST API](https://developers.cloudflare.com/ai-search/api/search/rest-api/)

Query AI Search using HTTP requests.

[PreviousWorkers binding](https://developers.cloudflare.com/ai-search/get-started/workers/)[NextDashboard](https://developers.cloudflare.com/ai-search/get-started/dashboard/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ai-search/get-started/cli.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
