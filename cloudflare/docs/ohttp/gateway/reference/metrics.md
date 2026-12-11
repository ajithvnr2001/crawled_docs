---
url: https://developers.cloudflare.com/ohttp/gateway/reference/metrics/
title: Cloudflare OHTTP Gateway Metrics \u00b7 Cloudflare Oblivious HTTP Suite docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.197384+00:00
---

# Cloudflare OHTTP Gateway Metrics · Cloudflare Oblivious HTTP Suite docs

> Source: https://developers.cloudflare.com/ohttp/gateway/reference/metrics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Oblivious HTTP Suite](https://developers.cloudflare.com/ohttp/)
  3. /…

[OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

  4. /[Reference](https://developers.cloudflare.com/ohttp/gateway/reference/)
  5. /Cloudflare OHTTP Gateway Metrics



# Cloudflare OHTTP Gateway Metrics

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHigh-level metricsBillable usageDetailed telemetry

Cloudflare OHTTP Gateway metrics can be viewed in the [Cloudflare Dashboard ↗︎](https://dash.cloudflare.com/).

## High-level metrics

The Cloudflare OHTTP Gateway homepage for your OHTTP-enabled zone in the [Cloudflare Dashboard ↗︎](https://dash.cloudflare.com/) shows the number of requests, request bytes, and response bytes.

## Billable usage

You can find billable usage in the [Cloudflare Dashboard ↗︎](https://dash.cloudflare.com/).

## Detailed telemetry

For more detailed telemetry, refer to the Observability page in the [Cloudflare Dashboard ↗︎](https://dash.cloudflare.com/).

Each successful OHTTP Gateway request emits two unique events in logs, representing the “outer” (encapsulated) request to your Gateway and the “inner” (decapsulated) request to your origin:

  1. The “outer” request to your Gateway will be a `POST` to the `/.well-known/ohttp-gateway` path on your zone. The edge status code represents the status code returned by your Gateway to the relay. 
     1. [Per the RFC ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html), any successfully-decapsulated request will result in a `200` outer response – even if the origin returns an HTTP error code.
  2. The “inner” request to your Gateway will look like a regular HTTP request to your origin, with method, path, and status code logged as normal.



[PreviousPrivacy Model](https://developers.cloudflare.com/ohttp/gateway/reference/privacy-model/)[NextAuthentication](https://developers.cloudflare.com/ohttp/gateway/reference/authentication/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ohttp/gateway/reference/metrics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
