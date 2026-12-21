---
url: https://developers.cloudflare.com/workers/languages/rust/crates/
title: Supported crates \u00b7 Cloudflare Workers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-21T08:35:52.682142+00:00
---

# Supported crates · Cloudflare Workers docs

> Source: https://developers.cloudflare.com/workers/languages/rust/crates/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workers](https://developers.cloudflare.com/workers/)
  3. /…

[Languages](https://developers.cloudflare.com/workers/languages/)

  4. /[Rust](https://developers.cloudflare.com/workers/languages/rust/)
  5. /Supported crates



# Supported crates

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBackgroundtimetracingreqwesttokio-postgreshyper

## Background

Learn about popular Rust crates which have been confirmed to work on Workers when using [`workers-rs` ↗︎](https://github.com/cloudflare/workers-rs) (or in some cases just `wasm-bindgen`), to write Workers in WebAssembly. Each Rust crate example includes any custom configuration that is required.

This is not an exhaustive list, many Rust crates can be compiled to the [`wasm32-unknown-unknown` ↗︎](https://doc.rust-lang.org/rustc/platform-support/wasm64-unknown-unknown.html) target that is supported by Workers. In some cases, this may require disabling default features or enabling a Wasm-specific feature. It is important to consider the addition of new dependencies, as this can significantly increase the [size](https://developers.cloudflare.com/workers/platform/limits/#worker-size) of your Worker.

## `time`

Many crates which have been made Wasm-friendly, will use the `time` crate instead of `std::time`. For the `time` crate to work in Wasm, the `wasm-bindgen` feature must be enabled to obtain timing information from JavaScript.

## `tracing`

Tracing can be enabled by using the `tracing-web` crate and the `time` feature for `tracing-subscriber`. Due to [timing limitations](https://developers.cloudflare.com/workers/reference/security-model/#step-1-disallow-timers-and-multi-threading) on Workers, spans will have identical start and end times unless they encompass I/O.

[Refer to the `tracing` example ↗︎](https://github.com/cloudflare/workers-rs/tree/main/examples/tracing) for more information.

## `reqwest`

The [`reqwest` library ↗︎](https://docs.rs/reqwest/latest/reqwest/) can be compiled to Wasm, and hooks into the JavaScript `fetch` API automatically using `wasm-bindgen`.

## `tokio-postgres`

`tokio-postgres` can be compiled to Wasm. It must be configured to use a `Socket` from `workers-rs`:

[Refer to the `tokio-postgres` example ↗︎](https://github.com/cloudflare/workers-rs/tree/main/examples/tokio-postgres) for more information.

## `hyper`

The `hyper` crate contains two HTTP clients, the lower-level `conn` module and the higher-level `Client`. The `conn` module can be used with Workers `Socket`, however `Client` requires timing dependencies which are not yet Wasm friendly.

[Refer to the `hyper` example ↗︎](https://github.com/cloudflare/workers-rs/tree/cfaabb5c021121a544c0981d05cf9317e4e03503/examples/hyper) for more information.

[PreviousOverview](https://developers.cloudflare.com/workers/languages/rust/)[NextOverview](https://developers.cloudflare.com/workers/authorization/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workers/languages/rust/crates.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
