---
url: https://developers.cloudflare.com/basin-catalog/platform/limits/
title: Limits \u00b7 Cloudflare Basin Catalog docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:43.938581+00:00
---

# Limits · Cloudflare Basin Catalog docs

> Source: https://developers.cloudflare.com/basin-catalog/platform/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Basin Catalog](https://developers.cloudflare.com/basin-catalog/)
  3. /Platform
  4. /Limits



# Limits

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSupported jurisdictionsCatalog names across jurisdictions

## Supported jurisdictions

Basin Catalog supports R2 buckets in the default jurisdiction and, in beta, the FedRAMP Moderate jurisdiction. For availability and setup, refer to [Jurisdictional restrictions](https://developers.cloudflare.com/basin-catalog/platform/data-location/#jurisdictional-restrictions).

## Catalog names across jurisdictions

Catalog names must be unique across all jurisdictions in your account. This is different from R2, where you can create buckets with the same name in different jurisdictions.

For example, if your account has an R2 bucket named `analytics` in the default jurisdiction and another bucket named `analytics` in the FedRAMP jurisdiction, you can create a catalog for only one of them.

[PreviousData location](https://developers.cloudflare.com/basin-catalog/platform/data-location/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/basin-catalog/platform/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
