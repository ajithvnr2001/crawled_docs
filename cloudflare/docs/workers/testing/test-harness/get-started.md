---
url: https://developers.cloudflare.com/workers/testing/test-harness/get-started/
title: Get started \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:38.004109+00:00
---

# Get started · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/testing/test-harness/get-started/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[Testing](https://developers.cloudflare.com/workers/testing/)

  4. /[Integration test server](https://developers.cloudflare.com/workers/testing/test-harness/)
  5. /Get started



# Get started

Last updated Dec 1, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesCreate a test serverManage the test server lifecycleWrite your first test

This guide shows how to write a basic integration test for a Worker, using Vitest as the test runner.

## Prerequisites

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

You need:

  * A Worker project with a [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) file that builds with [`cf build`](https://developers.cloudflare.com/cf/projects/#build)
  * A Node.js test runner such as [Vitest ↗︎](https://vitest.dev/)
  * `@cloudflare/test-server` installed as a development dependency:



npmyarnpnpmbun
    
    
    npm i -D @cloudflare/test-server
    
    
    yarn add -D @cloudflare/test-server
    
    
    pnpm add -D @cloudflare/test-server
    
    
    bun add -d @cloudflare/test-server

Wrangler

You need:

  * A Worker project with a [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/)
  * A Node.js test runner such as [Vitest ↗︎](https://vitest.dev/)
  * `wrangler` installed as a development dependency



## Create a test server

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

The test server runs your project's Build Output, not its source, so build the project before every test run. For example, in `package.json`:
    
    
    {
    	"scripts": {
    		"test": "cf build && vitest run"
    	}
    }

If you run Vitest in watch mode, run `cf build` again after you change the Worker.

Import `createTestServer()` from `@cloudflare/test-server`. Set `projectDir` to the project's root directory.

test/index.test.jsjs
    
    
    import { createTestServer } from "@cloudflare/test-server";
    
    const server = createTestServer({
    	workers: [{ projectDir: "./" }],
    });

test/index.test.tsts
    
    
    import { createTestServer } from "@cloudflare/test-server";
    
    const server = createTestServer({
    	workers: [{ projectDir: "./" }],
    });

Wrangler

Import `createTestHarness()` from `wrangler`. Point the test harness at your Worker configuration file.

test/index.test.jsjs
    
    
    import { createTestHarness } from "wrangler";
    
    const server = createTestHarness({
    	workers: [{ configPath: "./wrangler.jsonc" }],
    });

test/index.test.tsts
    
    
    import { createTestHarness } from "wrangler";
    
    const server = createTestHarness({
    	workers: [{ configPath: "./wrangler.jsonc" }],
    });

## Manage the test server lifecycle

For simplicity, we will reuse a single server for the test suite and reset it after each test. You can also start a new server for each test if the tests do not share the same configuration.

test/index.test.jsjs
    
    
    import { afterAll, afterEach, beforeAll } from "vitest";
    
    beforeAll(async () => {
    	// Start the server before all tests
    	await server.listen();
    });
    
    afterEach(async () => {
    	// Recreates storage and restores the original Worker options after each test
    	await server.reset();
    });
    
    afterAll(async () => {
    	// Close the server after all tests
    	await server.close();
    });

test/index.test.tsts
    
    
    import { afterAll, afterEach, beforeAll } from "vitest";
    
    beforeAll(async () => {
    	// Start the server before all tests
    	await server.listen();
    });
    
    afterEach(async () => {
    	// Recreates storage and restores the original Worker options after each test
    	await server.reset();
    });
    
    afterAll(async () => {
    	// Close the server after all tests
    	await server.close();
    });

## Write your first test

Use the [helpers](https://developers.cloudflare.com/workers/testing/test-harness/interact-with-workers/) provided by the test server to interact with the Worker and assert its behavior. For example, you can call `server.fetch()` to send a request to the Worker and assert against its response.

test/index.test.jsjs
    
    
    import { test } from "vitest";
    
    test("responds", async ({ expect }) => {
    	const response = await server.fetch("/");
    	expect(await response.text()).toBe("Hello World");
    });

test/index.test.tsts
    
    
    import { test } from "vitest";
    
    test("responds", async ({ expect }) => {
    	const response = await server.fetch("/");
    	expect(await response.text()).toBe("Hello World");
    });

[PreviousOverview](https://developers.cloudflare.com/workers/testing/test-harness/)[NextConfigure the test server](https://developers.cloudflare.com/workers/testing/test-harness/configure/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/testing/test-harness/get-started.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
