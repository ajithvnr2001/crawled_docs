---
url: https://developers.cloudflare.com/workers/vite-plugin/existing-worker/
title: Add a Vite frontend to an existing Worker \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:37.272245+00:00
---

# Add a Vite frontend to an existing Worker · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/vite-plugin/existing-worker/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/)
  4. /Add a Vite frontend to an existing Worker



# Add a Vite frontend to an existing Worker

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Vite plugin v2 beta

This guide uses [Vite plugin v2 beta](https://developers.cloudflare.com/workers/vite-plugin/v2-beta/) and the [cf CLI](https://developers.cloudflare.com/cf/). For the stable plugin, refer to the [React SPA with an API tutorial](https://developers.cloudflare.com/workers/vite-plugin/tutorial/).

You can serve a Vite single-page application, HTTP API, and WebSocket endpoint through one development server and one deployed Worker. Keep the existing Worker source and point the frontend's Cloudflare configuration at it:
    
    
    project/
    ├── worker/index.ts
    └── frontend/
        ├── package.json
        ├── index.html
        ├── vite.config.ts
        └── cloudflare.config.ts

From `frontend`, install Vite plugin v2 and `cf`:

npmyarnpnpmbun
    
    
    npm i -D @cloudflare/vite-plugin@beta cf
    
    
    yarn add -D @cloudflare/vite-plugin@beta cf
    
    
    pnpm add -D @cloudflare/vite-plugin@beta cf
    
    
    bun add -d @cloudflare/vite-plugin@beta cf

Run both Vite and `cf` from that directory so they use the same configuration and Build Output directory.

frontend/vite.config.jsjs
    
    
    import { defineConfig } from "vite";
    import { cloudflare } from "@cloudflare/vite-plugin";
    
    export default defineConfig({ plugins: [cloudflare()] });

frontend/vite.config.tsts
    
    
    import { defineConfig } from "vite";
    import { cloudflare } from "@cloudflare/vite-plugin";
    
    export default defineConfig({ plugins: [cloudflare()] });

Vite plugin v2 does not read Wrangler configuration. If your Worker uses `wrangler.jsonc`, migrate it from `frontend`:
    
    
    npx cf migrate ../worker/wrangler.jsonc --bundler vite --no-install --force

`--force` lets migration run with the uncommitted setup changes. It does not overwrite an existing `cloudflare.config.ts`.

The command writes `cloudflare.config.ts` next to the Wrangler file. Use the generated file as the starting point for `frontend/cloudflare.config.ts` and update relative paths to work from `frontend`.

If migration reports that there is no `package.json` next to the Wrangler file, you do not need to create one: the dependencies are already in `frontend/package.json`. Resolve any remaining required items before removing the generated error. For details, refer to [Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/).

Keep your existing Worker's name, compatibility date, and flags, and deploy to the same Cloudflare account. Preserve your bindings in `worker.env` and Durable Object lifecycle declarations in `worker.exports`, including class names and storage backends. Keep the Durable Object class exports in the Worker source.

Use this example to set `entrypoint` and `assets` in your configuration. The name and compatibility date are examples.

frontend/cloudflare.config.tsts
    
    
    import { defineConfig, defineWorker } from "cf/config";
    
    export default defineConfig({
    	worker: defineWorker({
    		name: "full-stack-app",
    		entrypoint: "../worker/index.ts",
    		compatibilityDate: "2026-11-30",
    		assets: {
    			notFoundHandling: "single-page-application",
    			runWorkerFirst: ["/api/*", "/ws"],
    		},
    	}),
    });

Keep your existing API and WebSocket handlers. The Worker must handle the WebSocket upgrade at `/ws`. The `runWorkerFirst` patterns route requests as follows:

Request | Handler  
---|---  
`/api/hello` | Worker API handler  
`/api/missing` | Worker API handler; return `404` for unknown routes  
`/ws` | Worker [WebSocket handler](https://developers.cloudflare.com/workers/examples/websockets/)  
`/settings` | SPA fallback serves `index.html`  
  
`/api/*` does not match bare `/api`, and `/ws` does not match `/ws/` or paths nested under it. Add patterns for any other paths your Worker handles.

From `frontend`, run `npx cf dev` for local development or `npx cf deploy` to build and deploy. The plugin includes the client assets in Build Output; you do not need a second server or a build-copy step. [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) has no `assets.directory` field; the plugin uses Vite's client build output.

For routing rules, refer to [Single-page application routing](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/#advanced-routing-control).

[PreviousProgrammatic configuration](https://developers.cloudflare.com/workers/vite-plugin/reference/programmatic-configuration/)[NextOverview](https://developers.cloudflare.com/workers/languages/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/vite-plugin/existing-worker.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
