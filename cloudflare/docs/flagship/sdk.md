---
url: https://developers.cloudflare.com/flagship/sdk/
title: OpenFeature SDK \u00b7 Cloudflare Flagship docs
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.792821+00:00
---

# OpenFeature SDK · Cloudflare Flagship docs

> Source: https://developers.cloudflare.com/flagship/sdk/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Flagship](https://developers.cloudflare.com/flagship/)
  3. /OpenFeature SDK



# OpenFeature SDK

Last updated Dec 23, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSDKsContext supportInstallationNext steps

Evaluate Flagship feature flags using OpenFeature.

[OpenFeature ↗︎](https://openfeature.dev/) is the CNCF standard for feature flag interfaces. It provides a vendor-neutral API so you can switch between flag providers without changing evaluation code.

Flagship provides official OpenFeature-compatible SDKs for TypeScript, Python, Go, and Rust. The source code is available on [GitHub ↗︎](https://github.com/cloudflare/flagship).

SDK | Package | Runtime | Evaluation modes  
---|---|---|---  
TypeScript | [`@cloudflare/flagship` ↗︎](https://www.npmjs.com/package/@cloudflare/flagship) | Workers, Node.js, browsers | Workers binding, HTTP, local evaluation, browser prefetch cache  
Python | [`cloudflare-flagship` ↗︎](https://pypi.org/project/cloudflare-flagship/) | Python server applications | HTTP, local evaluation  
Go | [`github.com/cloudflare/flagship/sdks/go` ↗︎](https://pkg.go.dev/github.com/cloudflare/flagship/sdks/go) | Go server applications | HTTP, local evaluation  
Rust | [`cloudflare-flagship` ↗︎](https://crates.io/crates/cloudflare-flagship) | Async Rust server applications | HTTP, local evaluation  
  
For languages without an official SDK, such as .NET, use an [OpenFeature Remote Evaluation Protocol (OFREP) provider](https://developers.cloudflare.com/flagship/sdk/ofrep/). OFREP providers evaluate flags over HTTP and do not support local evaluation or the Workers binding.

## SDKs

Flagship SDKs are organized by language. The TypeScript SDK has separate setup guides for server-side and browser usage because they use different OpenFeature packages and runtime behavior.

  * [TypeScript Server SDK](https://developers.cloudflare.com/flagship/sdk/server-provider/) — For Workers, Node.js, and other server-side JavaScript runtimes.
  * [TypeScript Client SDK](https://developers.cloudflare.com/flagship/sdk/client-provider/) — For browser applications that need synchronous OpenFeature web SDK evaluation.
  * [Python SDK](https://developers.cloudflare.com/flagship/sdk/python/) — For Python server applications.
  * [Go SDK](https://developers.cloudflare.com/flagship/sdk/go/) — For Go server applications.
  * [Rust SDK](https://developers.cloudflare.com/flagship/sdk/rust/) — For async Rust server applications.
  * [OFREP providers](https://developers.cloudflare.com/flagship/sdk/ofrep/) — For .NET and other languages without an official SDK.



Note

If you are running inside a Cloudflare Worker, the [binding](https://developers.cloudflare.com/flagship/binding/) is the recommended approach because it avoids HTTP overhead. You can also [pass the binding to the OpenFeature SDK](https://developers.cloudflare.com/flagship/sdk/server-provider/) to get the best of both. Use the SDK without a binding when running in non-Worker runtimes like Node.js or the browser.

## Context support

The TypeScript, Python, and Go SDKs support structured context from version `0.6.0`. The Rust SDK supports it in all versions. Context support depends on the evaluation client and transport:

Client or API | Context support  
---|---  
Direct Workers binding | Recursive JSON values; valid `Date` values normalize to strings  
TypeScript server provider | Recursive JSON values and `Date`, with binding or HTTP evaluation  
TypeScript client provider | Recursive JSON values and `Date`  
Python provider | Recursive JSON values and `datetime`  
Go provider | Recursive JSON values and `time.Time`  
Rust provider | Recursive JSON values and OpenFeature date-time values  
OFREP providers | Recursive JSON values  
Cloudflare CLI (`cf`) | Recursive JSON with `flags evaluate --context` (`POST`); `evaluate get` (`GET`) accepts only `--targeting-key` as context.  
Wrangler | String values from each `--context` argument  
Evaluation API `POST` | Recursive JSON values  
  
The SDKs send structured context over HTTP using `POST`. Context containing only strings, numbers, booleans, or dates uses `GET` query parameters. Dates normalize to strings, including within nested objects and arrays.

Use the [evaluation API `POST` endpoint](https://developers.cloudflare.com/flagship/reference/evaluation-api/#send-structured-json-context) when sending structured context without an SDK.

## Installation

For TypeScript server-side usage:

npmyarnpnpmbun
    
    
    npm i @cloudflare/flagship @openfeature/server-sdk
    
    
    yarn add @cloudflare/flagship @openfeature/server-sdk
    
    
    pnpm add @cloudflare/flagship @openfeature/server-sdk
    
    
    bun add @cloudflare/flagship @openfeature/server-sdk

For TypeScript browser usage:

npmyarnpnpmbun
    
    
    npm i @cloudflare/flagship @openfeature/web-sdk
    
    
    yarn add @cloudflare/flagship @openfeature/web-sdk
    
    
    pnpm add @cloudflare/flagship @openfeature/web-sdk
    
    
    bun add @cloudflare/flagship @openfeature/web-sdk

For Python:
    
    
    uv add cloudflare-flagship

For Go:
    
    
    go get github.com/cloudflare/flagship/sdks/go

For Rust:
    
    
    cargo add cloudflare-flagship

## Next steps

  * Set up the [server provider](https://developers.cloudflare.com/flagship/sdk/server-provider/) for Workers, Node.js, or other server-side runtimes.
  * Set up the [client provider](https://developers.cloudflare.com/flagship/sdk/client-provider/) for browser applications.
  * Set up the [Python SDK](https://developers.cloudflare.com/flagship/sdk/python/) for Python server applications.
  * Set up the [Go SDK](https://developers.cloudflare.com/flagship/sdk/go/) for Go server applications.
  * Set up the [Rust SDK](https://developers.cloudflare.com/flagship/sdk/rust/) for async Rust server applications.
  * Use an [OFREP provider](https://developers.cloudflare.com/flagship/sdk/ofrep/) for .NET and other languages.



[PreviousMethods](https://developers.cloudflare.com/flagship/binding/methods/)[NextTypeScript Server SDK](https://developers.cloudflare.com/flagship/sdk/server-provider/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/flagship/sdk/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
