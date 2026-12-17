---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-new-workers-metrics-page/
title: More data and custom views in the rebuilt Workers Metrics tab \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:43.020306+00:00
---

# More data and custom views in the rebuilt Workers Metrics tab · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-new-workers-metrics-page/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 16, 2026

## More data and custom views in the rebuilt Workers Metrics tab

[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now get a deeper look at how your Worker is performing in the Workers **Metrics** tab, with new runtime metrics, location insights, and dashboards you can make your own.

![The new Workers Metrics tab showing key metrics with period-over-period changes, invocations by type, and invocations by version](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2990,height=1330,format=webp/_astro/2026-12-16-workers-analytics-hero.LM98fwvR.png)

#### New runtime metrics

The new **Runtime** section adds:

  * **Startup time** is the CPU time spent evaluating your script when a new isolate starts.
  * **Cold starts** counts invocations that started a new isolate.
  * **Garbage collection time** shows how long V8 spent collecting garbage, and its share of your CPU time.
  * **Full garbage collections** counts mark-compact collections. A rising count can point to memory pressure.



Invocations are also broken down by type, including HTTP, JS RPC, queues, alarms, and Cron Triggers. If [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) is turned on, you can also see your most common error messages.

![The Runtime section with startup time, cold starts, garbage collection time, and memory usage charts](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2990,height=1600,format=webp/_astro/2026-12-16-workers-analytics-runtime.CGH-wx1D.png)

#### Spot and filter problem locations

**Location health** shows requests, error rate, and CPU time P99 for every data center, and highlights locations with error rates or CPU times well above the rest. In the example below, the Worker has a 2.4% error rate in San Francisco (SFO), while every other location stays under 1%.

You can now filter every built-in invocation panel at once by data center, invocation status, or HTTP response status to focus on the traffic you care about.

![The Locations section with a globe of requests by data center, a Location health table with high error rates highlighted, and a header calling out SFO at 2.4%](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2990,height=1120,format=webp/_astro/2026-12-16-workers-analytics-locations.CEmnk_t5.png)

#### Chart any dataset with SQL

Every panel reads from the [SQL API](https://developers.cloudflare.com/analytics/sql-api/), so you can now chart any SQL API dataset next to your Worker metrics, including Workers Logs, traces, Durable Objects invocations, or your own [Workers Analytics Engine](https://developers.cloudflare.com/analytics/sql-api/datasets/#workers-analytics-engine-datasets) data. Add a ready-made panel or write your own SQL. Custom timeseries panels also show deployment markers.

![A SQL query for completed checkouts from a Workers Analytics Engine dataset, with a chart preview](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2880,height=1800,format=webp/_astro/2026-12-16-workers-analytics-custom-sql.BXkRwpb_.png)

#### Customize your dashboard

Just like any [custom dashboard](https://developers.cloudflare.com/analytics/custom-dashboards/), you can rearrange, resize, and remove panels and sections, then save the layout as a view. Saved views belong to your account, so they work on every Worker and are available to teammates who can view dashboards. You can also set any view as your default.

![A custom Checkout health view with a Completed checkouts panel next to the error rate, plus Top errors and errors by outcome](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2990,height=2300,format=webp/_astro/2026-12-16-workers-analytics-custom-view.DbuBRqsO.png)

#### Get started

The new **Metrics** tab is now available for all Workers. Open any Worker in the dashboard to try it.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)

You and your agents can also query the same data directly with the [SQL API](https://developers.cloudflare.com/analytics/sql-api/).

![](https://developers.cloudflare.com/icons/agents/claude/light.svg)![](https://developers.cloudflare.com/icons/agents/claude/dark.svg)![](https://developers.cloudflare.com/icons/agents/codex/light.svg)![](https://developers.cloudflare.com/icons/agents/codex/dark.svg)![](https://developers.cloudflare.com/icons/agents/cursor/light.svg)![](https://developers.cloudflare.com/icons/agents/cursor/dark.svg)![](https://developers.cloudflare.com/icons/agents/opencode/light.svg)![](https://developers.cloudflare.com/icons/agents/opencode/dark.svg)Copy promptPrompt copied!
