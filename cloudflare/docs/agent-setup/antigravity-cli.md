---
url: https://developers.cloudflare.com/agent-setup/antigravity-cli/
title: Antigravity CLI + Cloudflare \u00b7 Agent setup docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:47.873453+00:00
---

# Antigravity CLI + Cloudflare · Agent setup docs

> Source: https://developers.cloudflare.com/agent-setup/antigravity-cli/

[All agents](https://developers.cloudflare.com/agent-setup/)

![](https://developers.cloudflare.com/icons/agents/antigravity/light.svg)![](https://developers.cloudflare.com/icons/agents/antigravity/dark.svg)

Google

# Antigravity CLI + Cloudflare

Terminal-based coding agent from Google for interactive and headless workflows, with built-in plugins, MCP support, and multi-agent orchestration.

TerminalStandaloneCloud

[Cloudflare Skills](https://github.com/cloudflare/skills)·[Cloudflare Code Mode API MCP](https://github.com/cloudflare/mcp)·[Cloudflare Domain Specific MCPs](https://github.com/cloudflare/mcp-server-cloudflare)·[CLI](https://antigravity.google/docs/cli/reference)·[Antigravity CLI Docs](https://antigravity.google/docs/getting-started?tab=cli)

## Quick start

  1. **Install Antigravity CLI**

Install the Antigravity CLI (`agy`) on macOS or Linux. For Windows (PowerShell or CMD), refer to the [Antigravity quickstart guide ↗︎](https://antigravity.google/docs/getting-started?tab=cli).
         
         curl -fsSL https://antigravity.google/cli/install.sh | bash

  2. **Install the Cloudflare plugin**

Sign in by running `agy` once if you have not already, then install the official Cloudflare plugin from the Antigravity partner marketplace. This installs Cloudflare Skills and registers the Cloudflare API MCP server in one step.
         
         agy plugin install cloudflare@antigravity-plugins-partners

  3. **Launch Antigravity CLI in your project**

Start `agy` from the root of your project, where `cloudflare.config.ts` or `wrangler.jsonc` lives (if either exists). Inside the CLI, run `/mcp`, select the Cloudflare server, choose **Authenticate** , complete OAuth sign-in in your browser, and paste the authorization code back into the CLI.
         
         agy

  4. **Try a prompt**

For example:
         
         Configure caching rules and cache TTLs to reduce origin load for my e-commerce store.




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
    
    
    Set up a Waiting Room to handle flash sale traffic spikes without dropping requests.
    
    
    Set up rate limiting and WAF rules to block abuse on my public API.
    
    
    Add a D1 database to my Worker and create a users table with full CRUD endpoints.
    
    
    Create a RAG pipeline using Vectorize and Workers AI to answer questions over my documentation.
    
    
    Use Workers for Platforms to let my customers deploy their own code in isolated environments.

## Tips

  * The Cloudflare plugin bundles platform Skills (including `cf-cli`) with the Cloudflare API MCP server, so `agy` knows when to run `cf deploy`, apply D1 migrations, or call the API directly.
  * The Cloudflare API MCP server uses Code Mode — `agy` writes JavaScript against a typed API to reach any of 2,500+ endpoints in ~1,000 tokens.
  * Run `/mcp` inside `agy` to inspect server connection status, authenticate via OAuth, or restart a server. From your shell, run `agy plugin list` to verify plugin-installed components or `agy mcp list` to inspect servers configured in `~/.gemini/config/mcp_config.json`.
  * Antigravity CLI automatically exposes installed skills as `/<skill-name>` slash commands. Run `/skills` to browse loaded skills and `/skills reload` to refresh them from disk.
  * Switch reasoning models mid-session with `/model` or configure headless automation in CI/CD with `agy -p`. For more information, refer to the [Antigravity CLI headless mode guide ↗︎](https://antigravity.google/docs/cli/headless).
  * For more information on installing additional MCP servers, or when to use Code Mode versus traditional MCP servers, refer to the [Cloudflare MCP server repository ↗︎](https://github.com/cloudflare/mcp-server-cloudflare).



## FAQ

Should I use Skills, the MCP server, a CLI, or all of them?

All three — and the Cloudflare plugin configures Skills and the MCP server together. Skills give `agy` persistent Cloudflare knowledge (when to use Durable Objects vs KV, how to structure a Workers project). The Cloudflare API MCP server handles platform operations (DNS, WAF, R2 buckets, Zero Trust). The [Cloudflare CLI](https://developers.cloudflare.com/cf/) (`cf`) handles local dev, deploys, and commands across the Cloudflare API.

Can Antigravity CLI use the Cloudflare CLI?

Yes. The [Cloudflare CLI](https://developers.cloudflare.com/cf/), `cf`, covers Workers projects and the whole Cloudflare API, and prints JSON output. Install it with `npm install -g cf`, sign in with `cf auth login`, and tell `agy` to prefer it in `AGENTS.md` or `~/.gemini/AGENTS.md`. Refer to [Use cf with coding agents](https://developers.cloudflare.com/cf/agents/).

How do I give Antigravity CLI access to my Cloudflare account?

The Cloudflare MCP server uses OAuth. Inside `agy`, run `/mcp`, select the Cloudflare server marked `[Auth Needed]`, press Enter, and choose **Authenticate**. Complete sign-in in your browser, then copy the authorization code and paste it back into the terminal.

Can Antigravity CLI deploy to existing Workers projects?

Yes. Run `agy` from your existing project directory where `cloudflare.config.ts` or `wrangler.jsonc` is located, and it will understand your project configuration and deploy accordingly.

Can I configure Cloudflare Skills and MCP manually without the plugin?

Yes. You can also install the plugin directly from GitHub without the Marketplace using `agy plugin install https://github.com/cloudflare/skills`. If you prefer manual setup instead of a plugin, install skills with `npx -y skills add cloudflare/skills --skill '*' --agent antigravity-cli --yes --global` and register the Cloudflare MCP server with `agy mcp add cloudflare https://mcp.cloudflare.com/mcp`.

## Troubleshooting

MCP server connection fails or times out

Open `/mcp` inside `agy` to inspect connection status and restart the Cloudflare server, or run `agy plugin list` from your shell to verify the Cloudflare plugin is enabled. If you configured the server manually in `~/.gemini/config/mcp_config.json`, verify it with `agy mcp list`, or remove and re-add it with `agy mcp remove cloudflare` followed by `agy mcp add cloudflare https://mcp.cloudflare.com/mcp`.

Antigravity CLI cannot authenticate with Cloudflare

Open `/mcp` inside `agy`, select the Cloudflare server, and choose **Authenticate** (or **Sign Out** and **Authenticate** again). Complete the OAuth flow in your browser, then paste the authorization code back into the terminal. In remote SSH sessions, copy the printed authorization URL into a local browser first.

Getting outdated information about Cloudflare products

Point the agent directly at [developers.cloudflare.com/llms.txt](https://developers.cloudflare.com/llms.txt) for a directory of every product, or `developers.cloudflare.com/<product>/llms.txt` for a product-specific index.

## Build agents on Cloudflare

Cloudflare is not just a deploy target for agents, it is a full stack for building your own.

[Agents SDKStateful AI agents with state, scheduling, RPC, email, streaming chat — and the Code Mode SDK for token-efficient tool use.Learn more](https://developers.cloudflare.com/agents/)[Build an MCP serverShip a remote MCP server on Workers with OAuth, durable state, and streamable HTTP transport.Learn more](https://developers.cloudflare.com/agents/model-context-protocol/)[Workers AIRun open-source LLMs, embedding models, and image models at the edge. Use it as your agent's model provider.Learn more](https://developers.cloudflare.com/workers-ai/)[Worker LoaderLoad user-generated code into isolated Workers on demand. The secure sandbox behind Code Mode.Learn more](https://developers.cloudflare.com/workers/runtime-apis/bindings/worker-loader/)

## Other agents

[![](https://developers.cloudflare.com/icons/agents/claude/light.svg)![](https://developers.cloudflare.com/icons/agents/claude/dark.svg)AnthropicClaude CodeTerminal-based coding agent that understands your codebase, runs commands, edits files, and manages git. Made by Anthropic.View guide](https://developers.cloudflare.com/agent-setup/claude-code/)[![](https://developers.cloudflare.com/icons/agents/codex/light.svg)![](https://developers.cloudflare.com/icons/agents/codex/dark.svg)OpenAICodexOpenAI coding agent available as a terminal CLI and desktop app. It reads and writes files, runs commands, and browses the web in a sandbox.View guide](https://developers.cloudflare.com/agent-setup/codex/)[![](https://developers.cloudflare.com/icons/agents/cursor/light.svg)![](https://developers.cloudflare.com/icons/agents/cursor/dark.svg)CursorCursorAI-first IDE built on VS Code with multi-file Composer edits and background agents. Made by Cursor.View guide](https://developers.cloudflare.com/agent-setup/cursor/)[![](https://developers.cloudflare.com/icons/agents/copilot/light.svg)![](https://developers.cloudflare.com/icons/agents/copilot/dark.svg)GitHubGitHub CopilotEditor extension and CLI with agent mode, workspace context, and native PR integration. Made by GitHub.View guide](https://developers.cloudflare.com/agent-setup/github-copilot/)[![](https://developers.cloudflare.com/icons/agents/opencode/light.svg)![](https://developers.cloudflare.com/icons/agents/opencode/dark.svg)AnomalyOpenCodeOpen-source terminal agent with a rich TUI that works with 75+ LLMs. Made by Anomaly.View guide](https://developers.cloudflare.com/agent-setup/opencode/)[![](https://developers.cloudflare.com/icons/agents/pi/light.svg)![](https://developers.cloudflare.com/icons/agents/pi/dark.svg)EarendilPiMinimal, extensible agent harness that you can make your own. Made by Earendil.View guide](https://developers.cloudflare.com/agent-setup/pi/)[![](https://developers.cloudflare.com/icons/agents/vibe/light.svg)![](https://developers.cloudflare.com/icons/agents/vibe/dark.svg)Mistral AIVibeCoding agent for terminal, IDE, and cloud workflows that reads files, runs commands, writes code, and opens pull requests. Made by Mistral AI.View guide](https://developers.cloudflare.com/agent-setup/vibe/)[![](https://developers.cloudflare.com/icons/agents/devin/light.svg)![](https://developers.cloudflare.com/icons/agents/devin/dark.svg)CognitionDevinA full IDE with an agent manager built in — the command center for managing all your agents in one place. Made by Cognition.View guide](https://developers.cloudflare.com/agent-setup/devin/)[![](https://developers.cloudflare.com/icons/agents/visual-studio-code/light.svg)![](https://developers.cloudflare.com/icons/agents/visual-studio-code/dark.svg)MicrosoftVisual Studio CodeFree, open-source code editor with native Model Context Protocol (MCP) client support and Copilot Chat integration. Made by Microsoft.View guide](https://developers.cloudflare.com/agent-setup/visual-studio-code/)[![](https://developers.cloudflare.com/icons/agents/command-code/light.svg)![](https://developers.cloudflare.com/icons/agents/command-code/dark.svg)Command CodeCommand CodeCommand Code is one of the most used coding agents for open models. It automatically learns your coding taste and self-improves as you work.View guide](https://developers.cloudflare.com/agent-setup/command-code/)[![](https://developers.cloudflare.com/icons/agents/bionic/light.svg)![](https://developers.cloudflare.com/icons/agents/bionic/dark.svg)LM StudioBionicPowerful agent for coding and work. Natively local, with open models in the cloud. By LM Studio.View guide](https://developers.cloudflare.com/agent-setup/bionic/)[![](https://developers.cloudflare.com/icons/agents/factory/light.svg)![](https://developers.cloudflare.com/icons/agents/factory/dark.svg)FactoryDroidModel-agnostic coding agent that plans, edits files, runs commands, and automates CI, from the terminal, desktop app, or cloud. Made by Factory.View guide](https://developers.cloudflare.com/agent-setup/droid/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agent-setup/antigravity-cli.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
