---
url: https://developers.cloudflare.com/cf/wrangler/reference/
title: Wrangler to cf reference \u00b7 Cloudflare CLI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:53.796195+00:00
---

# Wrangler to cf reference · Cloudflare CLI docs

> Source: https://developers.cloudflare.com/cf/wrangler/reference/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare CLI](https://developers.cloudflare.com/cf/)
  3. /[Coming from Wrangler](https://developers.cloudflare.com/cf/wrangler/)
  4. /Command and config mapping



# Wrangler to cf reference

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCommands SecretsConfiguration fieldsBuild settingsConvert environments to modesConvert Durable Object migrationsComplete example

`cf migrate` converts a Wrangler project to `cf` for you. It writes `cloudflare.config.ts` from the Wrangler configuration file, adds `cf` to the project, and lists the items that you finish by hand. Start with [Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/), then use this page to understand what `cf migrate` changed or to finish a conversion by hand.

## Commands

Most Wrangler commands have a `cf` equivalent, although the command name and arguments can differ. For example, Worker versions and deployments are under `cf workers versions` and `cf workers deployments`, `wrangler secret put` is `cf workers secrets update`, and `wrangler tail <WORKER_NAME>` is `cf observability tail --worker <WORKER_NAME>`. `cf observability tail` streams events from [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/), so turn on Workers Logs for the Worker first.

To find the `cf` command for a task, use any of the following:

  * **Search** : describe the task to `cf cli search`, then inspect the match with `cf schema`:
        
        cf cli search "create a D1 database"
        cf schema d1 create

  * **Help** : add `--help` to a command group, such as `cf d1 --help`, to list its commands and options.

  * **Coding agent** : ask your agent for the `cf` equivalent of a Wrangler command. To set up your agent, refer to [Use cf with coding agents](https://developers.cloudflare.com/cf/agents/).




Resource commands in `cf` take the identifiers that the Cloudflare API expects, such as a D1 database ID rather than its name. They act on remote resources. `--local` works only for a few resources that local development provides, such as KV keys, D1 through `cf d1 raw`, `cf d1 migrations list`, and `cf d1 migrations apply`, and R2 objects. For the full list, refer to [Local resource data](https://developers.cloudflare.com/cf/projects/#local-resource-data). Commands without a local equivalent, such as `cf d1 query`, return an error.

### Secrets

The `wrangler secret` commands are under `cf workers secrets` in `cf`. To add or change a single secret, use `update` where you used `put` in Wrangler, and pass the Worker name with `--worker`:
    
    
    cf workers secrets update <SECRET_NAME> --worker <WORKER_NAME>

In a terminal, `cf` asks you to choose the secret type and then to enter the value, which it masks as you type. In CI or a script, pass `--type secret_text` and pipe the value through standard input:
    
    
    echo "$SECRET_VALUE" | cf workers secrets update <SECRET_NAME> --worker <WORKER_NAME> --type secret_text

The group also has `list`, `get`, `delete`, and `bulk-edit` commands. Run `cf workers secrets --help` to see their options. To upload secrets with a new Worker version instead, pass `--secrets-file <PATH>` to `cf deploy` or `cf workers versions create`.

## Configuration fields

`cf migrate` converts Wrangler fields as the following table shows. Worker settings go under `worker` in `cloudflare.config.ts`, and bindings go under `worker.env`. A required item is a follow-up that you resolve by hand, as described in [Resolve follow-up items](https://developers.cloudflare.com/cf/wrangler/migrate/#resolve-follow-up-items).

Wrangler field | `cloudflare.config.ts` | Notes  
---|---|---  
`name` | `worker.name` | —  
`main` | `worker.entrypoint` | Written as a string path. You can replace it with a `cf-worker` import.  
`compatibility_date` | `worker.compatibilityDate` | —  
`compatibility_flags` | `worker.compatibilityFlags` | —  
`account_id` | `accountId` | Top level  
`compliance_region` | `complianceRegion` | Top level. `fedramp_high` becomes `fedramp-high`.  
`vars` | `bindings.text()` or `bindings.json()` | Strings use `text()`. Other values use `json()`.  
`secrets.required` | `bindings.secret()` | —  
KV, D1, R2, Hyperdrive, and other bindings | The matching `bindings` builder | Preview resource fields are a required item.  
`federated_credentials` | `bindings.federatedCredential({ provider, ... })` | Pass `provider`. Keys become camelCase, such as `roleArn` and `workloadIdentityProvider`.  
`oidc_tokens` | `bindings.oidcToken({ audience, alg })` | —  
`services` | `bindings.worker({ worker })` | A legacy service environment is a required item.  
`queues.producers` | `bindings.queue({ name })` | —  
`queues.consumers` | `triggers.queue({ name })` | Consumer settings become camelCase options, such as `maxBatchSize`.  
Hyperdrive `localConnectionString` | `dev: { connectionString }` on `bindings.hyperdrive()` | —  
`remote: true` on a binding | `dev: { remote: true }` | —  
`routes` with `zone_name` | `triggers.fetch({ pattern, zone })` | —  
`routes` with `zone_id` | `triggers.fetch({ pattern, zone })` | Required item. `zone` accepts a zone name or a zone ID.  
`routes` with `custom_domain: true` | `worker.domains` | —  
`triggers.crons` | `triggers.scheduled({ schedule })` | —  
`durable_objects.bindings` | `bindings.durableObject({ worker, exportName })` | Required item. Review each binding.  
`migrations` | `worker.exports` | Not converted. Refer to Convert Durable Object migrations.  
`workflows` | `bindings.workflow()` and `exports.workflow()` | Required item. Refer to [Workflows](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-exports).  
`containers` | `defineContainer()` in top-level `containers` | Required item. Refer to [Containers](https://developers.cloudflare.com/cf/projects/cloudflare-config/#attach-a-container).  
`assets.binding` | `bindings.assets()` | —  
`assets.html_handling`, `not_found_handling`, `run_worker_first` | `worker.assets` | Keys become camelCase, such as `notFoundHandling`.  
`assets.directory` | Build settings | Refer to Build settings.  
`observability` | `worker.observability` | Keys become camelCase, such as `headSamplingRate`.  
`limits` | `worker.limits` | Keys become camelCase, such as `cpuMs`.  
`placement` | `worker.placement` | —  
`tail_consumers` | `worker.tailConsumers` | —  
`workers_dev` | `worker.workersDev` | —  
`preview_urls` | `worker.previewUrls` | —  
`env.<NAME>` | A `case` in `switch (ctx.mode)` | Refer to Convert environments to modes.  
`previews` | A branch on `ctx.isPreview` | Required item. Review the branch.  
`site` | — | Not supported. Move the site to [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/).  
D1 `migrations_dir`, `migrations_pattern`, `migrations_table` | — | Pass `--dir`, `--pattern`, and `--table` to `cf d1 migrations apply`.  
`build`, `minify`, `alias`, and other build fields | Build settings | Refer to Build settings.  
  
For every field and builder, refer to [Programmatic configuration](https://developers.cloudflare.com/cf/projects/cloudflare-config/) and the [Configuration explorer](https://developers.cloudflare.com/cf/projects/config-explorer/).

## Build settings

Build settings do not go in `cloudflare.config.ts`. Where they go depends on the bundler:

Wrangler field | Vite bundler: `vite.config.ts` | Wrangler bundler: `wrangler.config.ts`  
---|---|---  
`alias` | `resolve.alias` | `alias`  
`define` | `define` | `define`  
`minify` | `build.minify` | `minify`  
`upload_source_maps` | `build.sourcemap` in the Worker's Vite environment | `uploadSourceMaps`  
`assets.directory` | `publicDir` | `assetsDirectory`  
`build` | Run the command yourself before `cf build` | `build`, with camelCase keys  
`dev` | `server` options | `dev`, with camelCase keys  
`rules`, `tsconfig`, `no_bundle`, `find_additional_modules`, `base_dir`, `preserve_file_names` | Not used. Vite handles module resolution and bundling. | camelCase keys, such as `noBundle` and `baseDir`  
  
With the Wrangler bundler, `cf migrate` writes these settings to `wrangler.config.ts` for you and adds `types: { generate: false }`. With the Vite bundler, it lists the fields in a required item for you to move. `wrangler.config.ts` is experimental and can change.

## Convert environments to modes

Wrangler environments inherit some top-level fields. `cloudflare.config.ts` does not merge environments. It returns one complete configuration for each mode instead. `cf migrate` writes a `switch (ctx.mode)` statement with one `case` for each environment. For the generated shape, refer to [Environments](https://developers.cloudflare.com/cf/wrangler/migrate/#environments).

Replace `--env <NAME>` with `--mode <NAME>` on project commands, such as `cf dev`, `cf build`, `cf deploy`, `cf workers versions create`, and `cf workers triggers deploy`.

Without `--mode`, the mode depends on the command and the bundler:

Command | Vite bundler | Wrangler bundler  
---|---|---  
`cf dev` | `development` | `undefined`  
`cf build` and `cf deploy` | `production` | `undefined`  
API commands, such as `cf d1 list` | `undefined` | `undefined`  
  
API commands evaluate `cloudflare.config.ts` only to read `accountId` and `complianceRegion`. If `accountId` depends on the mode, a Vite build and an API command can resolve different accounts. Keep `accountId` independent of the mode, or pass the same `--mode` to every command.

For more information, refer to [Modes](https://developers.cloudflare.com/cf/projects/#modes).

## Convert Durable Object migrations

`worker.exports` replaces the ordered `migrations` history. `cf migrate` does not convert it.

On the first deployment that switches from `migrations` to `worker.exports`, declare every class whose namespace is live today. Use `storage: "sqlite"` or `storage: "legacy-kv"` to match its existing storage.

Do not copy the full migration history. Omit rename and delete operations that have already been applied. If you add them, they become stale tombstones that the deployment reports as safe to remove.

Add a tombstone only for a lifecycle change that has not been applied yet:

Select a highlighted line to show its type and description below it.

cloudflare.config.ts

Expand allCopy

import { defineConfig, exports } from "cf/config";

import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({ (defineConfig reference)

`defineConfig`FunctionLink to defineConfig

`defineConfig<T extends ConfigInput<CloudflareConfig>>(config: T): T;`

Defines the default export of `cloudflare.config.ts`. Pass a configuration object, a promise that resolves to one, or a function that receives the config context (`isPreview` and `mode`) and returns either.

Options (4)

`accountId?: string`
    The ID of the Cloudflare account to use. The `CLOUDFLARE_ACCOUNT_ID` environment variable takes precedence, but a deploy fails if they differ.

`complianceRegion?: "public" | "fedramp-high"`
    The compliance region to use for API requests. The `CLOUDFLARE_COMPLIANCE_REGION` environment variable takes precedence.

`worker?: ConfigInput<WorkerConfig>`
    The project's Worker.

`containers?: ConfigInput<ContainerConfig>[]`
    The project's [Container](https://developers.cloudflare.com/containers/) applications. Link each one to a Durable Object with the `container` option of `exports.durableObject()`.

worker: { (worker reference)

`worker`OptionalLink to worker

`worker?: ConfigInput<WorkerConfig>`

The project's Worker.

name: "orders-api", (name reference)

`name`RequiredLink to name

`name: string`

The name of the Worker.

entrypoint, (entrypoint reference)

`entrypoint`OptionalLink to entrypoint

`entrypoint?: string | WorkerModule`

The Worker's entrypoint module. Import it with the `cf-worker` import attribute so that types are inferred from it, or set its path. Omit it for a Worker that only serves static assets.

compatibilityDate: "2026-08-24", (compatibilityDate reference)

`compatibilityDate`RequiredLink to compatibilityDate

`compatibilityDate: string`

The [compatibility date](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) in `yyyy-mm-dd` format. The Worker gets the runtime behavior changes made up to this date.

exports: { (exports reference)

`exports`OptionalLink to exports

`exports?: Record<string, Export>`

Settings for the Worker's exports, keyed by export name: `default` or the name of an exported class. Create entries with `exports.worker()`, `exports.durableObject()`, or `exports.workflow()`. Refer to [Declare exports](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-exports).

Counter: exports.durableObject({ storage: "sqlite" }), (durableObject, storage reference)

`durableObject`BuilderLink to durableObject

`durableObject<TContainer extends ContainerDefinition | undefined = undefined>(options: DurableObjectCreatedExportOptions<TContainer>): DurableObjectCreatedExport<TContainer>;`

A [Durable Object](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/#define-a-durable-object-class) class that the Worker exports.

Options (4)

`state?: "created"`
    The lifecycle state of the class.

`storage: "sqlite"`
    The SQLite storage backend, recommended for new classes.

`container?: TContainer`
    The Container application to attach to the Durable Object, from `defineContainer()`.

`storage: "legacy-kv"`
    The key-value storage backend, for namespaces that already use it.

`storage`RequiredLink to storage

`storage: "sqlite" | "legacy-kv"`

The SQLite storage backend, recommended for new classes. The key-value storage backend, for namespaces that already use it.

OldCounter: exports.durableObject({ (durableObject reference)

`durableObject`BuilderLink to durableObject

`durableObject(options: DurableObjectRenamedExportOptions): DurableObjectRenamedExport;`

A Durable Object class [renamed](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/#rename-a-durable-object-class) to the live class named by `renamedTo`.

Options (2)

`state: "renamed"`
    The lifecycle state of the class.

`renamedTo: string`
    The new name of the class, which must have a live entry in `exports`.

state: "renamed", (state reference)

`state`RequiredLink to state

`state: "renamed"`

The lifecycle state of the class.

renamedTo: "Counter", (renamedTo reference)

`renamedTo`RequiredLink to renamedTo

`renamedTo: string`

The new name of the class, which must have a live entry in `exports`.

}),

UnusedCounter: exports.durableObject({ state: "deleted" }), (durableObject, state reference)

`durableObject`BuilderLink to durableObject

`durableObject(options: DurableObjectDeletedExportOptions): DurableObjectDeletedExport;`

A deleted Durable Object class, whose namespace and data are [permanently deleted](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/#delete-a-durable-object-class).

Options (1)

`state: "deleted"`
    The lifecycle state of the class.

`state`RequiredLink to state

`state: "deleted"`

The lifecycle state of the class.

},

},

});

import { defineConfig, exports } from "cf/config"; import * as entrypoint from "./src/index.ts" with { type: "cf-worker" }; export default defineConfig({ worker: { name: "orders-api", entrypoint, compatibilityDate: "2026-08-24", exports: { Counter: exports.durableObject({ storage: "sqlite" }), OldCounter: exports.durableObject({ state: "renamed", renamedTo: "Counter", }), UnusedCounter: exports.durableObject({ state: "deleted" }), }, }, });

Keep a tombstone until a deployment response reports that it is stale, then remove it. Use `cf deploy`, rather than a version upload, for a version that creates, deletes, renames, or transfers a Durable Object class. You cannot roll back a Durable Object lifecycle change to a version from before the change.

For transfers between Workers and the full list of states, refer to [Manage Durable Object lifecycle](https://developers.cloudflare.com/cf/projects/cloudflare-config/#manage-durable-object-lifecycle).

For isolated Durable Objects in Previews, use [`ctx.exports` with `cf` configuration](https://developers.cloudflare.com/workers/previews/resources/#use-cf-configuration). A named `bindings.durableObject()` binding targets the deployed Worker.

## Complete example

This example finishes the migration of `orders-api`, the Worker used in [Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/). It has a D1 database, a queue, a cron trigger, a route, and a Durable Object. After `cf migrate` and the follow-up steps, `cloudflare.config.ts` is:

Select a highlighted line to show its type and description below it.

cloudflare.config.ts

Expand allCopy

import { bindings, defineConfig, exports, triggers } from "cf/config";

import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

type Job = { orderId: string };

export default defineConfig({ (defineConfig reference)

`defineConfig`FunctionLink to defineConfig

`defineConfig<T extends ConfigInput<CloudflareConfig>>(config: T): T;`

Defines the default export of `cloudflare.config.ts`. Pass a configuration object, a promise that resolves to one, or a function that receives the config context (`isPreview` and `mode`) and returns either.

Options (4)

`accountId?: string`
    The ID of the Cloudflare account to use. The `CLOUDFLARE_ACCOUNT_ID` environment variable takes precedence, but a deploy fails if they differ.

`complianceRegion?: "public" | "fedramp-high"`
    The compliance region to use for API requests. The `CLOUDFLARE_COMPLIANCE_REGION` environment variable takes precedence.

`worker?: ConfigInput<WorkerConfig>`
    The project's Worker.

`containers?: ConfigInput<ContainerConfig>[]`
    The project's [Container](https://developers.cloudflare.com/containers/) applications. Link each one to a Durable Object with the `container` option of `exports.durableObject()`.

accountId: "<ACCOUNT_ID>", (accountId reference)

`accountId`OptionalLink to accountId

`accountId?: string`

The ID of the Cloudflare account to use. The `CLOUDFLARE_ACCOUNT_ID` environment variable takes precedence, but a deploy fails if they differ.

worker: { (worker reference)

`worker`OptionalLink to worker

`worker?: ConfigInput<WorkerConfig>`

The project's Worker.

name: "orders-api", (name reference)

`name`RequiredLink to name

`name: string`

The name of the Worker.

entrypoint, (entrypoint reference)

`entrypoint`OptionalLink to entrypoint

`entrypoint?: string | WorkerModule`

The Worker's entrypoint module. Import it with the `cf-worker` import attribute so that types are inferred from it, or set its path. Omit it for a Worker that only serves static assets.

compatibilityDate: "2026-08-24", (compatibilityDate reference)

`compatibilityDate`RequiredLink to compatibilityDate

`compatibilityDate: string`

The [compatibility date](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) in `yyyy-mm-dd` format. The Worker gets the runtime behavior changes made up to this date.

compatibilityFlags: ["nodejs_compat"], (compatibilityFlags reference)

`compatibilityFlags`OptionalLink to compatibilityFlags

`compatibilityFlags?: string[]`

[Compatibility flags](https://developers.cloudflare.com/workers/configuration/compatibility-flags/) that turn individual runtime behavior changes on or off, regardless of `compatibilityDate`.

env: { (env reference)

`env`OptionalLink to env

`env?: Record<string, Binding | false | null | undefined>`

Bindings on the Worker's `env` object, keyed by name. Create entries with the `bindings` methods, such as `bindings.kv()`. Entries set to `false`, `null`, or `undefined` are omitted, so bindings can be included conditionally. Refer to [Declare bindings](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-bindings).

ENVIRONMENT: bindings.text("production"), (text reference)

`text`BuilderLink to text

`text<T extends string>(value: T): TextBinding<T>;`

A text [environment variable](https://developers.cloudflare.com/workers/configuration/environment-variables/).

DB: bindings.d1({ (d1 reference)

`d1`BuilderLink to d1

`d1(options?: D1BindingOptions): D1Binding;`

A binding to a [D1 database](https://developers.cloudflare.com/d1/worker-api/).

Options (4)

`id?: string`
    The ID of the database.

`name?: string`
    The name of the database.

`jurisdiction?: string`
    The jurisdiction that an automatically provisioned database is created in.

`dev?: BindingDevOptions`
    Options that only apply during local development.

name: "orders-db", (name reference)

`name`OptionalLink to name

`name?: string`

The name of the database.

id: "<DATABASE_ID>", (id reference)

`id`OptionalLink to id

`id?: string`

The ID of the database.

}),

JOBS: bindings.queue<Job>({ name: "orders-jobs" }), (queue, name reference)

`queue`BuilderLink to queue

`queue<TBody = unknown>(options?: QueueBindingOptions): TypedQueueBinding<TBody>;`

A producer binding to a [queue](https://developers.cloudflare.com/queues/configuration/javascript-apis/).

Options (3)

`name?: string`
    The name of the queue.

`deliveryDelay?: number`
    The number of seconds to wait before delivering a message.

`dev?: BindingDevOptions`
    Options that only apply during local development.

`name`OptionalLink to name

`name?: string`

The name of the queue.

COUNTERS: bindings.durableObject({ (durableObject reference)

`durableObject`BuilderLink to durableObject

`durableObject<TWorker extends WorkerReference, TExportName extends DurableObjectExportName<TWorker>>(options: DurableObjectBindingOptions<TWorker, TExportName>): DurableObjectBinding<TWorker, NoInfer<TExportName>>;`

A binding to a [Durable Object](https://developers.cloudflare.com/durable-objects/api/) class.

Options (2)

`worker: TWorker`
    The name or definition of the Worker that exports the class. Pass the definition for typed bindings. For this Worker's own exports, use `ctx.exports` instead.

`exportName: TExportName`
    The exported class name of the Durable Object.

worker: "orders-api", (worker reference)

`worker`RequiredLink to worker

`worker: TWorker`

The name or definition of the Worker that exports the class. Pass the definition for typed bindings. For this Worker's own exports, use `ctx.exports` instead.

exportName: "Counter", (exportName reference)

`exportName`RequiredLink to exportName

`exportName: TExportName`

The exported class name of the Durable Object.

}),

},

exports: { (exports reference)

`exports`OptionalLink to exports

`exports?: Record<string, Export>`

Settings for the Worker's exports, keyed by export name: `default` or the name of an exported class. Create entries with `exports.worker()`, `exports.durableObject()`, or `exports.workflow()`. Refer to [Declare exports](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-exports).

Counter: exports.durableObject({ storage: "sqlite" }), (durableObject, storage reference)

`durableObject`BuilderLink to durableObject

`durableObject<TContainer extends ContainerDefinition | undefined = undefined>(options: DurableObjectCreatedExportOptions<TContainer>): DurableObjectCreatedExport<TContainer>;`

A [Durable Object](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/#define-a-durable-object-class) class that the Worker exports.

Options (4)

`state?: "created"`
    The lifecycle state of the class.

`storage: "sqlite"`
    The SQLite storage backend, recommended for new classes.

`container?: TContainer`
    The Container application to attach to the Durable Object, from `defineContainer()`.

`storage: "legacy-kv"`
    The key-value storage backend, for namespaces that already use it.

`storage`RequiredLink to storage

`storage: "sqlite" | "legacy-kv"`

The SQLite storage backend, recommended for new classes. The key-value storage backend, for namespaces that already use it.

},

triggers: [ (triggers reference)

`triggers`OptionalLink to triggers

`triggers?: Trigger[]`

Event triggers that invoke the Worker: fetch routes, queue consumers, cron schedules, Email Routing addresses, and raw sockets. Create entries with `triggers.fetch()`, `triggers.queue()`, `triggers.scheduled()`, `triggers.email()`, or `triggers.connect()`. Refer to [Declare triggers](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-triggers).

triggers.fetch({ (fetch reference)

`fetch`BuilderLink to fetch

`fetch(options: FetchTriggerOptions): FetchTrigger;`

A trigger that invokes the Worker's `fetch()` handler for requests that match a [route](https://developers.cloudflare.com/workers/configuration/routing/routes/).

Options (2)

`pattern: string`
    The [route](https://developers.cloudflare.com/workers/configuration/routing/routes/) pattern, such as `"example.com/*"`.

`zone?: string`
    The name or ID of the zone that the pattern belongs to. Required when the pattern is ambiguous.

pattern: "api.example.com/*", (pattern reference)

`pattern`RequiredLink to pattern

`pattern: string`

The [route](https://developers.cloudflare.com/workers/configuration/routing/routes/) pattern, such as `"example.com/*"`.

zone: "example.com", (zone reference)

`zone`OptionalLink to zone

`zone?: string`

The name or ID of the zone that the pattern belongs to. Required when the pattern is ambiguous.

}),

triggers.queue({ name: "orders-jobs", maxBatchSize: 10 }), (queue, name, maxBatchSize reference)

`queue`BuilderLink to queue

`queue(options: QueueConsumerTriggerOptions): QueueConsumerTrigger;`

A trigger that invokes the Worker's `queue()` handler when messages arrive on a [queue](https://developers.cloudflare.com/queues/).

Options (8)

`name: string`
    The name of the queue to consume.

`deadLetterQueue?: string`
    The name of the [dead letter queue](https://developers.cloudflare.com/queues/configuration/dead-letter-queues/) for messages that fail to be consumed.

`maxBatchSize?: number`
    The maximum number of messages per batch.

`maxBatchTimeout?: number`
    The maximum number of seconds to wait to fill a batch with messages.

`maxConcurrency?: number`
    The maximum number of concurrent consumer invocations. If unset, the consumer scales to keep up with the message backlog. Refer to [Consumer concurrency](https://developers.cloudflare.com/queues/configuration/consumer-concurrency/).

`maxRetries?: number`
    The maximum number of retries for each message.

`retryDelay?: number`
    The number of seconds to wait before retrying a message.

`visibilityTimeoutMs?: number`
    The number of milliseconds before pulled messages become visible again.

`name`RequiredLink to name

`name: string`

The name of the queue to consume.

`maxBatchSize`OptionalLink to maxBatchSize

`maxBatchSize?: number`

The maximum number of messages per batch.

triggers.scheduled({ schedule: "0 * * * *" }), (scheduled, schedule reference)

`scheduled`BuilderLink to scheduled

`scheduled(options: ScheduledTriggerOptions): ScheduledTrigger;`

A trigger that invokes the Worker's `scheduled()` handler on a [cron schedule](https://developers.cloudflare.com/workers/configuration/cron-triggers/).

Options (1)

`schedule: string`
    The [cron expression](https://developers.cloudflare.com/workers/configuration/cron-triggers/#supported-cron-expressions) that sets the schedule, such as `"0 * * * *"`.

`schedule`RequiredLink to schedule

`schedule: string`

The [cron expression](https://developers.cloudflare.com/workers/configuration/cron-triggers/#supported-cron-expressions) that sets the schedule, such as `"0 * * * *"`.

],

},

});

import { bindings, defineConfig, exports, triggers } from "cf/config"; import * as entrypoint from "./src/index.ts" with { type: "cf-worker" }; type Job = { orderId: string }; export default defineConfig({ accountId: "<ACCOUNT_ID>", worker: { name: "orders-api", entrypoint, compatibilityDate: "2026-08-24", compatibilityFlags: ["nodejs_compat"], env: { ENVIRONMENT: bindings.text("production"), DB: bindings.d1({ name: "orders-db", id: "<DATABASE_ID>", }), JOBS: bindings.queue<Job>({ name: "orders-jobs" }), COUNTERS: bindings.durableObject({ worker: "orders-api", exportName: "Counter", }), }, exports: { Counter: exports.durableObject({ storage: "sqlite" }), }, triggers: [ triggers.fetch({ pattern: "api.example.com/*", zone: "example.com", }), triggers.queue({ name: "orders-jobs", maxBatchSize: 10 }), triggers.scheduled({ schedule: "0 * * * *" }), ], }, });

Compared with the file that `cf migrate` generates, the finished file:

  * Imports the entrypoint with the `cf-worker` attribute instead of a string path, so the Worker module exports are typed.
  * Declares the `Counter` class under `exports`, replacing the `migrations` history.
  * Types the queue messages with `bindings.queue<Job>()`.
  * Has no `TODO(@cloudflare)` comments or `throw` statement.



To see the generated file, refer to [Read the output](https://developers.cloudflare.com/cf/wrangler/migrate/#read-the-output).

[PreviousMigrate a project](https://developers.cloudflare.com/cf/wrangler/migrate/)[NextDevelop and deploy](https://developers.cloudflare.com/cf/projects/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cf/wrangler/reference.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
