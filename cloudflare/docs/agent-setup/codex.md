---
url: https://developers.cloudflare.com/agent-setup/codex/
title: Codex + Cloudflare \u00b7 Agent setup docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:47.602731+00:00
---

# Codex + Cloudflare · Agent setup docs

> Source: https://developers.cloudflare.com/agent-setup/codex/

[All agents](https://developers.cloudflare.com/agent-setup/)

![](https://developers.cloudflare.com/icons/agents/codex/light.svg)![](https://developers.cloudflare.com/icons/agents/codex/dark.svg)

OpenAI

# Codex + Cloudflare

OpenAI coding agent available as a terminal CLI and desktop app. It reads and writes files, runs commands, and browses the web in a sandbox.

TerminalStandaloneCloudExtensionOpen Source

[Cloudflare Skills](https://github.com/cloudflare/skills)·[Cloudflare Code Mode API MCP](https://github.com/cloudflare/mcp)·[Cloudflare Domain Specific MCPs](https://github.com/cloudflare/mcp-server-cloudflare)·[Codex Docs](https://developers.openai.com/codex/)

## Quick start

  1. **Install Codex**

Install the Codex CLI. macOS and Linux are fully supported; use WSL2 on Windows. For Homebrew or other install methods, see the [Codex CLI setup guide ↗︎](https://developers.openai.com/codex/cli/).
         
         npm install -g @openai/codex

  2. **Launch Codex in your project**

Start Codex from the root of your project, where `cloudflare.config.ts` or `wrangler.jsonc` lives (if either exists).
         
         codex

  3. **Install the Cloudflare plugin**

Inside Codex, run `/plugins`, then search for and install **Cloudflare**. This installs Cloudflare Skills and registers the Cloudflare MCP servers.
         
         /plugins

  4. **Try a prompt**

For example:
         
         Build an image upload and transformation service using R2 and Cloudflare Images.




  1. **Download Codex**

Follow the download instructions for your operating system at [developers.openai.com/codex/app ↗︎](https://developers.openai.com/codex/app).

  2. **Install the Cloudflare plugin**

In the Codex app, go to **Plugins** and install **Cloudflare**.

![Install the Cloudflare plugin in the Codex desktop app.](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2658,height=1712,format=webp/_astro/codex-desktop.6tRb7-2M.png)



## Cloudflare platform access

Expand any section to learn more.

Cloudflare Skills

Persistent platform context that teaches the agent how Cloudflare works.

Skills are instructions the agent loads on demand. The [cloudflare/skills](https://github.com/cloudflare/skills) bundle covers every layer of the platform — so the agent knows your conventions without you re-explaining them.

  * agents-sdkBuild, debug, or review Cloudflare Agents SDK applications using the agents package.
  * artifactsBuild, debug, or review code that uses Cloudflare Artifacts, Git-compatible versioned storage, from Workers, the REST API, or Git clients. Use for the env.ARTIFACTS binding, creating, forking, or importing repositories, repo-scoped tokens, and pushing commits from a Worker.
  * basinBuild and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, and Basin SQL. Use for streaming data into R2 Iceberg tables, managing catalogs, or querying those tables; also use for requests using the former Data Platform, Pipelines, R2 Data Catalog, or R2 SQL names.
  * cf-cliCloudflare's official cf CLI (1.0, generally available) — the recommended default CLI for all new and existing Cloudflare projects. Use for finding and running Cloudflare commands from the terminal — sign-in and profiles, cf cli search, cf schema, cf docs search, cf init/dev/build/deploy, migrating Wrangler projects with cf migrate, resource commands for DNS, zones, D1, KV, and R2 — and for choosing between cf and Wrangler in a project.
  * cloudflareDiscover and choose Cloudflare products for apps, APIs, AI agents, storage, networking, and security. Use for architecture and product selection, including when the user describes a need without naming a Cloudflare product; then find the relevant skill or documentation. Also use when a Cloudflare-proxied site shows a Cloudflare error page, a `52x` status, a 1xxx error code, or a Cloudflare `403`, to decide whether to fix Cloudflare configuration or the origin.
  * cloudflare-app-bootstrapGet a Cloudflare Workers app to a working local request by connecting its bindings, secrets, and initial data, then verifying real application behavior. Use for app setup or onboarding after the project exists; use frameworks-on-cloudflare or cf-cli to create or configure the project, and wrangler or cf-cli for isolated commands.
  * cloudflare-email-serviceImplement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their delivery configuration.
  * cloudflare-oneDesign, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. Use cloudflare-one-migrations for migration planning from other vendors. Also use when an agent, script, crawler, or other non-browser client needs to reach a webpage or API protected by Cloudflare Access.
  * cloudflare-one-migrationsAssess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including policy mapping, parity gaps, and rollout.
  * durable-objectsBuild, debug, or review Cloudflare Durable Objects code for persistent state and coordination.
  * flagshipBuild, debug, or review code that uses Cloudflare Flagship feature flags from Workers, OpenFeature SDKs, the evaluation API, or Wrangler. Use for the Flagship binding, targeting rules, percentage rollouts and A/B splits, kill switches, local flag stores, and flag-related API tokens.
  * frameworks-on-cloudflareBuild, migrate, and deploy web-framework applications on Cloudflare Workers. Use when a framework project such as Astro, SvelteKit, React Router, TanStack Start, Nuxt, Hono, or a React or Vue SPA targets Cloudflare, or when a framework repository contains Workers deployment configuration.
  * gateway-workersBuild, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies, including the GatewayMiddleware entrypoint, Gateway types, context, and continuation.
  * k2Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. Use for stream setup, producing from Workers or HTTP, configuring retention and inputs, and consuming through subscriptions.
  * nextjs-on-cloudflareBuild, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when starting a Next.js project on Cloudflare, moving an existing app to Workers, choosing between vinext and OpenNext, or setting up vinext for Workers. For setup, migration, or deployment, install vinext's upstream skills with `npx skills add cloudflare/vinext` if missing, then read and follow the applicable skill and docs.
  * programmable-flow-protectionWrite, verify, test, debug, review, or deploy Cloudflare Programmable Flow Protection (PFP) programs, C compiled to eBPF that passes or drops UDP packets for Magic Transit. Use for `cf_ebpf_main`, pfp-tools, pfp-verifier errors, PCAP debugging, PFP rules, state, challenges, and parameter maps, and for custom UDP protocols, such as gaming or VoIP, that must survive spoofed floods.
  * sandbox-migrate-to-nextMigrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-next for apps already on the preview.
  * sandbox-nextBuild or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-migrate-to-next when porting a stable app.
  * sandbox-stableBuild or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. Use sandbox-next for preview apps and sandbox-migrate-to-next for stable-to-preview migrations.
  * turnstile-spinSet up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend and backend, including server-side Siteverify.
  * web-perfAudit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Lighthouse performance scores.
  * workers-best-practicesCloudflare Workers best practices for production applications. Use when writing, reviewing, or configuring Workers.
  * workers-developmentRun, inspect, and debug Cloudflare Workers during local development with cf dev, wrangler dev, or the Cloudflare Vite plugin, using Local Explorer to read and seed binding data and query local traces and logs. Also routes production debugging to Workers observability. Use for debugging requests whether or not the project uses Wrangler.
  * workers-profilingProfile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objects. Then use this information to optimize your code.
  * wranglerRun or troubleshoot Wrangler CLI commands in existing projects that still have a wrangler.jsonc, wrangler.json, or wrangler.toml file, including local development, Previews, deployment, and resource management. Cloudflare CLI (cf) 1.0 is the recommended default for all new applications, and existing Wrangler projects are advised to attempt migrating to cf with cf migrate.



MCP servers

Live access to the Cloudflare API, docs, and observability.

MCP servers provide typed tools to call into Cloudflare at runtime. There are two options: [Code Mode](https://blog.cloudflare.com/code-mode-mcp/) — a single server that covers the entire Cloudflare API (2,500+ endpoints in ~1,000 tokens) — or a set of focused, domain-specific servers hosted in the [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) repo. The full catalog is also in the [MCP servers for Cloudflare](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/) docs.

  * Cloudflare API MCP Servercode modeBest when you want broad access across Cloudflare's APIs through code executionhttps://mcp.cloudflare.com/mcp
  * Browser Run serverFetch web pages, convert them to markdown and take screenshotshttps://browser.mcp.cloudflare.com/mcp
  * Cloudflare Blog serverSearch and read posts from the Cloudflare Bloghttps://blog.mcp.cloudflare.com/mcp
  * Cloudflare One CASB serverQuickly identify any security misconfigurations for SaaS applications to safeguard users & datahttps://casb.mcp.cloudflare.com/mcp
  * Container serverSpin up a sandbox development environmenthttps://containers.mcp.cloudflare.com/mcp
  * Demo Day serverDemonstrate a minimal Cloudflare MCP serverhttps://demo-day.mcp.cloudflare.com/mcp
  * Digital Experience Monitoring serverGet quick insight on critical applications for your organizationhttps://dex.mcp.cloudflare.com/mcp
  * Documentation serverGet up-to-date reference information on Cloudflarehttps://docs.mcp.cloudflare.com/mcp



Cloudflare CLI

Local development, deploys, and commands across the Cloudflare API.

Use the [Cloudflare CLI](https://developers.cloudflare.com/cf/) (`cf`) for local development, deploys, and resource commands like `cf d1 migrations apply` or `cf observability tail`. It covers the public Cloudflare API and prints JSON output. Install it with `npm install -g cf`, then follow [Use cf with coding agents](https://developers.cloudflare.com/cf/agents/). The bundled `cf-cli` Skill teaches the agent when to reach for it.

Existing Wrangler projects

Projects with a `wrangler.jsonc` or `wrangler.toml` file can keep using [Wrangler](https://developers.cloudflare.com/workers/wrangler/), or move to `cf` with [Migrate a Wrangler project](https://developers.cloudflare.com/cf/wrangler/migrate/).

Agent-friendly docs

Token-efficient references optimized for agents.

Append `/index.md` to any Cloudflare docs URL for a clean markdown version. Every top-level product section also has its own `llms.txt` — a page index sized for a single context window. A few useful ones:

  * [developers.cloudflare.com/llms.txt](https://developers.cloudflare.com/llms.txt) — directory of every Cloudflare product.
  * [developers.cloudflare.com/workers/llms.txt](https://developers.cloudflare.com/workers/llms.txt)
  * [developers.cloudflare.com/agents/llms.txt](https://developers.cloudflare.com/agents/llms.txt)
  * [developers.cloudflare.com/r2/llms.txt](https://developers.cloudflare.com/r2/llms.txt)
  * [developers.cloudflare.com/d1/llms.txt](https://developers.cloudflare.com/d1/llms.txt)



For a full overview of how these docs are structured for agents, refer to the [Docs for Agents guide](https://developers.cloudflare.com/docs-for-agents/).

## Example prompts
    
    
    Connect my Worker to an existing Postgres database using Hyperdrive for connection pooling.
    
    
    Optimize my Worker to serve WebP images with responsive resizing using Cloudflare Images.
    
    
    Add a cron trigger to my Worker that processes a job queue every hour.
    
    
    Add a D1 database to my Worker and create a users table with full CRUD endpoints.
    
    
    Configure Zero Trust access policies to protect my internal staging environment.

## Tips

  * The Cloudflare API MCP server uses Code Mode — Codex writes JavaScript against a typed API to reach any of 2,500+ endpoints in ~1,000 tokens.



### [Cloudflare MCP server repository](https://github.com/cloudflare/mcp-server-cloudflare)

Installing additional MCP servers, and when to use Code Mode versus traditional MCP servers.

## FAQ

Should I use Skills, the MCP server, a CLI, or all of them?

All three. Skills load Cloudflare knowledge into every Codex session (when to use Durable Objects, how to structure a Workers project, etc.). The Cloudflare API MCP server handles platform operations (DNS, WAF, Zero Trust). The [Cloudflare CLI](https://developers.cloudflare.com/cf/) (`cf`) handles local dev, deploys, migrations, and commands across the Cloudflare API. The bundled `cf-cli` Skill teaches Codex when to run CLI commands or call the MCP API.

Can Codex use the Cloudflare CLI?

Yes. The [Cloudflare CLI](https://developers.cloudflare.com/cf/), `cf`, covers Workers projects and the whole Cloudflare API, and prints JSON output. Install it with `npm install -g cf`, sign in with `cf auth login`, and tell Codex to prefer it in `AGENTS.md`. Refer to [Use cf with coding agents](https://developers.cloudflare.com/cf/agents/).

How do I connect Codex to my Cloudflare account?

The first time Codex calls a Cloudflare tool, you will be redirected to authorize via OAuth and choose permissions.

Is Codex open source?

Yes. Codex is open source and available on GitHub at github.com/openai/codex.

## Troubleshooting

MCP server not connecting

Verify the server was added with `codex mcp add cloudflare --url https://mcp.cloudflare.com/mcp`. Run `codex mcp list` to confirm it appears, then use `/mcp` inside the Codex TUI to check its status.

Getting outdated information about Cloudflare products

Point the agent directly at [developers.cloudflare.com/llms.txt](https://developers.cloudflare.com/llms.txt) for a directory of every product, or `developers.cloudflare.com/<product>/llms.txt` for a product-specific index.

MCP server authentication fails

Remove and re-add the MCP server. Complete the OAuth flow in your browser when prompted.

## Build agents on Cloudflare

Cloudflare is not just a deploy target for agents, it is a full stack for building your own.

[Agents SDKStateful AI agents with state, scheduling, RPC, email, streaming chat — and the Code Mode SDK for token-efficient tool use.Learn more](https://developers.cloudflare.com/agents/)[Build an MCP serverShip a remote MCP server on Workers with OAuth, durable state, and streamable HTTP transport.Learn more](https://developers.cloudflare.com/agents/model-context-protocol/)[Workers AIRun open-source LLMs, embedding models, and image models at the edge. Use it as your agent's model provider.Learn more](https://developers.cloudflare.com/workers-ai/)[Worker LoaderLoad user-generated code into isolated Workers on demand. The secure sandbox behind Code Mode.Learn more](https://developers.cloudflare.com/workers/runtime-apis/bindings/worker-loader/)

## Other agents

[![](https://developers.cloudflare.com/icons/agents/claude/light.svg)![](https://developers.cloudflare.com/icons/agents/claude/dark.svg)AnthropicClaude CodeTerminal-based coding agent that understands your codebase, runs commands, edits files, and manages git. Made by Anthropic.View guide](https://developers.cloudflare.com/agent-setup/claude-code/)[![](https://developers.cloudflare.com/icons/agents/cursor/light.svg)![](https://developers.cloudflare.com/icons/agents/cursor/dark.svg)CursorCursorAI-first IDE built on VS Code with multi-file Composer edits and background agents. Made by Cursor.View guide](https://developers.cloudflare.com/agent-setup/cursor/)[![](https://developers.cloudflare.com/icons/agents/copilot/light.svg)![](https://developers.cloudflare.com/icons/agents/copilot/dark.svg)GitHubGitHub CopilotEditor extension and CLI with agent mode, workspace context, and native PR integration. Made by GitHub.View guide](https://developers.cloudflare.com/agent-setup/github-copilot/)[![](https://developers.cloudflare.com/icons/agents/opencode/light.svg)![](https://developers.cloudflare.com/icons/agents/opencode/dark.svg)AnomalyOpenCodeOpen-source terminal agent with a rich TUI that works with 75+ LLMs. Made by Anomaly.View guide](https://developers.cloudflare.com/agent-setup/opencode/)[![](https://developers.cloudflare.com/icons/agents/pi/light.svg)![](https://developers.cloudflare.com/icons/agents/pi/dark.svg)EarendilPiMinimal, extensible agent harness that you can make your own. Made by Earendil.View guide](https://developers.cloudflare.com/agent-setup/pi/)[![](https://developers.cloudflare.com/icons/agents/vibe/light.svg)![](https://developers.cloudflare.com/icons/agents/vibe/dark.svg)Mistral AIVibeCoding agent for terminal, IDE, and cloud workflows that reads files, runs commands, writes code, and opens pull requests. Made by Mistral AI.View guide](https://developers.cloudflare.com/agent-setup/vibe/)[![](https://developers.cloudflare.com/icons/agents/devin/light.svg)![](https://developers.cloudflare.com/icons/agents/devin/dark.svg)CognitionDevinA full IDE with an agent manager built in — the command center for managing all your agents in one place. Made by Cognition.View guide](https://developers.cloudflare.com/agent-setup/devin/)[![](https://developers.cloudflare.com/icons/agents/visual-studio-code/light.svg)![](https://developers.cloudflare.com/icons/agents/visual-studio-code/dark.svg)MicrosoftVisual Studio CodeFree, open-source code editor with native Model Context Protocol (MCP) client support and Copilot Chat integration. Made by Microsoft.View guide](https://developers.cloudflare.com/agent-setup/visual-studio-code/)[![](https://developers.cloudflare.com/icons/agents/command-code/light.svg)![](https://developers.cloudflare.com/icons/agents/command-code/dark.svg)Command CodeCommand CodeCommand Code is one of the most used coding agents for open models. It automatically learns your coding taste and self-improves as you work.View guide](https://developers.cloudflare.com/agent-setup/command-code/)[![](https://developers.cloudflare.com/icons/agents/bionic/light.svg)![](https://developers.cloudflare.com/icons/agents/bionic/dark.svg)LM StudioBionicPowerful agent for coding and work. Natively local, with open models in the cloud. By LM Studio.View guide](https://developers.cloudflare.com/agent-setup/bionic/)[![](https://developers.cloudflare.com/icons/agents/factory/light.svg)![](https://developers.cloudflare.com/icons/agents/factory/dark.svg)FactoryDroidModel-agnostic coding agent that plans, edits files, runs commands, and automates CI, from the terminal, desktop app, or cloud. Made by Factory.View guide](https://developers.cloudflare.com/agent-setup/droid/)[![](https://developers.cloudflare.com/icons/agents/antigravity/light.svg)![](https://developers.cloudflare.com/icons/agents/antigravity/dark.svg)GoogleAntigravity CLITerminal-based coding agent from Google for interactive and headless workflows, with built-in plugins, MCP support, and multi-agent orchestration.View guide](https://developers.cloudflare.com/agent-setup/antigravity-cli/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agent-setup/codex.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
