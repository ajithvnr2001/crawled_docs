---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/
title: Agent tracing: inspect every session, model call, and tool run \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.622769+00:00
---

# Agent tracing: inspect every session, model call, and tool run · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-agent-tracing/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Agent tracing: inspect every session, model call, and tool run

[Agents](https://developers.cloudflare.com/agents/)[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Agent tracing](https://developers.cloudflare.com/agents/runtime/observability/tracing/) lets you understand what your agent did in every session. See every model call, tool call, prompt, response, and token spent in a single trace.

Inspect sessions in the [Agents dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/agents) through a [session replay](https://developers.cloudflare.com/agents/runtime/observability/tracing/#session-replay) and [trace waterfall](https://developers.cloudflare.com/agents/runtime/observability/tracing/#trace-waterfall), or query agent traces with your agent using `cf sql query` in the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and the [SQL API](https://developers.cloudflare.com/analytics/sql-api/).

![](https://developers.cloudflare.com/icons/agents/claude/light.svg)![](https://developers.cloudflare.com/icons/agents/claude/dark.svg)![](https://developers.cloudflare.com/icons/agents/codex/light.svg)![](https://developers.cloudflare.com/icons/agents/codex/dark.svg)![](https://developers.cloudflare.com/icons/agents/cursor/light.svg)![](https://developers.cloudflare.com/icons/agents/cursor/dark.svg)![](https://developers.cloudflare.com/icons/agents/opencode/light.svg)![](https://developers.cloudflare.com/icons/agents/opencode/dark.svg)Copy promptPrompt copied!![Activity view showing user prompt, model thinking, tool calls, and subagent output](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1178,height=830,format=webp/_astro/agent_tracing_session_replay.DtmBloqz.png)![Timeline waterfall showing nested agent, model, tool, and subagent spans](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1178,height=830,format=webp/_astro/agent_tracing_waterfall.QXuIuy7z.png)

#### What is new

  * **Full-run traces.** Pi and Flue runs, including multi-step runs, retries, and long-running agents, stay together in one trace across invocations and restarts.
  * **Framework support.** Trace agents built with [Pi](https://developers.cloudflare.com/agents/harnesses/pi/#trace-runs), [AI SDK](https://developers.cloudflare.com/agents/runtime/observability/tracing/#ai-sdk), Flue v3, or custom harnesses.
  * **Content recorded by default.** Prompts, responses, system instructions, tool definitions, tool arguments and results, and errors are recorded by default for session replay. Set `content: false` for metadata only in your harness to stop recording content.
  * **Linked to Workers traces.** With [Workers traces](https://developers.cloudflare.com/workers/observability/traces/) turned on, inspect platform operations such as model `fetch` calls and D1 queries alongside model and tool calls.
  * **OpenTelemetry GenAI conventions and export.** Traces follow the [OpenTelemetry GenAI semantic conventions ↗︎](https://opentelemetry.io/docs/specs/semconv/gen-ai/). Configure agent trace sampling and export to any compatible [OpenTelemetry destination](https://developers.cloudflare.com/observability/export/opentelemetry/) from Observability settings.



#### Get started

  1. Turn on agent tracing in your account's [Observability settings ↗︎](https://dash.cloudflare.com/?to=/:account/observability/settings) or run `cf o11y config datasets update`
  2. Add an `otlp` binding to your Worker configuration and pass the binding to your framework's `tracing` option.



The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
    
    
    import { bindings, defineConfig } from "cf/config";
    import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
    
    export default defineConfig({
    worker: {
    	name: "my-agent",
    	entrypoint,
    	// Set this to today's date
    	compatibilityDate: "2026-12-18",
    	env: {
    		OTLP: bindings.otlp(),
    	},
    },
    });

Wrangler
    
    
    {
      "$schema": "./node_modules/wrangler/config-schema.json",
      "otlp": {
        "binding": "OTLP"
      }
    }
    
    
    [otlp]
    binding = "OTLP"
    
    
    import { DurableObject } from "cloudflare:workers";
    import { createRegistry, Harness } from "@earendil-works/pi-durable";
    import { PiHarness } from "agents/harness/pi";
    import { Lifecycle } from "agents/lifecycle";
    
    export class Assistant extends DurableObject {
    	registry = createRegistry();
    
    	harness = new PiHarness({
    		harness: ({ storage, context, instrument }) =>
    			Harness.open(
    				storage,
    				instrument({ models, registry: this.registry }),
    				context,
    			),
    		defaults: { model },
    		tracing: { exporter: this.env.OTLP },
    	});
    
    	lifecycle = Lifecycle.install(this).use(this.harness);
    }
    
    
    import { DurableObject } from "cloudflare:workers";
    import { createRegistry, Harness } from "@earendil-works/pi-durable";
    import { PiHarness } from "agents/harness/pi";
    import { Lifecycle } from "agents/lifecycle";
    
    export class Assistant extends DurableObject<Env> {
    	registry = createRegistry();
    
    	harness = new PiHarness({
    		harness: ({ storage, context, instrument }) =>
    			Harness.open(
    				storage,
    				instrument({ models, registry: this.registry }),
    				context,
    			),
    		defaults: { model },
    		tracing: { exporter: this.env.OTLP },
    	});
    
    	lifecycle = Lifecycle.install(this).use(this.harness);
    }

#### Action required for existing users

If you previously used agent traces through Workers traces alone, your agents will no longer appear in the Agents dashboard until you update your setup:

  * Upgrade your packages
  * Add the `otlp` binding to your Worker configuration
  * Remove any `observability.agents` setting from your Wrangler configuration
  * Pass the binding to your framework's `tracing` option



For full setup and migration instructions, refer to the [Agent tracing documentation](https://developers.cloudflare.com/agents/runtime/observability/tracing/).
