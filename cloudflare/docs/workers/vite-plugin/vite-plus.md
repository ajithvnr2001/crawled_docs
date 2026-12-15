---
url: https://developers.cloudflare.com/workers/vite-plugin/vite-plus/
title: Vite+ on Workers \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:46.969341+00:00
---

# Vite+ on Workers · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/vite-plugin/vite-plus/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/)
  4. /Vite+ on Workers



# Vite+ on Workers

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewStart a new projectLint a Worker with OxlintAdopt Vite+ in an existing project

[Vite+ ↗︎](https://viteplus.dev/) combines Vite with formatting, linting, type checking, and testing. Use Vite+ with the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/) for new Workers and supported Vite-based apps.

The plugin runs your Worker code in the Workers runtime during development. Vite+ provides the project toolchain through the `vp` command.

## Start a new project

To create a standalone Worker with `cf init`, follow [Deploy your first Worker](https://developers.cloudflare.com/cf/get-started/first-worker/). Use the generated Vite+ scripts for checks, formatting, and tests alongside `cf dev`, `cf build`, and `cf deploy`.

For a framework application, start with the appropriate [framework guide](https://developers.cloudflare.com/workers/framework-guides/). Preserve framework-specific build steps when adopting Vite+.

## Lint a Worker with Oxlint

After a Worker returns a response, the runtime can cancel work started by a [floating promise](https://developers.cloudflare.com/workers/best-practices/#always-await-or-waituntil-your-promises). To catch floating promises before deployment, use [`@cloudflare/oxlint-config` ↗︎](https://github.com/cloudflare/oxlint-config#vite), a preset designed for Workers projects.

This integration requires Vite+ 1.7.0 or later. Check the `vite-plus` version in `package.json` first. If your project already has a linter, you can keep it and enable `no-floating-promises` instead.

  1. Install the preset as a development dependency. Vite+ includes Oxlint.

npmyarnpnpmbun
         
         npm i -D @cloudflare/oxlint-config
         
         yarn add -D @cloudflare/oxlint-config
         
         pnpm add -D @cloudflare/oxlint-config
         
         bun add -d @cloudflare/oxlint-config

  2. In the root `vite.config.ts`, extend the preset under `lint`. Keep your existing plugins and other project settings.

  3. Run `vp lint` from the project root:

npmyarnpnpm
         
         npx vp lint
         
         yarn vp lint
         
         pnpm vp lint




This example allows the Worker entrypoint namespace import only in `cloudflare.config.ts`. It also allows `console.log`, `console.warn`, and `console.error` for [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) in `src/`.

vite.config.jsjs
    
    
    import preset from "@cloudflare/oxlint-config/vite-plus";
    import { cloudflare } from "@cloudflare/vite-plugin";
    import { defineConfig } from "vite-plus";
    
    export default defineConfig({
    	plugins: [cloudflare()],
    	fmt: { useTabs: true },
    	lint: {
    		extends: [preset],
    		env: preset.env,
    		ignorePatterns: preset.ignorePatterns,
    		overrides: [
    			{
    				files: ["cloudflare.config.ts"],
    				rules: { "import/no-namespace": "off" },
    			},
    			{
    				files: ["src/**/*.{js,ts}"],
    				rules: {
    					"no-console": ["error", { allow: ["log", "warn", "error"] }],
    				},
    			},
    		],
    	},
    });

vite.config.tsts
    
    
    import preset from "@cloudflare/oxlint-config/vite-plus";
    import { cloudflare } from "@cloudflare/vite-plugin";
    import { defineConfig } from "vite-plus";
    
    export default defineConfig({
    	plugins: [cloudflare()],
    	fmt: { useTabs: true },
    	lint: {
    		extends: [preset],
    		env: preset.env,
    		ignorePatterns: preset.ignorePatterns,
    		overrides: [
    			{
    				files: ["cloudflare.config.ts"],
    				rules: { "import/no-namespace": "off" },
    			},
    			{
    				files: ["src/**/*.{js,ts}"],
    				rules: {
    					"no-console": ["error", { allow: ["log", "warn", "error"] }],
    				},
    			},
    		],
    	},
    });

## Adopt Vite+ in an existing project

Follow the [Vite+ migration guide ↗︎](https://viteplus.dev/guide/migrate) for requirements and migration steps. If your project does not yet use the Cloudflare Vite plugin, follow the [plugin setup guide](https://developers.cloudflare.com/workers/vite-plugin/get-started/).

Keep the Vite alias and Vitest override aligned with your Vite+ release. Use `defineConfig` from `vite-plus` in your Vite configuration.

Keep your framework scripts and Cloudflare deployment command. Adopting Vite+ does not require changing your Cloudflare configuration format. Preserve existing toolchains during unrelated changes.

To run the project's `build` script, use `vp run build`. The `vp build` command runs Vite without additional steps from that script.

[PreviousMigrate from v1 to v2](https://developers.cloudflare.com/workers/vite-plugin/v2-beta/)[NextAPI](https://developers.cloudflare.com/workers/vite-plugin/reference/api/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/vite-plugin/vite-plus.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
