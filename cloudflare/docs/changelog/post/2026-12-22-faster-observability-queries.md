---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-faster-observability-queries/
title: Faster queries, fewer timeouts, and quicker telemetry ingestion in Cloudflare Observability \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:46.996832+00:00
---

# Faster queries, fewer timeouts, and quicker telemetry ingestion in Cloudflare Observability · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-faster-observability-queries/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 22, 2026

## Faster queries, fewer timeouts, and quicker telemetry ingestion in Cloudflare Observability

[Cloudflare Observability](https://developers.cloudflare.com/observability/)[Workers](https://developers.cloudflare.com/workers/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Cloudflare Observability](https://developers.cloudflare.com/observability/) is now significantly faster at ingesting and querying your telemetry — meaning new logs and traces are available to query faster in the dashboard and via the API. Across [Logs](https://developers.cloudflare.com/observability/logs/) and [Traces](https://developers.cloudflare.com/observability/traces/), queries return up to **2.1× faster at p99** with **80% fewer timeouts** , zone-filtered trace queries on high-volume accounts are up to **13.5× faster** , and **median ingestion latency is down to 12 seconds (3× faster)**.

These improvements apply automatically across the dashboard, CLI, and SQL API — no configuration changes are required.

#### Faster, more reliable queries

Searching recent logs, loading trace lists, and computing grouped charts or latency percentiles (`p50`, `p90`, `p99`) now complete faster and hold up much better on multi-day time windows:

Metric | Previous | Now | Improvement  
---|---|---|---  
p99 latency | `2.56 s` | `1.23 s` | **2.1× faster**  
p95 latency | `769 ms` | `492 ms` | **1.6× faster**  
Average latency | `184 ms` | `124 ms` | **1.5× faster**  
p50 latency | `55 ms` | `47 ms` | **1.2× faster**  
  
Query timeouts also dropped by **80%** , and [Workers for Platforms](https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/) accounts with many deployed user Workers will see noticeably faster, more reliable searches when filtering down to a single user Worker.

![Grafana time series showing query latency percentiles dropping across two rollout steps in December, with p99 flattening out and timeouts dropping by 80%](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1780,height=700,format=webp/_astro/2026-12-22-query-latency-grafana.B0PZcdA4.png)

#### Up to 13.5× faster zone filtering for Cloudflare Traces

Filtering [Cloudflare Traces](https://developers.cloudflare.com/observability/traces/) by zone is now dramatically faster on high-volume accounts, keeping trace summaries, latency percentiles, and 24-hour queries responsive even on your busiest zones:

Query (high-volume accounts) | Previous | Now | Improvement  
---|---|---|---  
24-hour trace summary (standard zone) | `1.46 s` | `108 ms` | **13.5× faster**  
6-hour p99 latency (zone filter) | `741 ms` | `122 ms` | **6.1× faster**  
24-hour trace summary (high-traffic zone) | `1.46 s` | `317 ms` | **4.6× faster**  
  
On high-volume accounts, switching between zones and loading full-day summaries or latency percentiles now returns in a few hundred milliseconds instead of seconds.

#### Logs and traces ingested in seconds, not minutes

Faster queries help most when fresh telemetry is already there to inspect. Since June, we have cut ingestion latency across the pipeline — shrinking the time between a Worker emitting an event and that data becoming available to query in the dashboard and via the API:

Percentile | June | Now | Improvement  
---|---|---|---  
p50 (median) | `36 s` | `12 s` | **3.0× faster**  
p90 | `1m 24s` | `18 s` | **4.7× faster**  
p99 | `3m 38s` | `30 s` | **7.3× faster**  
  
Today's slowest 1% of events (`30 s`) are ingested faster than June's median (`36 s`), so when you deploy a change or reproduce an issue, the logs and traces are ready almost immediately instead of minutes later.

![Grafana time series showing p50 end-to-end ingestion latency for Workers Observability dropping from ~36 seconds in June to ~15.5 seconds after pipeline and encoding upgrades, and down to ~12 seconds in November and December](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=2240,height=1538,format=webp/_astro/2026-12-22-ingestion-latency-grafana.Cdtmoaiv.png)

#### Try it in the dashboard

Open [Cloudflare Observability](https://developers.cloudflare.com/observability/) in the dashboard to explore your logs and traces, or query them directly with the [SQL API](https://developers.cloudflare.com/analytics/sql-api/).

[ Go to **Observability** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages/observability)
