---
url: https://developers.cloudflare.com/cf/get-started/first-worker/
title: Deploy your first Worker \u00b7 Cloudflare CLI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:46.774678+00:00
---

# Deploy your first Worker · Cloudflare CLI docs

> Source: https://developers.cloudflare.com/cf/get-started/first-worker/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare CLI](https://developers.cloudflare.com/cf/)
  3. /[Get started](https://developers.cloudflare.com/cf/get-started/)
  4. /Deploy a Worker



# Deploy your first Worker

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you begin1\. Create a project3\. DeployCreate a project without promptsStart from an existing projectNext steps

This guide creates a [Worker](https://developers.cloudflare.com/workers/) with `cf init`, runs it on your machine, and deploys it to your Cloudflare account.

## Before you begin

[Install `cf`](https://developers.cloudflare.com/cf/get-started/) and check the [requirements](https://developers.cloudflare.com/cf/get-started/#requirements). You do not need to sign in until you deploy.

## 1\. Create a project

Create a project in a new directory:
    
    
    cf init my-worker

`cf init` asks which package manager to use, creates the project in `my-worker`, installs its dependencies, and generates types for its bindings. If you leave out the directory, `cf init` asks for one.

Apart from `node_modules` and the lockfile from the install, `cf init` creates these files:

  * my-worker/ 
    * .cloudflare/ 
      * types/ 
        * index.d.ts
    * src/ 
      * index.ts
    * test/ 
      * index.test.ts
    * .gitignore
    * cloudflare.config.ts
    * package.json
    * tsconfig.json
    * vite.config.ts
    * vitest.config.ts



  * `src/index.ts` is the Worker.
  * `cloudflare.config.ts` describes the Worker in TypeScript.
  * `vite.config.ts` adds the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/), which runs your code in the Workers runtime during development and builds it for deployment. The project uses [Vite+ ↗︎](https://viteplus.dev/), which includes Vite and Vitest.
  * `test/index.test.ts` and `vitest.config.ts` run a test against the Worker in the Workers runtime.
  * `package.json` has `dev`, `build`, and `deploy` scripts that run the matching `cf` commands, and `check`, `format`, `test`, and `typecheck` scripts that run Vite+. It lists `cf` and the Cloudflare Vite plugin 2.0 as development dependencies.
  * `.cloudflare/types/index.d.ts` holds generated binding and runtime types. The Vite plugin updates it when you run `cf dev` or `cf build`. The generated `.gitignore` excludes `.cloudflare/`.



With pnpm, `cf init` also writes `pnpm-workspace.yaml`, which approves the build scripts that the project's dependencies need. With Yarn, it writes `.yarnrc.yml`.

The Worker reads a `WORLD` binding and returns a greeting:

src/index.jsjs
    
    
    import { env } from "cloudflare:workers";
    
    export default {
    	fetch() {
    		return new Response(`Hello ${env.WORLD}!`);
    	},
    };

src/index.tsts
    
    
    import { env } from "cloudflare:workers";
    
    export default {
    	fetch() {
    		return new Response(`Hello ${env.WORLD}!`);
    	},
    } satisfies ExportedHandler;

`cloudflare.config.ts` names the Worker, points to its entrypoint, and declares the `WORLD` text binding. The annotations explain each field and builder:

Select a highlighted line to show its type and description below it.

cloudflare.config.ts

Expand allCopy

import { bindings, defineConfig } from "cf/config";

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

name: "my-worker", (name reference)

`name`RequiredLink to name

`name: string`

The name of the Worker.

compatibilityDate: "<COMPATIBILITY_DATE>", (compatibilityDate reference)

`compatibilityDate`RequiredLink to compatibilityDate

`compatibilityDate: string`

The [compatibility date](https://developers.cloudflare.com/workers/configuration/compatibility-dates/) in `yyyy-mm-dd` format. The Worker gets the runtime behavior changes made up to this date.

entrypoint, (entrypoint reference)

`entrypoint`OptionalLink to entrypoint

`entrypoint?: string | WorkerModule`

The Worker's entrypoint module. Import it with the `cf-worker` import attribute so that types are inferred from it, or set its path. Omit it for a Worker that only serves static assets.

env: { (env reference)

`env`OptionalLink to env

`env?: Record<string, Binding | false | null | undefined>`

Bindings on the Worker's `env` object, keyed by name. Create entries with the `bindings` methods, such as `bindings.kv()`. Entries set to `false`, `null`, or `undefined` are omitted, so bindings can be included conditionally. Refer to [Declare bindings](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-bindings).

WORLD: bindings.text("World"), (text reference)

`text`BuilderLink to text

`text<T extends string>(value: T): TextBinding<T>;`

A text [environment variable](https://developers.cloudflare.com/workers/configuration/environment-variables/).

},

},

});

import { bindings, defineConfig } from "cf/config"; import * as entrypoint from "./src/index.ts" with { type: "cf-worker" }; export default defineConfig({ worker: { name: "my-worker", compatibilityDate: "<COMPATIBILITY_DATE>", entrypoint, env: { WORLD: bindings.text("World"), }, }, });

`cf init` sets `compatibilityDate` to a fixed, recent date that ships with your version of `cf`. The `cf-worker` import attribute points the configuration at your Worker module. `cf` reads the module path from it and does not load or run your Worker code.

## 2\. Develop locally

Start the development server:
    
    
    cd my-worker
    cf dev

Open the local URL that `cf dev` prints, by default `http://localhost:5173/`. The Worker responds with `Hello World!`.

Change the response in `src/index.ts`, save the file, and refresh the page. The development server picks up the change without a restart.

`cf dev` passes other options to the development server. For example, to use another port, run `cf dev --port 8788`.

## 3\. Deploy

  1. In the project directory, run the `check` script to regenerate types and check formatting, lint rules, and TypeScript errors:

npmyarnpnpm
         
         npm run check
         
         yarn run check
         
         pnpm run check

To catch floating promises that can leave work unfinished, you can [add `@cloudflare/oxlint-config`](https://developers.cloudflare.com/workers/vite-plugin/vite-plus/#lint-a-worker-with-oxlint) with Vite+ 1.7.0 or later. Run `check` again after setup.

  2. If you have not signed in yet, sign in:
         
         cf auth login

  3. Deploy the Worker:
         
         cf deploy

`cf deploy` builds the project, uploads the Worker, deploys it to your account, and prints the result. If you can access more than one account, `cf` asks which one to use. To learn how to set a default, refer to [Select an account](https://developers.cloudflare.com/cf/get-started/#select-an-account).




To check the build without deploying, run `cf deploy --dry-run`. A dry run makes no API requests, so it works before you sign in.

## Create a project without prompts

In a script or CI job, `cf init` cannot ask questions, so pass the directory. Choose the package manager with `--package-manager`, which accepts `npm`, `pnpm`, `yarn`, or `bun`. Without it, `cf init` uses npm, unless you ran `cf` through another package manager:
    
    
    cf init my-worker --package-manager npm

To skip the installation, add `--no-install`. Then run your package manager's install command in the project before you run `cf dev`.

## Start from an existing project

`cf` can also set up an existing app. In the project directory, install its dependencies, then run `cf init .`:
    
    
    cf init .

`cf` detects the framework and shows the settings it found, including the Worker name, framework, build command, and output directory. After you confirm, `cf` changes the project. For a Vite app, it:

  * Installs `cf` and `@cloudflare/vite-plugin` as development dependencies.
  * Creates a missing `package.json` or `tsconfig.json` and installs required tooling, preserving existing scripts and compiler settings.
  * Adds the Cloudflare plugin to `vite.config.ts`, or creates the file.
  * Creates `cloudflare.config.ts`, with observability turned on.
  * Adds a `deploy` script that runs `cf deploy`.
  * Adds `.wrangler`, `.dev.vars*`, and `.env*` entries to `.gitignore`. In a Git repository without a `.gitignore` file, it creates one.



`cf` does not add `.cloudflare/`, where it writes builds and generated types, to `.gitignore`. Add it yourself:
    
    
    echo ".cloudflare/" >> .gitignore

`cf build` and `cf deploy` run the framework's build command, such as `vite build`, not the `build` script in `package.json`. To keep extra build steps, refer to [How cf runs your project](https://developers.cloudflare.com/cf/projects/#how-cf-runs-your-project).

If you skip `cf init .`, then `cf dev`, `cf build`, and `cf deploy` run the same setup the first time you use them. In CI, they apply the changes without asking, so run `cf init .` locally and commit the result first. For details, refer to [Automatic configuration](https://developers.cloudflare.com/cf/projects/#automatic-configuration).

`cf` detects plain Vite apps and frameworks such as Astro, React Router, and SvelteKit. For automatic configuration with Astro, use Astro 7 or later.

Wrangler projects

In a project that has a `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml` file without `cloudflare.config.ts`, `cf init .`, `cf dev`, `cf build`, and `cf deploy` detect the Wrangler file and offer to run `cf migrate` in a terminal, or stop without changing files when declined, when multiple Wrangler configs exist, or in CI. To convert a Wrangler project directly, run `cf migrate`. Refer to [Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/).

## Next steps

  * Add storage, queues, or other resources with [bindings](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-bindings).
  * Route traffic to your Worker with [triggers](https://developers.cloudflare.com/cf/projects/cloudflare-config/#declare-triggers).
  * Learn how `cf` develops, builds, and deploys projects in [Develop, build, and deploy](https://developers.cloudflare.com/cf/projects/).
  * Explore every configuration option in the [configuration explorer](https://developers.cloudflare.com/cf/projects/config-explorer/).



[PreviousInstall and sign in](https://developers.cloudflare.com/cf/get-started/)[NextManage resources](https://developers.cloudflare.com/cf/get-started/resources/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cf/get-started/first-worker.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
