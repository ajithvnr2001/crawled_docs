---
url: https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/
title: Wrangler commands \u00b7 Cloudflare Basin Pipelines Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-31T09:04:42.708850+00:00
---

# Wrangler commands · Cloudflare Basin Pipelines Docs

> Source: https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Basin Pipelines](https://developers.cloudflare.com/basin-pipelines/)
  3. /Reference
  4. /Wrangler commands



# Wrangler commands

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewJurisdiction

Use the `basin pipelines` command family to manage resources:

npmyarnpnpm
    
    
    npx wrangler basin pipelines setup
    
    
    yarn wrangler basin pipelines setup
    
    
    pnpm wrangler basin pipelines setup

npmyarnpnpm
    
    
    npx wrangler basin pipelines streams list
    
    
    yarn wrangler basin pipelines streams list
    
    
    pnpm wrangler basin pipelines streams list

npmyarnpnpm
    
    
    npx wrangler basin pipelines sinks list
    
    
    yarn wrangler basin pipelines sinks list
    
    
    pnpm wrangler basin pipelines sinks list

npmyarnpnpm
    
    
    npx wrangler basin pipelines list
    
    
    yarn wrangler basin pipelines list
    
    
    pnpm wrangler basin pipelines list

## Jurisdiction

In Wrangler 4.178.0 or later, `--jurisdiction` (alias `-J`) specifies the jurisdiction for `basin pipelines streams create`, `basin pipelines sinks create`, and `basin pipelines setup`. The flag accepts `fedramp`. If you omit the flag, Wrangler creates resources in the default jurisdiction.

  * `streams create` creates the stream in the jurisdiction.
  * `sinks create` sets the sink's jurisdiction and checks that the R2 bucket exists in it. Generated R2 credentials are scoped to the bucket in that jurisdiction.
  * `setup` creates the stream, sink, and R2 bucket in the jurisdiction, and enables Basin Catalog in it for Basin Catalog sinks.



For setup and examples, refer to [Data location](https://developers.cloudflare.com/basin-pipelines/platform/data-location/).

[PreviousTerraform](https://developers.cloudflare.com/basin-pipelines/reference/terraform/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/basin-pipelines/reference/wrangler-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
