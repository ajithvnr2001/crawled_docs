---
url: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/
title: Migration guides \u00b7 Cloudflare Analytics docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:53.977244+00:00
---

# Migration guides · Cloudflare Analytics docs

> Source: https://developers.cloudflare.com/analytics/graphql-api/migration-guides/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Analytics](https://developers.cloudflare.com/analytics/)
  3. /[GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/)
  4. /Migration guides



# Migration guides

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewGraphQL migrationsZone Analytics migrationsNetwork Analytics migrations

## GraphQL migrations

If you are currently using the deprecated `httpRequests1mByColoGroups` or `httpRequests1dByColoGroups` GraphQL API nodes, the [HTTP Requests by Colo Groups to HTTP Requests by Adaptive Groups](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/graphql-api-analytics/) guide will help you migrate your queries to use the `httpRequestsAdaptiveGroups` node.

If your queries return GraphQL deprecation warnings, refer to [Migrate deprecated GraphQL names](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/deprecated-graphql-names/) for warning formats and migration guidance.

## Zone Analytics migrations

If you are currently using the Zone Analytics API, the following guide will help you migrate your queries to the new GraphQL Analytics API:

  * [Zone Analytics to GraphQL Analytics](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics/)
  * [Zone Analytics Colos Endpoint to GraphQL Analytics](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/zone-analytics-colos/)



## Network Analytics migrations

If you are currently using the Network Analytics v1 (NAv1) GraphQL nodes, the [Network Analytics v1 to Network Analytics v2](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/network-analytics-v2/) guide will help you migrate your queries to the new Network Analytics v2.

[PreviousQuerying Workers Metrics with GraphQL](https://developers.cloudflare.com/analytics/graphql-api/tutorials/querying-workers-metrics/)[NextHTTP Requests by Colo Groups to HTTP Requests by Adaptive Groups](https://developers.cloudflare.com/analytics/graphql-api/migration-guides/graphql-api-analytics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/analytics/graphql-api/migration-guides/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
