---
url: https://developers.cloudflare.com/pages/functions/source-maps/
title: Source maps and stack traces \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:43.968319+00:00
---

# Source maps and stack traces · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/source-maps/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Source maps and stack traces



# Source maps and stack traces

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSource MapsStack tracesLimitsRelated resources

[Stack traces ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack) help with debugging your code when your application encounters an unhandled exception. Stack traces show you the specific functions that were called, in what order, from which line and file, and with what arguments.

Most JavaScript code is first bundled, often transpiled, and then minified before being deployed to production. This process creates smaller bundles to optimize performance and converts code from TypeScript to Javascript if needed.

Source maps translate compiled and minified code back to the original code that you wrote. Source maps are combined with the stack trace returned by the JavaScript runtime to present you with a stack trace.

Note

Uploading source maps for Pages is in open beta and requires Wrangler version 3.60.0 or later.

## Source Maps

To enable source maps, provide the `--upload-source-maps` flag to [`wrangler pages deploy`](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-deploy) or add the following to your Pages application's [Wrangler configuration file](https://developers.cloudflare.com/pages/functions/wrangler-configuration/) if you are using the Pages build environment:
    
    
    {
    	"upload_source_maps": true
    }
    
    
    upload_source_maps = true

When uploading source maps is enabled, Wrangler automatically generates and uploads source map files when you run [`wrangler pages deploy`](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-deploy).

## Stack traces

When your application throws an uncaught exception, Cloudflare fetches the source map and uses it to map the stack trace of the exception back to lines of your application's original source code.

You can then view the stack trace when streaming [real-time logs](https://developers.cloudflare.com/pages/functions/debugging-and-logging/).

Note

The source map is retrieved after your Pages Function invocation completes — it is an asynchronous process that does not impact your application's CPU utilization or performance. Source maps are not accessible inside the application at runtime; if you `console.log()` the [`stack` property ↗︎](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/stack), you will not get a deobfuscated stack trace.

## Limits

Description | Limit  
---|---  
Maximum source map size, gzipped | 15 MiB  
Maximum source map size, encoded (uncompressed) | 60 MiB  
  
## Related resources

  * [Real-time logs](https://developers.cloudflare.com/pages/functions/debugging-and-logging/) \- Learn how to capture Pages logs in real-time.



[PreviousSmart Placement](https://developers.cloudflare.com/pages/functions/smart-placement/)[NextTutorials](https://developers.cloudflare.com/pages/tutorials/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/source-maps.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
