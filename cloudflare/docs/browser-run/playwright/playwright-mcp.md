---
url: https://developers.cloudflare.com/browser-run/playwright/playwright-mcp/
title: Playwright MCP \u00b7 Cloudflare Browser Run docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:45.614475+00:00
---

# Playwright MCP · Cloudflare Browser Run docs

> Source: https://developers.cloudflare.com/browser-run/playwright/playwright-mcp/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Browser Run](https://developers.cloudflare.com/browser-run/)
  3. /[Playwright](https://developers.cloudflare.com/browser-run/playwright/)
  4. /Playwright MCP



# Playwright MCP

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewQuick startDeployingUsing Playwright MCP

[`@cloudflare/playwright-mcp` ↗︎](https://github.com/cloudflare/browser-run/tree/main/packages/playwright-mcp-cloudflare) is a [Playwright MCP ↗︎](https://github.com/microsoft/playwright-mcp) server fork that provides browser automation capabilities using Playwright and Browser Run.

This server enables LLMs to interact with web pages through structured accessibility snapshots, bypassing the need for screenshots or visually-tuned models. Its key features are:

  * Fast and lightweight. Uses Playwright's accessibility tree, not pixel-based input.
  * LLM-friendly. No vision models needed, operates purely on structured data.
  * Deterministic tool application. Avoids ambiguity common with screenshot-based approaches.



Note

The current version of Cloudflare Playwright MCP [v0.0.6 ↗︎](https://www.npmjs.com/package/@cloudflare/playwright-mcp/v/0.0.6) is in sync with upstream Playwright MCP [v0.0.30 ↗︎](https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.30).

## Quick start

If you are already familiar with Cloudflare Workers and you want to get started with Playwright MCP right away, select this button:

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/cloudflare/browser-run/tree/main/examples/playwright-mcp-cloudflare)

This creates a repository in your GitHub account and deploys the application to Cloudflare Workers. Use this option if you are familiar with Cloudflare Workers, and wish to skip the step-by-step guidance.

Check our [GitHub page ↗︎](https://github.com/cloudflare/browser-run/tree/main/examples/playwright-mcp-cloudflare) for more information on how to build and deploy Playwright MCP.

## Deploying

Follow these steps to deploy `@cloudflare/playwright-mcp`:

  1. Install the Playwright MCP [npm package ↗︎](https://www.npmjs.com/package/@cloudflare/playwright-mcp):

npmyarnpnpmbun
         
         npm i -D @cloudflare/playwright-mcp
         
         yarn add -D @cloudflare/playwright-mcp
         
         pnpm add -D @cloudflare/playwright-mcp
         
         bun add -d @cloudflare/playwright-mcp

  2. Configure the [Browser Run](https://developers.cloudflare.com/browser-run/) and [Durable Object](https://developers.cloudflare.com/durable-objects/) bindings in your Worker configuration file. `McpAgent` looks up the `MCP_OBJECT` binding from `env`, so keep both the `PlaywrightMCP` export and the `MCP_OBJECT` binding declared.

Note

Your Worker configuration must include the `nodejs_compat` compatibility flag and a compatibility date of `2025-09-15` or later.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

cloudflare.config.tsts
         
         import { bindings, defineConfig, exports } from "cf/config";
         import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };
         
         export default defineConfig({
         	worker: {
         		name: "playwright-mcp-example",
         		entrypoint,
         		// Set this to today's date
         		compatibilityDate: "2026-12-09",
         		compatibilityFlags: ["nodejs_compat"],
         		exports: {
         			PlaywrightMCP: exports.durableObject({ storage: "sqlite" }),
         		},
         		env: {
         			BROWSER: bindings.browser(),
         			MCP_OBJECT: bindings.durableObject({
         				worker: "playwright-mcp-example",
         				exportName: "PlaywrightMCP",
         			}),
         		},
         	},
         });

Wrangler
         
         {
         	"$schema": "./node_modules/wrangler/config-schema.json",
         	"name": "playwright-mcp-example",
         	"main": "src/index.ts",
         	"upload_source_maps": true,
         	// Set this to today's date
         	"compatibility_date": "2026-12-09",
         	"compatibility_flags": ["nodejs_compat"],
         	"browser": {
         		"binding": "BROWSER",
         	},
         	"migrations": [
         		{
         			"tag": "v1",
         			"new_sqlite_classes": ["PlaywrightMCP"],
         		},
         	],
         	"durable_objects": {
         		"bindings": [
         			{
         				"name": "MCP_OBJECT",
         				"class_name": "PlaywrightMCP",
         			},
         		],
         	},
         }
         
         "$schema" = "./node_modules/wrangler/config-schema.json"
         name = "playwright-mcp-example"
         main = "src/index.ts"
         upload_source_maps = true
         # Set this to today's date
         compatibility_date = "2026-12-09"
         compatibility_flags = [ "nodejs_compat" ]
         
         [browser]
         binding = "BROWSER"
         
         [[migrations]]
         tag = "v1"
         new_sqlite_classes = [ "PlaywrightMCP" ]
         
         [[durable_objects.bindings]]
         name = "MCP_OBJECT"
         class_name = "PlaywrightMCP"

  3. Update `src/index.ts`:

src/index.jsjs
         
         import { env } from "cloudflare:workers";
         import { createMcpAgent } from "@cloudflare/playwright-mcp";
         
         export const PlaywrightMCP = createMcpAgent(env.BROWSER);
         
         export default {
         	fetch(request, env, ctx) {
         		const { pathname } = new URL(request.url);
         
         		switch (pathname) {
         			case "/sse":
         			case "/sse/message":
         				return PlaywrightMCP.serveSSE("/sse").fetch(request, env, ctx);
         			case "/mcp":
         				return PlaywrightMCP.serve("/mcp").fetch(request, env, ctx);
         			default:
         				return new Response("Not Found", { status: 404 });
         		}
         	},
         };

src/index.tsts
         
         import { env } from "cloudflare:workers";
         import { createMcpAgent } from "@cloudflare/playwright-mcp";
         
         export const PlaywrightMCP = createMcpAgent(env.BROWSER);
         
         export default {
         	fetch(request: Request, env: Env, ctx: ExecutionContext) {
         		const { pathname } = new URL(request.url);
         
         		switch (pathname) {
         			case "/sse":
         			case "/sse/message":
         				return PlaywrightMCP.serveSSE("/sse").fetch(request, env, ctx);
         			case "/mcp":
         				return PlaywrightMCP.serve("/mcp").fetch(request, env, ctx);
         			default:
         				return new Response("Not Found", { status: 404 });
         		}
         	},
         };

  4. Deploy the server:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
         
         cf deploy

Wrangler

npmyarnpnpm
         
         npx wrangler deploy
         
         yarn wrangler deploy
         
         pnpm wrangler deploy




The server is now available at `https://[my-mcp-url].workers.dev/sse` and you can use it with any MCP client.

## Using Playwright MCP

![Screenshot of the AI Playground](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1420,height=914,format=webp/_astro/playground-ai-screenshot.v44jFMBu.png)

[Cloudflare AI Playground ↗︎](https://playground.ai.cloudflare.com/) is a great way to test MCP servers using LLM models available in Workers AI.

  1. Go to <https://playground.ai.cloudflare.com/>[ ↗︎](https://playground.ai.cloudflare.com/).
  2. Ensure that the model is set to `llama-3.3-70b-instruct-fp8-fast`.
  3. In **MCP Servers** , set **URL** to `https://[my-mcp-url].workers.dev/sse`.
  4. Click **Connect**.
  5. Status should update to **Connected** and it should list 23 available tools.



You can now start to interact with the model, and it will run necessary the tools to accomplish what was requested.

Note

For best results, give simple instructions consisting of one single action. For example, "Create a new todo entry", "Go to cloudflare site", "Take a screenshot".

Try this sequence of instructions to see Playwright MCP in action:

  1. "Go to demo.playwright.dev/todomvc"
  2. "Create some todo entry"
  3. "Nice. Now create a todo in parrot style"
  4. "And create another todo in Yoda style"
  5. "Take a screenshot"



You can also use other MCP clients like [Claude Desktop ↗︎](https://github.com/cloudflare/browser-run/blob/main/examples/playwright-mcp-cloudflare/README.md#use-with-claude-desktop).

Check our [GitHub page ↗︎](https://github.com/cloudflare/browser-run/tree/main/examples/playwright-mcp-cloudflare) for more examples and MCP client configuration options, and refer to the developer documentation on how to [build Agents on Cloudflare](https://developers.cloudflare.com/agents/).

[PreviousOverview](https://developers.cloudflare.com/browser-run/playwright/)[NextPuppeteer](https://developers.cloudflare.com/browser-run/puppeteer/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/browser-run/playwright/playwright-mcp.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
