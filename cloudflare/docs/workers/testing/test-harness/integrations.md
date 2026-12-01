---
url: https://developers.cloudflare.com/workers/testing/test-harness/integrations/
title: Integrations \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:37.876583+00:00
---

# Integrations · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/testing/test-harness/integrations/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[Testing](https://developers.cloudflare.com/workers/testing/)

  4. /[Integration test server](https://developers.cloudflare.com/workers/testing/test-harness/)
  5. /Integrations



# Integrations

Last updated Dec 1, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewMock Service WorkerPlaywright

You can use the test server with existing tools in the Node.js ecosystem. The examples on this page show common integration patterns that you can adapt to your test setup.

## Mock Service Worker

If your Worker makes outbound `fetch()` requests, you can use [Mock Service Worker (MSW) ↗︎](https://mswjs.io/) to intercept them and return predictable responses. MSW provides reusable request handlers that can be shared across tests.

For example, you can start MSW before the tests, reject unhandled requests, and reset handlers after each test:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI
    
    
    import { afterAll, afterEach, beforeAll, test } from "vitest";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestServer } from "@cloudflare/test-server";
    
    const network = setupServer();
    const server = createTestServer({
    	workers: [{ projectDir: "./" }],
    });
    
    beforeAll(async () => {
    	network.listen({ onUnhandledRequest: "error" });
    	await server.listen();
    });
    
    afterEach(async () => {
    	network.resetHandlers();
    	await server.reset();
    });
    
    afterAll(async () => {
    	network.close();
    	await server.close();
    });
    
    test("loads a user profile", async ({ expect }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	const worker = server.getWorker();
    	const response = await worker.fetch("/users/123");
    	expect(await response.json()).toEqual({ id: "123", name: "Ada" });
    });
    
    
    import { afterAll, afterEach, beforeAll, test } from "vitest";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestServer } from "@cloudflare/test-server";
    
    const network = setupServer();
    const server = createTestServer({
    	workers: [{ projectDir: "./" }],
    });
    
    beforeAll(async () => {
    	network.listen({ onUnhandledRequest: "error" });
    	await server.listen();
    });
    
    afterEach(async () => {
    	network.resetHandlers();
    	await server.reset();
    });
    
    afterAll(async () => {
    	network.close();
    	await server.close();
    });
    
    test("loads a user profile", async ({ expect }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	const worker = server.getWorker();
    	const response = await worker.fetch("/users/123");
    	expect(await response.json()).toEqual({ id: "123", name: "Ada" });
    });

Wrangler
    
    
    import { afterAll, afterEach, beforeAll, test } from "vitest";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestHarness } from "wrangler";
    
    const network = setupServer();
    const server = createTestHarness({
    	workers: [{ configPath: "./wrangler.jsonc" }],
    });
    
    beforeAll(async () => {
    	network.listen({ onUnhandledRequest: "error" });
    	await server.listen();
    });
    
    afterEach(async () => {
    	network.resetHandlers();
    	await server.reset();
    });
    
    afterAll(async () => {
    	network.close();
    	await server.close();
    });
    
    test("loads a user profile", async ({ expect }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	const worker = server.getWorker();
    	const response = await worker.fetch("/users/123");
    	expect(await response.json()).toEqual({ id: "123", name: "Ada" });
    });
    
    
    import { afterAll, afterEach, beforeAll, test } from "vitest";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestHarness } from "wrangler";
    
    const network = setupServer();
    const server = createTestHarness({
    	workers: [{ configPath: "./wrangler.jsonc" }],
    });
    
    beforeAll(async () => {
    	network.listen({ onUnhandledRequest: "error" });
    	await server.listen();
    });
    
    afterEach(async () => {
    	network.resetHandlers();
    	await server.reset();
    });
    
    afterAll(async () => {
    	network.close();
    	await server.close();
    });
    
    test("loads a user profile", async ({ expect }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	const worker = server.getWorker();
    	const response = await worker.fetch("/users/123");
    	expect(await response.json()).toEqual({ id: "123", name: "Ada" });
    });

## Playwright

If you are building a web application and want to verify user flows in a real browser, use [Playwright ↗︎](https://playwright.dev/) with the test server. Playwright can navigate pages, interact with the user interface, and verify the behavior of your Workers project end to end.

A Playwright fixture can start the test server before browser tests. If you want to mock outbound `fetch()` requests, you can also use MSW to intercept them at the same time.

The following fixture sets the Playwright `baseURL`, exposes MSW and the test server to tests, and resets storage state after each test.

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

tests/playwright.test.jsjs
    
    
    import { test as base, expect } from "@playwright/test";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestServer } from "@cloudflare/test-server";
    
    const test = base.extend({
    	network: [
    		async ({}, use) => {
    			const network = setupServer();
    			network.listen({ onUnhandledRequest: "error" });
    			await use(network);
    			network.close();
    		},
    		{ scope: "worker" },
    	],
    
    	server: [
    		async ({}, use) => {
    			const server = createTestServer({
    				workers: [
    					// Run `cf build` in each project first
    					{ projectDir: "./workers/web" },
    					{ projectDir: "./workers/api" },
    				],
    			});
    
    			await server.listen();
    			await use(server);
    			await server.close();
    		},
    		{ scope: "worker" },
    	],
    
    	baseURL: async ({ server }, use) => {
    		const { url } = await server.listen();
    		await use(url.href);
    	},
    
    	reset: [
    		async ({ network, server }, use, testInfo) => {
    			await use();
    
    			if (testInfo.status !== testInfo.expectedStatus) {
    				server.debug();
    			}
    
    			network.resetHandlers();
    			await server.reset();
    		},
    		{ auto: true },
    	],
    });
    
    test("renders a user profile", async ({ page, network }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	await page.goto("/users/123");
    	await expect(page.getByText("Profile: Ada")).toBeVisible();
    });

tests/playwright.test.tsts
    
    
    import { test as base, expect } from "@playwright/test";
    import { http, HttpResponse } from "msw";
    import { setupServer, type SetupServerApi } from "msw/node";
    import { createTestServer, type TestServer } from "@cloudflare/test-server";
    
    type TestFixtures = {
    	reset: void;
    };
    
    type WorkerFixtures = {
    	network: SetupServerApi;
    	server: TestServer;
    };
    
    const test = base.extend<TestFixtures, WorkerFixtures>({
    	network: [
    		async ({}, use) => {
    			const network = setupServer();
    			network.listen({ onUnhandledRequest: "error" });
    			await use(network);
    			network.close();
    		},
    		{ scope: "worker" },
    	],
    
    	server: [
    		async ({}, use) => {
    			const server = createTestServer({
    				workers: [
    					// Run `cf build` in each project first
    					{ projectDir: "./workers/web" },
    					{ projectDir: "./workers/api" },
    				],
    			});
    
    			await server.listen();
    			await use(server);
    			await server.close();
    		},
    		{ scope: "worker" },
    	],
    
    	baseURL: async ({ server }, use) => {
    		const { url } = await server.listen();
    		await use(url.href);
    	},
    
    	reset: [
    		async ({ network, server }, use, testInfo) => {
    			await use();
    
    			if (testInfo.status !== testInfo.expectedStatus) {
    				server.debug();
    			}
    
    			network.resetHandlers();
    			await server.reset();
    		},
    		{ auto: true },
    	],
    });
    
    test("renders a user profile", async ({ page, network }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	await page.goto("/users/123");
    	await expect(page.getByText("Profile: Ada")).toBeVisible();
    });

Wrangler

tests/playwright.test.jsjs
    
    
    import { test as base, expect } from "@playwright/test";
    import { http, HttpResponse } from "msw";
    import { setupServer } from "msw/node";
    import { createTestHarness } from "wrangler";
    
    const test = base.extend({
    	network: [
    		async ({}, use) => {
    			const network = setupServer();
    			network.listen({ onUnhandledRequest: "error" });
    			await use(network);
    			network.close();
    		},
    		{ scope: "worker" },
    	],
    
    	server: [
    		async ({}, use) => {
    			const server = createTestHarness({
    				workers: [
    					{ configPath: "./dist/web_worker/wrangler.json" },
    					{ configPath: "./dist/api_worker/wrangler.json" },
    				],
    			});
    
    			await server.listen();
    			await use(server);
    			await server.close();
    		},
    		{ scope: "worker" },
    	],
    
    	baseURL: async ({ server }, use) => {
    		const { url } = await server.listen();
    		await use(url.href);
    	},
    
    	reset: [
    		async ({ network, server }, use, testInfo) => {
    			await use();
    
    			if (testInfo.status !== testInfo.expectedStatus) {
    				server.debug();
    			}
    
    			network.resetHandlers();
    			await server.reset();
    		},
    		{ auto: true },
    	],
    });
    
    test("renders a user profile", async ({ page, network }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	await page.goto("/users/123");
    	await expect(page.getByText("Profile: Ada")).toBeVisible();
    });

tests/playwright.test.tsts
    
    
    import { test as base, expect } from "@playwright/test";
    import { http, HttpResponse } from "msw";
    import { setupServer, type SetupServerApi } from "msw/node";
    import { createTestHarness, type TestHarness } from "wrangler";
    
    type TestFixtures = {
    	reset: void;
    };
    
    type WorkerFixtures = {
    	network: SetupServerApi;
    	server: TestHarness;
    };
    
    const test = base.extend<TestFixtures, WorkerFixtures>({
    	network: [
    		async ({}, use) => {
    			const network = setupServer();
    			network.listen({ onUnhandledRequest: "error" });
    			await use(network);
    			network.close();
    		},
    		{ scope: "worker" },
    	],
    
    	server: [
    		async ({}, use) => {
    			const server = createTestHarness({
    				workers: [
    					{ configPath: "./dist/web_worker/wrangler.json" },
    					{ configPath: "./dist/api_worker/wrangler.json" },
    				],
    			});
    
    			await server.listen();
    			await use(server);
    			await server.close();
    		},
    		{ scope: "worker" },
    	],
    
    	baseURL: async ({ server }, use) => {
    		const { url } = await server.listen();
    		await use(url.href);
    	},
    
    	reset: [
    		async ({ network, server }, use, testInfo) => {
    			await use();
    
    			if (testInfo.status !== testInfo.expectedStatus) {
    				server.debug();
    			}
    
    			network.resetHandlers();
    			await server.reset();
    		},
    		{ auto: true },
    	],
    });
    
    test("renders a user profile", async ({ page, network }) => {
    	network.use(
    		http.get("http://identity.example.com/profile/:id", ({ params }) => {
    			return HttpResponse.json({ id: params.id, name: "Ada" });
    		}),
    	);
    
    	await page.goto("/users/123");
    	await expect(page.getByText("Profile: Ada")).toBeVisible();
    });

[PreviousInteract with Workers](https://developers.cloudflare.com/workers/testing/test-harness/interact-with-workers/)[NextMigrate from createTestHarness()](https://developers.cloudflare.com/workers/testing/test-harness/migrate-from-create-test-harness/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/testing/test-harness/integrations.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
