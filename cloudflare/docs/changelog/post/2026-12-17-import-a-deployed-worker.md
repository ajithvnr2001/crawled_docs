---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-import-a-deployed-worker/
title: Import a deployed Worker with the Cloudflare CLI \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:44.575487+00:00
---

# Import a deployed Worker with the Cloudflare CLI · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-import-a-deployed-worker/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Import a deployed Worker with the Cloudflare CLI

[Workers](https://developers.cloudflare.com/workers/)[Cloudflare CLI](https://developers.cloudflare.com/cf/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Use `cf init --from-worker` to start a local project from a deployed Worker. The Cloudflare CLI downloads the active version's code and generates a `cloudflare.config.ts` file without modifying the deployed Worker.
    
    
    cf init --from-worker my-worker

By default, the command creates a directory named after the Worker. To use a different new or empty directory, run `cf init ./local-project --from-worker my-worker`.

The import requires a single active ES module version. It does not support Python Workers, static assets, container-backed Durable Objects, or Node.js compatibility v1. It does not download secret values or data from linked resources.

For next steps, refer to [Develop, build, and deploy with the Cloudflare CLI](https://developers.cloudflare.com/cf/projects/).
