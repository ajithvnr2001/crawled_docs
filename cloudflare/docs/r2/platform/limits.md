---
url: https://developers.cloudflare.com/r2/platform/limits/
title: Limits \u00b7 Cloudflare R2 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:19.926531+00:00
---

# Limits · Cloudflare R2 docs

> Source: https://developers.cloudflare.com/r2/platform/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[R2](https://developers.cloudflare.com/r2/)
  3. /Platform
  4. /Limits



# Limits

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRate limiting on managed public buckets through r2.devCloudflare REST APIBandwidth Request a bandwidth increase

Feature | Limit  
---|---  
Data storage per bucket | Unlimited  
Number of objects per bucket | Unlimited  
Maximum number of buckets per account | 1,000,000 by default. The first 100,000 buckets are included. Each additional bucket costs [$0.10 per month](https://developers.cloudflare.com/r2/pricing/#r2-pricing).  
Maximum rate of bucket management operations per bucket 1 | 50 per second  
Number of custom domains per bucket | 100  
Object key length | 1,024 bytes  
Object metadata size | 8,192 bytes  
Object size | 5 TiB per object 2  
Maximum upload size 3 | 5 GiB (single-part) / 4.995 TiB (multi-part) 4  
Maximum upload parts | 10,000  
Maximum concurrent writes to the same object name (key) | 1 per second 5  
Default bandwidth per account | 100 Gbps upload / 100 Gbps download (details)  
  
Limits specified in MiB (mebibyte), GiB (gibibyte), or TiB (tebibyte) are storage units of measurement based on base-2. 1 GiB (gibibyte) is equivalent to 230 bytes (or 10243 bytes). This is distinct from 1 GB (gigabyte), which is 109 bytes (or 10003 bytes).

Request a limit increase

Open [Limits in the Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/limits-usage). To find it from your account, go to **Settings** > **Limits** under **Manage account**.

Select **Request increase** , then choose the product and limit. If the product is listed but the limit is missing, select **Other** and describe the limit.

If Cloudflare can increase the limit, we will contact you with next steps.

## Rate limiting on managed public buckets through `r2.dev`

Managed public bucket access through an `r2.dev` subdomain is not intended for production usage and has a variable rate limit applied to it. The `r2.dev` endpoint for your bucket is designed to enable testing.

  * If you exceed the rate limit (hundreds of requests/second), requests to your `r2.dev` endpoint will be temporarily throttled and you will receive a `429 Too Many Requests` response.
  * Bandwidth (throughput) may also be throttled when using the `r2.dev` endpoint.



For production use cases, connect a [custom domain](https://developers.cloudflare.com/r2/buckets/public-buckets/#custom-domains) to your bucket. Custom domains allow you to serve content from a domain you control (for example, `assets.example.com`), configure fine-grained caching, set up redirect and rewrite rules, mutate content via [Cloudflare Workers](https://developers.cloudflare.com/workers/), and get detailed URL-level analytics for content served from your R2 bucket.

## Cloudflare REST API

The [Cloudflare REST API](https://developers.cloudflare.com/api/resources/r2/) is rate limited to 1,200 requests per five minutes across all R2 REST API operations on your account.

For high-throughput object operations, use the [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or [Workers API](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead. The Cloudflare REST API is best suited for lower-volume management and configuration operations.

## Bandwidth

Each Cloudflare account has a default R2 bandwidth limit of up to 100 Gbps. Upload and download bandwidth are measured separately, and each has its own 100 Gbps limit.

If your account exceeds the bandwidth limit, R2 throttles requests rather than rejecting them, and requests that are already in progress are never rejected. Throttled requests still complete, but more slowly, so you may see higher request latency until your bandwidth usage drops below the limit.

R2 returns `429 Too Many Requests` only for new requests if your account has so many concurrent requests that a new one would not get enough bandwidth to make progress.

You can view your bandwidth limit and usage on the R2 **Metrics** page in the Cloudflare dashboard, or query both through [R2 analytics](https://developers.cloudflare.com/r2/platform/metrics-analytics/#bandwidth-dataset) with the GraphQL Analytics API. R2 analytics returns the limit only for time ranges that contain transfers.

[ Go to **R2 Metrics** ↗ ](https://dash.cloudflare.com/?to=/:account/r2/metrics)

You can break down bandwidth usage by:

  * Bucket
  * Upload or download
  * Request location



### Request a bandwidth increase

To request a higher bandwidth limit on Cloudflare's shared network, open [Limits in the Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/limits-usage). Select **Request increase** , choose **R2** , then select **Upload bandwidth per account** or **Download bandwidth per account**.

For [reserved bandwidth](https://developers.cloudflare.com/r2/pricing/#bandwidth) on dedicated network links, contact the [Cloudflare Sales team ↗︎](https://www.cloudflare.com/plans/enterprise/contact/) or your account team.

## Footnotes

  1. Bucket management operations include creating, deleting, listing, and configuring buckets. This limit does _not_ apply to reading or writing objects to a bucket. ↩

  2. The object size limit is 5 GiB less than 5 TiB, so 4.995 TiB. ↩

  3. Max upload size applies to uploading a file via one request, uploading a part of a multipart upload, or copying into a part of a multipart upload. If you have a Worker, its inbound request size is constrained by [Workers request limits](https://developers.cloudflare.com/workers/platform/limits#request-limits). The max upload size limit does not apply to subrequests. ↩

  4. The max upload size is 5 MiB less than 5 GiB, so 4.995 GiB. ↩

  5. Concurrent writes to the same object name (key) at a higher rate return HTTP 429 (rate limited) responses. ↩




[PreviousAudit Logs](https://developers.cloudflare.com/r2/platform/audit-logs/)[NextMetrics and analytics](https://developers.cloudflare.com/r2/platform/metrics-analytics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/r2/platform/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
