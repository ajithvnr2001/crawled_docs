---
url: https://developers.cloudflare.com/sandbox/sdk/configuration/
title: Configuration (Sandbox SDK 0.x) \u00b7 Cloudflare Sandboxes docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:52.064811+00:00
---

# Configuration (Sandbox SDK 0.x) · Cloudflare Sandboxes docs

> Source: https://developers.cloudflare.com/sandbox/sdk/configuration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Sandboxes](https://developers.cloudflare.com/sandbox/)
  3. /[Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/)
  4. /Configuration



# Configuration

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRelated resources

Note

This page documents Sandbox SDK 0.x for existing applications. For new applications, refer to [Sandboxes](https://developers.cloudflare.com/sandbox/). To move an existing application to `@cloudflare/sandbox` 1.0, refer to [Migrate from Sandbox SDK 0.x](https://developers.cloudflare.com/sandbox/sdk/migrate/).

Configure your Sandbox SDK deployment with `cloudflare.config.ts` or Wrangler, customize container images, and manage environment variables.

### [Worker configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/)

Configure Durable Objects exports, bindings, container images, and Worker settings in cloudflare.config.ts or wrangler.jsonc.

### [Dockerfile reference](https://developers.cloudflare.com/sandbox/sdk/configuration/dockerfile/)

Customize the sandbox container image with your own packages, tools, and configurations.

### [Environment variables](https://developers.cloudflare.com/sandbox/sdk/configuration/environment-variables/)

Pass configuration and secrets to your sandboxes using environment variables.

### [Transport modes](https://developers.cloudflare.com/sandbox/sdk/configuration/transport/)

Configure HTTP or RPC transport to optimize communication and avoid subrequest limits.

### [Sandbox options](https://developers.cloudflare.com/sandbox/sdk/configuration/sandbox-options/)

Configure sandbox behavior with options like `keepAlive` for long-running processes.

## Related resources

  * [Get Started guide](https://developers.cloudflare.com/sandbox/sdk/get-started/) \- Initial setup walkthrough
  * [Wrangler documentation](https://developers.cloudflare.com/workers/wrangler/) \- Complete Wrangler reference
  * [Docker documentation ↗︎](https://docs.docker.com/engine/reference/builder/) \- Dockerfile syntax
  * [Security model](https://developers.cloudflare.com/sandbox/sdk/concepts/security/) \- Understanding environment isolation



[PreviousDirectory backups](https://developers.cloudflare.com/sandbox/sdk/concepts/backup-restore/)[NextWrangler configuration](https://developers.cloudflare.com/sandbox/sdk/configuration/wrangler/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/sandbox/sdk/configuration/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
