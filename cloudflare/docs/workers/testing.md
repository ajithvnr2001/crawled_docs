---
url: https://developers.cloudflare.com/workers/testing/
title: Testing \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:38.296064+00:00
---

# Testing · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/testing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /Testing



# Testing

Last updated Dec 1, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewUnit testsIntegration tests

The Workers platform provides complementary tools for testing different parts of your application. For most projects, use the [Workers Vitest integration](https://developers.cloudflare.com/workers/testing/vitest-integration/) for unit tests and the [test server](https://developers.cloudflare.com/workers/testing/test-harness/) for integration tests.

Miniflare is not a hardened sandbox

Do not use Miniflare to run untrusted or potentially malicious Worker code directly on your machine. Run the entire development process inside an appropriate secure sandbox, such as a virtual machine.

Miniflare starts a local [`workerd` ↗︎](https://github.com/cloudflare/workerd#warning-workerd-is-not-a-hardened-sandbox) process. This warning applies to default local execution with `wrangler dev`, `vite dev`, `vite preview`, direct Miniflare use, and Miniflare-based testing tools. Setting `remote: true` on a binding changes which resource your code accesses, but your Worker code still executes locally. By contrast, legacy `wrangler dev --remote` executes your Worker code on Cloudflare.

Miniflare is not a security boundary for untrusted code. Although `workerd` attempts to restrict Worker code to configured resources, an implementation bug could allow code to escape those restrictions. The hosted Workers platform applies [additional layers of defense in depth](https://developers.cloudflare.com/workers/reference/security-model/) that Miniflare does not provide locally.

## Unit tests

Use the [Workers Vitest integration](https://developers.cloudflare.com/workers/testing/vitest-integration/) for fast feedback while testing individual functions and modules. Tests run inside the Workers runtime, so your test code can access bindings and runtime APIs directly.

The Workers Vitest integration provides:

  * Fast feedback while testing individual functions and modules.
  * Direct assertions against binding state, such as values written to KV, R2, D1, or Durable Objects.
  * Direct calls to Durable Objects and other runtime APIs.



To set up unit tests, refer to [Write your first Vitest test](https://developers.cloudflare.com/workers/testing/vitest-integration/write-your-first-test/). To check which bindings run offline in Miniflare and how to mock remote-only bindings such as Workers AI and Vectorize in CI, refer to [Offline and local binding support](https://developers.cloudflare.com/workers/testing/vitest-integration/#offline-and-local-binding-support).

## Integration tests

Use the [test server](https://developers.cloudflare.com/workers/testing/test-harness/) to exercise one or more Workers as a whole and test how they interact with each other and with external services.

The test server provides:

  * Confidence from exercising production Worker builds.
  * Coverage through configured HTTP routes across Workers.
  * Compatibility with any Node.js test runner and tools such as Playwright or MSW.



To set up integration tests, refer to [Get started with the test server](https://developers.cloudflare.com/workers/testing/test-harness/get-started/).

[PreviousSource maps and stack traces](https://developers.cloudflare.com/workers/observability/source-maps/)[NextOverview](https://developers.cloudflare.com/workers/testing/vitest-integration/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/testing/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
