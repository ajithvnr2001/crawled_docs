---
url: https://developers.cloudflare.com/basin-sql/reference/wrangler-commands/
title: Wrangler commands \u00b7 Basin SQL docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:49.274840+00:00
---

# Wrangler commands · Basin SQL docs

> Source: https://developers.cloudflare.com/basin-sql/reference/wrangler-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Basin SQL](https://developers.cloudflare.com/basin-sql/)
  3. /Reference
  4. /Wrangler commands



# Wrangler commands

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewJurisdiction

Use the `basin sql` command family to query a warehouse:

npmyarnpnpm
    
    
    npx wrangler basin sql query <WAREHOUSE_NAME> "SELECT * FROM <NAMESPACE>.<TABLE> LIMIT 10"
    
    
    yarn wrangler basin sql query <WAREHOUSE_NAME> "SELECT * FROM <NAMESPACE>.<TABLE> LIMIT 10"
    
    
    pnpm wrangler basin sql query <WAREHOUSE_NAME> "SELECT * FROM <NAMESPACE>.<TABLE> LIMIT 10"

## Jurisdiction

In Wrangler 4.174.0 or later, `--jurisdiction` (alias `-J`) specifies the jurisdiction of the R2 bucket associated with the warehouse. The flag accepts `fedramp`, which sends queries to `api.fedramp.sql.cloudflarestorage.com`. If you omit the flag, Wrangler sends queries to `api.sql.cloudflarestorage.com`.

For setup and examples, refer to [Query a FedRAMP Moderate catalog](https://developers.cloudflare.com/basin-sql/query-data/#query-a-fedramp-moderate-catalog).

[PreviousLimitations and best practices](https://developers.cloudflare.com/basin-sql/reference/limitations-best-practices/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/basin-sql/reference/wrangler-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
