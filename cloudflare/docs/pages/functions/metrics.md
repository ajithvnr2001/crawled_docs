---
url: https://developers.cloudflare.com/pages/functions/metrics/
title: Metrics \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:45.076169+00:00
---

# Metrics · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/functions/metrics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Functions](https://developers.cloudflare.com/pages/functions/)
  4. /Metrics



# Metrics

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewFunctions metrics Requests Invocation statuses CPU time per execution Duration per execution Metrics retention

Functions metrics can help you diagnose issues and understand your workloads by showing performance and usage data for your Functions.

## Functions metrics

Functions metrics aggregate request data for an individual Pages project. To view your Functions metrics:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select your Pages project.

  3. In your Pages project, select **Functions Metrics**.




There are three metrics that can help you understand the health of your Function:

  1. Requests success.
  2. Requests errors.
  3. Invocation Statuses.



### Requests

In **Functions metrics** , you can see historical request counts broken down into total requests, successful requests and errored requests. Information on subrequests is available by selecting **Subrequests**.

  * **Total** : All incoming requests registered by a Function. Requests blocked by [Web Application Firewall (WAF)](https://developers.cloudflare.com/waf/) or other security features will not count.
  * **Success** : Requests that returned a `Success` or `Client Disconnected` invocation status.
  * **Errors** : Requests that returned a `Script Threw Exception`, `Exceeded Resources`, or `Internal Error` invocation status.
  * **Subrequests** : Requests triggered by calling `fetch` from within a Function. When your Function fetches a static asset, it counts as a subrequest. A subrequest that throws an uncaught error will not be counted.



Request traffic data may display a drop off near the last few minutes displayed in the graph for time ranges less than six hours. This does not reflect a drop in traffic, but a slight delay in aggregation and metrics delivery.

### Invocation statuses

Function invocation statuses indicate whether a Function executed successfully or failed to generate a response in the Workers runtime. Invocation statuses differ from HTTP status codes. In some cases, a Function invocation succeeds but does not generate a successful HTTP status because of another error encountered outside of the Workers runtime. Some invocation statuses result in a Workers error code being returned to the client.

Invocation status | Definition | Workers error code | GraphQL field  
---|---|---|---  
Success | Worker script executed successfully |  | success  
Client disconnected | HTTP client disconnected before the request completed |  | clientDisconnected  
Script threw exception | Worker script threw an unhandled JavaScript exception | 1101 | scriptThrewException  
Exceeded resources (1) | Worker script exceeded runtime limits | 1102, 1027 | exceededResources  
Internal error (2) | Workers runtime encountered an error |  | internalError  
  
  1. The Exceeded Resources status may appear when the Worker exceeds a [runtime limit](https://developers.cloudflare.com/workers/platform/limits/#request-and-response-limits). The most common cause is excessive CPU time, but it can also be caused by a script exceeding startup time or free tier limits.
  2. The Internal Error status may appear when the Workers runtime fails to process a request due to an internal failure in our system. These errors are not caused by any issue with the Function code or any resource limit. While requests with Internal Error status are rare, some may appear during normal operation. These requests are not counted toward usage for billing purposes. If you notice an elevated rate of requests with Internal Error status, review [cloudflarestatus.com ↗︎](https://www.cloudflarestatus.com/).



To further investigate exceptions, refer to [Debugging and Logging](https://developers.cloudflare.com/pages/functions/debugging-and-logging/).

### CPU time per execution

The CPU Time per execution chart shows historical CPU time data broken down into relevant quantiles using [reservoir sampling ↗︎](https://en.wikipedia.org/wiki/Reservoir_sampling). Learn more about [interpreting quantiles ↗︎](https://www.statisticshowto.com/quantile-definition-find-easy-steps/).

In some cases, higher quantiles may appear to exceed [CPU time limits](https://developers.cloudflare.com/workers/platform/limits/#cpu-time) without generating invocation errors because of a mechanism in the Workers runtime that allows rollover CPU time for requests below the CPU limit.

### Duration per execution

The **Duration** chart underneath **Median CPU time** in the **Functions metrics** dashboard shows historical [duration](https://developers.cloudflare.com/workers/platform/limits/#duration) per Function execution. The data is broken down into relevant quantiles, similar to the CPU time chart.

Understanding duration on your Function is useful when your Function performs significant computation or waits on multiple network-bound operations (such as `fetch` requests). Even with low CPU time, a Function waiting on external network responses can have a high wall-clock duration. Refer to [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/#cpu-time) and [Workers Pricing](https://developers.cloudflare.com/workers/platform/pricing/#workers) for details on CPU time and billing under the Standard usage model.

### Metrics retention

Functions metrics can be inspected for up to three months in the past in maximum increments of one week. The **Functions metrics** dashboard in your Pages project includes the charts and information described above.

[Previousvercel/og](https://developers.cloudflare.com/pages/functions/plugins/vercel-og/)[NextDebugging and logging](https://developers.cloudflare.com/pages/functions/debugging-and-logging/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/functions/metrics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
