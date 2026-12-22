---
url: https://developers.cloudflare.com/workers/versions-and-deployments/deployment-management/
title: Deployment management \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:23.434548+00:00
---

# Deployment management · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/versions-and-deployments/deployment-management/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Versions & deployments](https://developers.cloudflare.com/workers/versions-and-deployments/)
  4. /Deployment management



# Deployment management

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUpload a version without deploying Via Wrangler Via the Cloudflare dashboardDeploy an uploaded version Via Wrangler Via the Cloudflare dashboard Via Infrastructure as CodeIn-flight requests Storage changesLimits Deployments limit First upload Service worker syntax Durable Object migrations

By default, these operations create a version and deploy it to 100% of traffic:

  * [`wrangler deploy`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#deploy)
  * [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)
  * The [Workers Script Upload API](https://developers.cloudflare.com/api/resources/workers/subresources/scripts/methods/update/)



You can upload a version without deploying it. This allows you to choose when to send traffic to it.

Deployment changes take up to a few seconds to reach every location on the network. Deploying to 100% of traffic does not make every location switch at once. A browser's HTML and asset requests can still use different versions. Refer to [Version skew and static assets](https://developers.cloudflare.com/workers/versions-and-deployments/version-skew/).

## Upload a version without deploying

### Via Wrangler

Use the [`wrangler versions upload`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#versions-upload) command:

npmyarnpnpm
    
    
    npx wrangler versions upload
    
    
    yarn wrangler versions upload
    
    
    pnpm wrangler versions upload

Note

Wrangler versions before 3.73.0 require you to specify a `--x-versions` flag.

Note

To apply changes to a Worker's triggers ([routes, domains](https://developers.cloudflare.com/workers/configuration/routing/), or [cron triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/)), use the [`wrangler triggers deploy`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#triggers-deploy) command.

### Via the Cloudflare dashboard

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Worker > **Edit code**.

  3. Make your changes, then select the **down arrow** next to **Deploy** > **Save**.




Note

New versions are not created when you make changes to [resources connected to your Worker](https://developers.cloudflare.com/workers/runtime-apis/bindings/). For example, if two Workers (Worker A and Worker B) are connected via a [service binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/), changing the code of Worker B will not create a new version of Worker A. Changes to the service binding configuration (such as deleting the binding or updating the [environment](https://developers.cloudflare.com/workers/wrangler/environments/) it points to) on Worker A will also not create a new version of Worker B.

## Deploy an uploaded version

Once you have uploaded a version, you can create a deployment that routes traffic to it.

Uploading a version does not add it to a deployment. To test it on your production hostname with a [version override](https://developers.cloudflare.com/workers/versions-and-deployments/version-overrides/), add it to the deployment. You can set it to 0% of traffic. You can also turn on a [Version URL](https://developers.cloudflare.com/workers/versions-and-deployments/version-urls/) to access the uploaded version separately.

### Via Wrangler

Use the [`wrangler versions deploy`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#versions-deploy) command and follow the interactive prompts to select the version and set it to 100%:

npmyarnpnpm
    
    
    npx wrangler versions deploy
    
    
    yarn wrangler versions deploy
    
    
    pnpm wrangler versions deploy

You can also set the traffic percentage to less than 100% to start a [gradual deployment](https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/).

### Via the Cloudflare dashboard

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Worker > **Deployments**.

  3. Select **Promote deployment** and choose the version you want to deploy.




### Via Infrastructure as Code

You can also create versions and deployments directly with the API, library SDKs, and Terraform. Refer to [Infrastructure as Code](https://developers.cloudflare.com/workers/platform/infrastructure-as-code/) for examples.

## In-flight requests

A deployment changes which versions receive new requests. Requests already executing can continue running the version that accepted them. Deploying new code does not update code in an invocation that has already started.

Even at 100% rollout, a successful deployment does not confirm that earlier invocations or their external operations have completed. If a release requires earlier work to finish, coordinate that in your application before making incompatible data or configuration changes.

Existing requests remain subject to the [invocation duration rules](https://developers.cloudflare.com/workers/platform/limits/#duration) and [`ctx.waitUntil()` limits](https://developers.cloudflare.com/workers/runtime-apis/context/#waituntil). The grace period for [Workers runtime updates](https://developers.cloudflare.com/workers/platform/limits/#runtime-updates) applies when Cloudflare updates the runtime, rather than when you deploy your code.

Durable Objects have separate [code update behavior](https://developers.cloudflare.com/durable-objects/deployments/durable-objects-code-updates/).

### Storage changes

Add the new schema or storage location without breaking the old version. Keep reads and writes compatible with both versions while you copy the data. Verify the new data before relying on it.

If both versions cannot safely share storage, stop new work on every affected path, including background jobs and direct clients. Confirm that in-flight operations have finished before making the change. Resume work only with versions that support the change.

Before removing the old schema or storage location, confirm that in-flight writes to it have finished and no readers or writers still need it. Keep a rollback version that works without it. A [Worker rollback](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/) does not undo storage changes.

For D1, use [migrations](https://developers.cloudflare.com/d1/reference/migrations/) to change the database schema. If you only need to rename a field in your API, map the new field name to the existing column instead.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Test the migration locally with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) before changing the production schema. Run `cf d1 migrations apply <DATABASE_ID> --local` with the database UUID, not the binding name from [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/). Without `--local`, `cf` targets the remote database.

Wrangler

Run `wrangler d1 migrations apply <DATABASE_NAME> --local` to test the migration locally before changing the production schema.

For R2 objects that you never overwrite or delete, deploy readers that check the new bucket first. Fall back to the old bucket only when the object is missing, not on other read errors. Once all readers can use both buckets, send new writes to the new bucket.

After writes to the old bucket have finished, use [Super Slurper](https://developers.cloudflare.com/r2/data-migration/super-slurper/) to copy the remaining objects with **Overwrite files?** set to **Skip**. Verify the destination before removing the fallback.

If you overwrite or delete objects, pause writes and deletes during the move or use a migration that reconciles new objects, overwrites, and deletes.

## Limits

### Deployments limit

You can only create a deployment with the last 100 uploaded versions of your Worker.

### First upload

You must use [C3](https://developers.cloudflare.com/workers/get-started/guide/#1-create-a-new-worker-project) or [`wrangler deploy`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#deploy) the first time you create a new Workers project. Using [`wrangler versions upload`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#versions-upload) the first time you upload a Worker will fail.

### Service worker syntax

Service worker syntax is not supported for versions that are uploaded through [`wrangler versions upload`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#versions-upload). You must use ES modules format.

Refer to [Migrate from Service Workers to ES modules](https://developers.cloudflare.com/workers/reference/migrate-to-module-workers/#advantages-of-migrating) to learn how to migrate your Workers from the service worker format to the ES modules format.

### Durable Object migrations

Uploading a version that changes Durable Object class lifecycle is not supported. This applies to both the declarative [`exports`](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/) field and the legacy [`migrations`](https://developers.cloudflare.com/durable-objects/reference/durable-object-class-migrations-legacy/) array - any change that creates, deletes, renames, or transfers a Durable Object class must be applied through [`wrangler deploy`](https://developers.cloudflare.com/workers/wrangler/commands/workers/#deploy).

[PreviousOverview](https://developers.cloudflare.com/workers/versions-and-deployments/)[NextOverview](https://developers.cloudflare.com/workers/versions-and-deployments/gradual-deployments/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/versions-and-deployments/deployment-management.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
