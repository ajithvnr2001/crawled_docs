---
url: https://developers.cloudflare.com/basin-catalog/platform/pricing/
title: Pricing \u00b7 Cloudflare Basin Catalog docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:44.803140+00:00
---

# Pricing · Cloudflare Basin Catalog docs

> Source: https://developers.cloudflare.com/basin-catalog/platform/pricing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Basin Catalog](https://developers.cloudflare.com/basin-catalog/)
  3. /Platform
  4. /Pricing



# Pricing

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBasin Catalog pricing Catalog operations Compaction Snapshot ExpirationBilling examples Example 1: Low-volume analytics table Example 2: Streaming ingest at 20 MB/sCloudflare billing policy

Note

Basin Catalog requires an active [R2 subscription](https://developers.cloudflare.com/r2/get-started/). Your account must also have a [linked payment card](https://developers.cloudflare.com/billing/get-started/create-billing-profile/).

Basin Catalog charges based on two dimensions in addition to standard [R2 storage and operations](https://developers.cloudflare.com/r2/pricing/):

  1. **Catalog operations** : Metadata operations such as creating tables, reading table metadata, and updating table properties.
  2. **Compaction data processed** : The volume of data processed and objects compacted when [automatic table compaction](https://developers.cloudflare.com/basin-catalog/table-maintenance/) is turned on.



All included usage is on a monthly basis.

## Basin Catalog pricing

| Pricing  
---|---  
**Catalog operations** |   
Included | 1 million operations / month  
Additional | $9.00 / million operations  
**Data processed (Compaction)** 1 |   
Included | 10 GB / month  
Additional (data processed) | $0.005 / GB processed  
**Objects processed (Compaction)** 1 |   
Included | 1 million objects / month  
Additional | $2.00 / million objects  
  
### Catalog operations

Catalog operations are metadata requests made to the Iceberg REST catalog, such as creating a table, retrieving table metadata, updating table properties, and listing tables in a namespace. These operations do not scan or move data.

### Compaction

When you turn on [automatic compaction](https://developers.cloudflare.com/basin-catalog/table-maintenance/), Basin Catalog periodically rewrites small data files into larger, optimized files. This improves query performance and reduces the number of files in your table. Compaction is billed on two sub-dimensions:

  * **Data processed** : The total bytes read and rewritten during compaction.
  * **Objects processed** : The number of data files compacted.



Compaction charges only apply when compaction is turned on for a table. If you have not turned on compaction, you will not incur any compaction charges.

Note

Current compaction pricing is based on binpacking, the simplest form of compaction. More compute-intensive compaction algorithms (such as sort or z-order) may be priced differently in the future.

### Snapshot Expiration

When you turn on [automatic snapshot expiration](https://developers.cloudflare.com/basin-catalog/table-maintenance/#why-do-i-need-snapshot-expiration), Basin Catalog automatically deletes old snapshots and their associated data files after a specified retention period. Snapshot expiration is free of charge and does not incur any additional costs outside of the standard R2 storage and data catalog operations charges.

## Billing examples

[R2 Standard storage pricing is increasing](https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/) to $0.0185 / GB-month on January 1, 2027, and these examples use the new rate. Existing pay-as-you-go subscriptions move to the new rate on March 15, 2027.

### Example 1: Low-volume analytics table

A user maintains a single Iceberg table with 50 GB of data. They make 500,000 catalog operations per month and have compaction turned on, which processes 20 GB across 200,000 files.

Dimension | Usage | Included | Billable | Cost  
---|---|---|---|---  
Catalog operations | 500,000 | 1,000,000 | 0 | $0.00  
Compaction (data processed) | 20 GB | 10 GB | 10 GB | $0.05  
Compaction (objects) | 200,000 | 1,000,000 | 0 | $0.00  
**Total (Data Catalog)** |  |  |  | **$0.05**  
  
Standard R2 storage charges ($0.0185 / GB-month) apply separately for the 50 GB of data stored.

### Example 2: Streaming ingest at 20 MB/s

A user streams data into an Iceberg table at 20 MB/s using [Basin Pipelines](https://developers.cloudflare.com/basin-pipelines/). Over a month (~30 days) this produces approximately 50,625 GB (~49 TB) of data, 347,000 catalog operations, and compaction processes roughly 50,625 GB across 43,200 files.

Dimension | Usage | Included | Billable | Cost  
---|---|---|---|---  
R2 storage | 50,625 GB-month | 10 GB-month | 50,615 GB-month | $936.38  
Catalog operations | 347,000 | 1,000,000 | 0 | $0.00  
Compaction (data processed) | 50,625 GB | 10 GB | 50,615 GB | $253.08  
Compaction (objects) | 43,200 | 1,000,000 | 0 | $0.00  
**Total** |  |  |  | **$1,189.46**  
  
For large-scale use cases, storage costs are typically the largest component of the bill.

## Cloudflare billing policy

To learn more about how usage is billed, refer to [Cloudflare Billing Policy](https://developers.cloudflare.com/billing/understand/billing-policy/).

## Footnotes

  1. Only applies when compaction is enabled for a table. ↩ ↩2




[PreviousMetrics and analytics](https://developers.cloudflare.com/basin-catalog/observability/metrics/)[NextRole-based access control](https://developers.cloudflare.com/basin-catalog/platform/role-based-access-control/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/basin-catalog/platform/pricing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
