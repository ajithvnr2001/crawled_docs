---
url: https://developers.cloudflare.com/workers-ai/configuration/bindings/
title: Workers Bindings \u00b7 Cloudflare Workers AI docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:57.063992+00:00
---

# Workers Bindings · Cloudflare Workers AI docs

> Source: https://developers.cloudflare.com/workers-ai/configuration/bindings/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers AI](https://developers.cloudflare.com/workers-ai/)
  3. /Configuration
  4. /Workers Bindings



# Workers Bindings

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWorkersPages FunctionsMethods async env.AI.run()

## Workers

[Workers](https://developers.cloudflare.com/workers/) provides a serverless execution environment that allows you to create new applications or augment existing ones.

To use Workers AI with Workers, you must create a Workers AI [binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/). Bindings allow your Workers to interact with resources, like Workers AI, on the Cloudflare Developer Platform. You can create bindings in the Cloudflare dashboard or by updating your Worker configuration file ([`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) or your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)).

To bind Workers AI to your Worker, add the `AI` binding to your Worker configuration file:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-worker",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-08",
    	env: {
    		AI: bindings.ai({ dev: { remote: true } }), // Available in your Worker on env.AI
    	},
    },
    });

Wrangler
    
    
    {
    	"ai": {
    		"binding": "AI" // i.e. available in your Worker on env.AI
    	}
    }
    
    
    [ai]
    binding = "AI"

Workers AI has no local simulation. Even during local development (`cf dev` or `wrangler dev`), inference calls execute remotely on Cloudflare's network and incur standard usage charges. In `cloudflare.config.ts`, set `dev: { remote: true }` on `bindings.ai({ dev: { remote: true } })` so `cf dev` proxies AI requests to Cloudflare's network (without it, `env.AI.run()` fails locally with a remote-binding error). In Wrangler configuration, you can set `"remote": true` explicitly. For more information, refer to [Remote bindings](https://developers.cloudflare.com/workers/local-development/#remote-bindings).

## Pages Functions

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

For full-stack applications with static assets, use [Cloudflare Workers with Static Assets](https://developers.cloudflare.com/workers/static-assets/) instead of Cloudflare Pages. Everything you can build on Pages is supported on Workers, and you can declare the `AI` binding directly in `cloudflare.config.ts`. For more information, refer to [Migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/).

Wrangler

[Pages Functions](https://developers.cloudflare.com/pages/functions/) allow you to build full-stack applications with Cloudflare Pages by executing code on the Cloudflare network. Functions are Workers under the hood.

To configure a Workers AI binding in your Pages Function, you must use the Cloudflare dashboard. Refer to [Workers AI bindings](https://developers.cloudflare.com/pages/functions/bindings/#workers-ai) for instructions.

## Methods

You can route binding calls through [AI Gateway](https://developers.cloudflare.com/ai-gateway/usage/providers/workersai/) to use its [spend limits](https://developers.cloudflare.com/ai-gateway/features/spend-limits/) and [rate limiting](https://developers.cloudflare.com/ai-gateway/features/rate-limiting/). These limits apply only to requests routed through the gateway.

### async env.AI.run()

`async env.AI.run()` runs a model. Takes a model as the first parameter, and an object as the second parameter.
    
    
    const answer = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
        prompt: "What is the origin of the phrase 'Hello, World'"
    });

**Parameters**

  * `model` `string` required

    * The model to run.

**Supported options**

    * `stream` `boolean` optional
      * Returns a stream of results as they are available.


    
    
    const answer = await env.AI.run('@cf/meta/llama-3.1-8b-instruct', {
        prompt: "What is the origin of the phrase 'Hello, World'",
        stream: true
    });
    
    return new Response(answer, {
        headers: { "content-type": "text/event-stream" }
    });

[PreviousModels](https://developers.cloudflare.com/workers-ai/models/)[NextOpenAI compatible API endpoints](https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers-ai/configuration/bindings.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
