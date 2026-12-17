---
url: https://developers.cloudflare.com/workers/testing/vitest-integration/
title: Vitest integration \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:51.416887+00:00
---

# Vitest integration · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/testing/vitest-integration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /[Testing](https://developers.cloudflare.com/workers/testing/)
  4. /Vitest integration



# Vitest integration

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewOffline and local binding support Run tests offline in CI Test federated credentials and OIDC tokens offline

For most users, Cloudflare recommends using the Workers Vitest integration for unit testing Workers and [Pages Functions](https://developers.cloudflare.com/pages/functions/) projects. [Vitest ↗︎](https://vitest.dev/) is a popular JavaScript testing framework featuring a fast watch mode, Jest compatibility, and default TypeScript support. Cloudflare provides the `@cloudflare/vitest-plugin` Vite plugin, which runs your Vitest tests inside the Workers runtime.

The Workers Vitest integration:

  * Supports both **unit tests** and **integration tests**.
  * Provides direct access to Workers runtime APIs and bindings.
  * Implements isolated per-test-file storage.
  * Runs tests in a local Workers runtime using [Miniflare](https://developers.cloudflare.com/workers/testing/miniflare/).
  * Leverages Vitest's hot-module reloading for near instant reruns.
  * Supports projects with multiple Workers.

[Write your first test](https://developers.cloudflare.com/workers/testing/vitest-integration/write-your-first-test/)

If you use `@cloudflare/vitest-pool-workers`, refer to [Migrate to Vitest plugin](https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/).

## Offline and local binding support

`@cloudflare/vitest-plugin` runs tests inside a local `workerd` runtime. Miniflare simulates many storage and compute bindings without a network connection. Other bindings have limited local support or need a [remote connection](https://developers.cloudflare.com/workers/local-development/#remote-bindings) unless you mock them.

Binding | Offline support in Vitest | Notes and testing strategy  
---|---|---  
**KV** , **D1** , **R2** , **Durable Objects** , **Queues** , **Workflows** | Simulated locally | Use [`cloudflare:test` helpers](https://developers.cloudflare.com/workers/testing/vitest-integration/test-apis/) to apply D1 migrations, run Durable Object alarms, or inspect Workflows.  
**Service Bindings** , **Rate Limiting** | Simulated locally | For service bindings, configure auxiliary Workers under `miniflare.workers` or override handlers with `miniflare.serviceBindings`.  
**Email (`send_email`)** | Simulated locally, no delivery | Miniflare [logs outgoing emails and saves message content and attachments to local files](https://developers.cloudflare.com/email-service/observability/local-development/sending/). Spy on `send()` to check payloads or mock errors.  
**Static Assets (`ASSETS`)** | Direct binding calls | Call `env.ASSETS.fetch()` to serve configured local files. `exports.default.fetch()` calls the Worker handler directly and skips asset routing. Use [`createTestHarness()`](https://developers.cloudflare.com/workers/testing/test-server/) to test asset-first routing.  
**Images** | Limited local simulation | The [local simulator](https://developers.cloudflare.com/images/optimization/binding/#interact-with-your-images-binding-locally) supports `.info()` and a subset of transformations, such as resizing and rotation. Use `remote: true` for the full Images API.  
**Browser Run** | Local Chrome or mock | Local Chrome has [limited feature support](https://developers.cloudflare.com/browser-run/faq/#does-local-development-support-all-browser-run-features). For offline CI, cache Chrome before disconnecting and use local test pages, or mock the binding.  
**Hyperdrive** | Direct connection to a local database | Use `localConnectionString` to connect directly to a database that can run offline, or mock your database client. A [remote binding](https://developers.cloudflare.com/hyperdrive/configuration/local-development/#use-wrangler-dev-with-a-remote-binding) uses your deployed Hyperdrive configuration.  
**Workers AI** , **Media Transformations** | Remote only (mock offline) | These bindings connect remotely by default. Set `remote: true` to suppress the configuration warning. Remote calls can incur usage charges.  
**Vectorize** , **mTLS** | Remote only (mock offline) | Set `remote: true` to connect. Omitting `remote` warns and leaves the binding unavailable.  
**Federated credentials** , **OIDC tokens** | No local signer (mock offline) | Inject a fake binding before calling your Worker. For remote support and Preview tests, refer to [Local development and testing](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-identity/#local-development-and-testing).  
  
For the full per-binding breakdown across `wrangler dev`, the Cloudflare Vite plugin, and `wrangler dev --remote`, refer to [Supported bindings per development mode](https://developers.cloudflare.com/workers/local-development/bindings-per-env/).

### Run tests offline in CI

To run binding tests in CI without Cloudflare credentials or remote usage charges, disable the remote binding proxy and mock calls to remote-only bindings. For a fully offline run, also [mock outbound `fetch()` requests](https://developers.cloudflare.com/workers/testing/vitest-integration/mock-outbound-requests/) or use local resources. Disabling the proxy does not block network access.

  1. Set `remoteBindings: false` in `cloudflareTest()` to stop Vitest from starting a remote proxy session. Do not set `remote: false` on Workers AI, Media Transformations, Vectorize, or mTLS bindings. Wrangler rejects that setting because those bindings have no local implementation.

vitest.config.tsts
         
         import { cloudflareTest } from "@cloudflare/vitest-plugin";
         import { defineConfig } from "vitest/config";
         
         export default defineConfig({
         	plugins: [
         		cloudflareTest({
         			remoteBindings: false,
         			wrangler: { configPath: "./wrangler.jsonc" },
         		}),
         	],
         });

  2. Use `vi.spyOn()` only if the binding exists on `env`. If a binding is missing, inject a fake binding instead. This example uses the `/ai` and `/vectorize` routes from the [AI and Vectorize Vitest recipe ↗︎](https://github.com/cloudflare/workers-sdk/tree/main/fixtures/vitest-plugin-examples/ai-vectorize). It checks that each route calls its mock and returns the mocked result.

test/offline.spec.jsjs
         
         import { env, exports } from "cloudflare:workers";
         import { afterEach, expect, it, vi } from "vitest";
         
         afterEach(() => {
         	vi.restoreAllMocks();
         });
         
         it("returns embeddings from the Workers AI mock", async () => {
         	const embeddings = {
         		shape: [2, 2],
         		data: [
         			[0.1, 0.2],
         			[0.3, 0.4],
         		],
         	};
         	const run = vi.spyOn(env.AI, "run").mockResolvedValue(embeddings);
         
         	const response = await exports.default.fetch("https://example.com/ai");
         
         	expect(run).toHaveBeenCalledExactlyOnceWith("@cf/baai/bge-base-en-v1.5", {
         		text: [
         			"This is a story about an orange cloud",
         			"This is a story about a llama",
         		],
         	});
         	expect(await response.json()).toEqual(embeddings);
         });
         
         it("returns a mutation ID from the Vectorize mock", async () => {
         	const result = { mutationId: "test-mutation" };
         	const upsert = vi.spyOn(env.VECTORIZE, "upsert").mockResolvedValue(result);
         
         	const response = await exports.default.fetch("https://example.com/vectorize");
         
         	expect(upsert).toHaveBeenCalledExactlyOnceWith([
         		expect.objectContaining({ id: "123" }),
         		expect.objectContaining({ id: "456" }),
         	]);
         	expect(await response.json()).toEqual(result);
         });

test/offline.spec.tsts
         
         import { env, exports } from "cloudflare:workers";
         import { afterEach, expect, it, vi } from "vitest";
         
         afterEach(() => {
         	vi.restoreAllMocks();
         });
         
         it("returns embeddings from the Workers AI mock", async () => {
           const embeddings = {
             shape: [2, 2],
             data: [
               [0.1, 0.2],
               [0.3, 0.4],
             ],
           };
           const run = vi.spyOn(env.AI, "run").mockResolvedValue(embeddings);
         
           const response = await exports.default.fetch("https://example.com/ai");
         
           expect(run).toHaveBeenCalledExactlyOnceWith("@cf/baai/bge-base-en-v1.5", {
             text: [
               "This is a story about an orange cloud",
               "This is a story about a llama",
             ],
           });
           expect(await response.json()).toEqual(embeddings);
         });
         
         it("returns a mutation ID from the Vectorize mock", async () => {
           const result = { mutationId: "test-mutation" };
           const upsert = vi.spyOn(env.VECTORIZE, "upsert").mockResolvedValue(result);
         
           const response = await exports.default.fetch("https://example.com/vectorize");
         
           expect(upsert).toHaveBeenCalledExactlyOnceWith([
             expect.objectContaining({ id: "123" }),
             expect.objectContaining({ id: "456" }),
           ]);
           expect(await response.json()).toEqual(result);
         });




  * For integration tests that need full static asset routing or want to swap a binding for a dedicated mock Worker, use [`createTestHarness()`](https://developers.cloudflare.com/workers/testing/test-server/) with [`bindingOverrides`](https://developers.cloudflare.com/workers/testing/test-server/prepare-test-state/#mock-bindings-with-test-workers).



### Test federated credentials and OIDC tokens offline

When a binding is `undefined`, there is no method to spy on. Disable remote bindings and pass a fake binding to the handler instead. This test calls the [S3 example from the federated credentials overview](https://developers.cloudflare.com/workers/configuration/federated-credentials/) and checks both the requested object and the status the Worker returns.

test/federated.spec.jsjs
    
    
    import { expect, it, vi } from "vitest";
    import worker from "../src/index";
    
    it("reports the S3 status for the latest order", async () => {
    	const request = new Request("https://example.com/");
    	const getObject = vi
    		.fn()
    		.mockResolvedValue(new Response(null, { status: 404 }));
    	const fake = { fetch: getObject, handle: vi.fn() };
    	const response = await worker.fetch(request, { ORDERS_AWS: fake });
    
    	expect(getObject).toHaveBeenCalledExactlyOnceWith(
    		"https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json",
    	);
    	expect(await response.json()).toEqual({ s3Status: 404 });
    });

test/federated.spec.tsts
    
    
    import { expect, it, vi } from "vitest";
    import worker from "../src/index";
    
    it("reports the S3 status for the latest order", async () => {
    	const request = new Request("https://example.com/");
    	const getObject = vi.fn().mockResolvedValue(new Response(null, { status: 404 }));
    	const fake = { fetch: getObject, handle: vi.fn() };
    	const response = await worker.fetch(request, { ORDERS_AWS: fake });
    
    	expect(getObject).toHaveBeenCalledExactlyOnceWith(
    		"https://orders-bucket.s3.eu-west-1.amazonaws.com/latest.json",
    	);
    	expect(await response.json()).toEqual({ s3Status: 404 });
    });

If your handler imports `env` from `cloudflare:workers` instead of accepting an `env` argument, import `withEnv` from the same module and call `await withEnv({ ORDERS_AWS: fake }, () => worker.fetch(request))`.

For other providers, fake `fetch()`. For the AWS SDK, fake `handle()`. For [OIDC tokens](https://developers.cloudflare.com/workers/configuration/federated-credentials/oidc-tokens/), supply `getToken: vi.fn().mockResolvedValue("test-token")` and [mock the outbound request](https://developers.cloudflare.com/workers/testing/vitest-integration/mock-outbound-requests/).

[PreviousOverview](https://developers.cloudflare.com/workers/testing/)[NextWrite your first test](https://developers.cloudflare.com/workers/testing/vitest-integration/write-your-first-test/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/testing/vitest-integration/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
