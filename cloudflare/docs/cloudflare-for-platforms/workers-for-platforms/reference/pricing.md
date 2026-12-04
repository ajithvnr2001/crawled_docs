---
url: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/
title: Pricing \u00b7 Cloudflare for Platforms docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:52.883713+00:00
---

# Pricing · Cloudflare for Platforms docs

> Source: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/)
  3. /…

[Workers for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/)

  4. /Reference
  5. /Pricing



# Pricing

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewExample pricing:

The Workers for Platforms Paid plan is **$25 monthly**. Workers for Platforms can be purchased through the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/workers-for-platforms).

Workers for Platforms comes with the following usage allotments and overage pricing.

| Requests12 | Duration | CPU time2 | Scripts  
---|---|---|---|---  
| 20 million requests included per month   
  
+$0.30 per additional million | No charge or limit for duration | 60 million CPU milliseconds included per month  
  
+$0.02 per additional million CPU milliseconds  
  
Max of [5 minutes of CPU time](https://developers.cloudflare.com/workers/platform/limits/#cpu-time) per invocation (default: 30 seconds)   
Max of [15 minutes of CPU time](https://developers.cloudflare.com/workers/platform/limits/#cpu-time) per [Cron Trigger](https://developers.cloudflare.com/workers/configuration/cron-triggers/) invocation for intervals of 1 hour or more | 1000 scripts   
  
+$0.02 per additional script  
  
1 Inbound requests to your Worker. Cloudflare does not bill for [subrequests](https://developers.cloudflare.com/workers/platform/limits/#subrequests) you make from your Worker.   
2 Workers for Platforms only charges for 1 request across the chain of [dispatch Worker](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/how-workers-for-platforms-works/#dynamic-dispatch-worker) -> [user Worker](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/how-workers-for-platforms-works/#user-workers) -> [outbound Worker](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/outbound-workers/). CPU time is charged across these Workers.

## Example pricing:

A Workers for Platforms project that serves 100 million requests per month, uses an average of 10 milliseconds (ms) of CPU time per request and uses 1200 scripts would have the following estimated costs:

| Monthly Costs | Formula  
---|---|---  
**Subscription** | $25.00 |   
**Requests** | $24.00 | (100,000,000 requests - 20,000,000 included requests) / 1,000,000 * $0.30  
**CPU time** | $18.80 | ((10 ms of CPU time per request * 100,000,000 requests) - 60,000,000 included CPU ms) / 1,000,000 * $0.02  
**Scripts** | $4.00 | (1200 scripts - 1000 included scripts) * $0.02  
**Total** | $71.80 |   
  
Custom limits

Set [custom limits](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/custom-limits/) for user Workers to get control over your Cloudflare bill, prevent accidental runaway bills or denial-of-wallet attacks. Configure the maximum amount of CPU time that can be used per invocation by [defining custom limits in your dispatch Worker](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/configuration/custom-limits/#set-custom-limits).

[PreviousLocal development](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/local-development/)[NextAPI examples](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/platform-examples/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-for-platforms/workers-for-platforms/reference/pricing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
