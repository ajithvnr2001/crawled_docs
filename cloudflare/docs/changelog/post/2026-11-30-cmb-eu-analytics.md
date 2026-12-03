---
url: https://developers.cloudflare.com/changelog/post/2026-11-30-cmb-eu-analytics/
title: Load balancing analytics available with Customer Metadata Boundary set to EU \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:52.112371+00:00
---

# Load balancing analytics available with Customer Metadata Boundary set to EU · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-11-30-cmb-eu-analytics/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)November 30, 2026

## Load balancing analytics available with Customer Metadata Boundary set to EU

[Load Balancing](https://developers.cloudflare.com/load-balancing/)[Data Localization Suite](https://developers.cloudflare.com/data-localization/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Load balancing analytics](https://developers.cloudflare.com/load-balancing/reference/load-balancing-analytics/) are now available for accounts with [Customer Metadata Boundary](https://developers.cloudflare.com/data-localization/metadata-boundary/) set to `EU`.

Previously, load balancing analytics were only available in the US region, so the **Load Balancing Analytics** views were empty for accounts with Customer Metadata Boundary set to `EU`. Request analytics and endpoint health events for these accounts are now stored in, and served from, the EU.

For accounts with Customer Metadata Boundary set to `EU`:

  * **Request analytics** are available in the dashboard and the API. **Overview** and **Latency** in **Traffic** > **Load Balancing Analytics** are populated, and the `loadBalancingRequestsAdaptive` and `loadBalancingRequestsAdaptiveGroups` datasets are available in the [GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/).
  * **Health events** are available in the dashboard and the API. The **Logs** view in **Traffic** > **Load Balancing Analytics** is populated, and the account-scoped [`lbHealthEvents` and `lbHealthEntitiesGroups`](https://developers.cloudflare.com/load-balancing/reference/load-balancing-analytics/#health-events) datasets are available in the GraphQL Analytics API.



Analytics for time ranges before this change might be incomplete or unavailable for these accounts.

Accounts with Customer Metadata Boundary set to `US`, and accounts without Customer Metadata Boundary, are unaffected.

For more details, refer to [Load Balancing with the Data Localization Suite](https://developers.cloudflare.com/data-localization/how-to/load-balancing/#customer-metadata-boundary).
