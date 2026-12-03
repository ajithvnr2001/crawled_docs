---
url: https://developers.cloudflare.com/workers/testing/test-server/
title: Integration test server \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:55.240725+00:00
---

# Integration test server · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/testing/test-server/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Testing](https://developers.cloudflare.com/workers/testing/)
  4. /Integration test server



# Integration test server

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewFeaturesGuides

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

Use `@cloudflare/test-server` to write integration tests for your Workers in any Node.js test runner. It runs each project's Build Output, which [`cf build`](https://developers.cloudflare.com/cf/projects/#build) writes, so your tests exercise what you deploy.

`@cloudflare/test-server` is experimental, and its API may change in minor versions.

[Get started](https://developers.cloudflare.com/workers/testing/test-server/get-started/)[View complete example](https://github.com/cloudflare/workers-sdk/tree/main/fixtures/create-test-server-example)

Wrangler

[`createTestHarness()`](https://developers.cloudflare.com/workers/wrangler/api/#createtestharness) is a Wrangler API for integration testing from any Node.js test runner. It runs one or more Workers from [Wrangler](https://developers.cloudflare.com/workers/wrangler/) projects or Vite projects that use the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/).

[Get started](https://developers.cloudflare.com/workers/testing/test-server/get-started/)[View complete example](https://github.com/cloudflare/workers-sdk/tree/wrangler@4.168.0/fixtures/create-test-harness-example)

## Features

  * Runs your project's production build
  * Dispatches requests and events to one or more Workers
  * Provides access to bindings and local storage from tests
  * Captures logs and diagnostic output from the Workers runtime



## Guides

### [Configure the test server](https://developers.cloudflare.com/workers/testing/test-server/configure/)

Configure Workers, test values, lifecycle hooks, and failure diagnostics.

### [Prepare test state](https://developers.cloudflare.com/workers/testing/test-server/prepare-test-state/)

Seed storage, mock outbound requests, and replace bindings.

### [Interact with Workers](https://developers.cloudflare.com/workers/testing/test-server/interact-with-workers/)

Test routes, dispatch events, control Workflows, and assert logs.

### [Integrations](https://developers.cloudflare.com/workers/testing/test-server/integrations/)

Use the test server with MSW and Playwright.

### [Migrate from createTestHarness()](https://developers.cloudflare.com/workers/testing/test-server/migrate-from-create-test-harness/)

Move tests from Wrangler's createTestHarness() to createTestServer().

[PreviousMigrate from unstable_dev](https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-from-unstable-dev/)[NextGet started](https://developers.cloudflare.com/workers/testing/test-server/get-started/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/testing/test-server/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
