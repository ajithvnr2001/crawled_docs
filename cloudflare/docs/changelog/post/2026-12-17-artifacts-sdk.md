---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-artifacts-sdk/
title: Introducing the Artifacts SDK \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.569122+00:00
---

# Introducing the Artifacts SDK · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-artifacts-sdk/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Introducing the Artifacts SDK

[Artifacts](https://developers.cloudflare.com/artifacts/)[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now add repository browsers, file viewers, commit logs, and diffs to your app with the [`@cloudflare/artifacts` ↗︎](https://www.npmjs.com/package/@cloudflare/artifacts) SDK and the drop-in Kumo [`Artifacts` ↗︎](https://kumo-ui.com/blocks/artifacts/) React component. Try the components live at [artifacts.cloudflare.app ↗︎](https://artifacts.cloudflare.app/).

![The Kumo Artifacts component displaying a repository file tree, branch selector, and syntax-highlighted TypeScript file](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2560,height=1400,format=webp/_astro/artifacts-ui-component.D1q7qTEz.png)

Install the SDK:

npmyarnpnpmbun
    
    
    npm i @cloudflare/artifacts
    
    
    yarn add @cloudflare/artifacts
    
    
    pnpm add @cloudflare/artifacts
    
    
    bun add @cloudflare/artifacts

Add the Kumo component to your React app:

npmyarnpnpm
    
    
    npx @cloudflare/kumo add Artifacts
    
    
    yarn dlx @cloudflare/kumo add Artifacts
    
    
    pnpx @cloudflare/kumo add Artifacts

#### New read APIs and bindings

Artifacts now also supports:

  * **`repo.listRefs()` and `GET /refs`** — List `HEAD`, branches, and tags with prefix filtering, cursor pagination, and `peeledHash` for annotated tags.
  * **Path-based`repo.readTree(opts?)` and `GET /tree`** — List directories by `ref` and `path` with optional recursion, file sizes, and cursor pagination. `readTree(hash)` also resolves commit hashes to their root tree.
  * **CORS-enabled[browser `/content` routes](https://developers.cloudflare.com/artifacts/api/rest-api/#browser-and-cors-access)** — Read refs, commit history, trees, blobs, and raw files directly from browsers over `/content/:namespace/:repo/*` using repo-scoped Bearer tokens.



Get started with the [Artifacts SDK guide](https://developers.cloudflare.com/artifacts/guides/artifacts-sdk/), explore the [live demo ↗︎](https://artifacts.cloudflare.app/), or review the [Workers binding](https://developers.cloudflare.com/artifacts/api/workers-binding/) and [REST API](https://developers.cloudflare.com/artifacts/api/rest-api/) docs.
