---
url: https://developers.cloudflare.com/network-quality/
title: Overview \u00b7 Cloudflare Network Quality docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:37.030280+00:00
---

# Overview · Cloudflare Network Quality docs

> Source: https://developers.cloudflare.com/network-quality/

  1. [Home](https://developers.cloudflare.com/)
  2. /Network Quality



# Network Quality

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewFeatures

Measure the quality of connections between your end users or devices and the Cloudflare network.

Available in private beta

The Network Quality API lets clients measure the quality of their connection to the nearest Cloudflare data center, including download and upload speed, latency, and jitter. Only authorized clients can run Network Quality tests on behalf of your Cloudflare account.

A service you operate decides which clients, such as end users or devices, are authorized. This service requests authorization tokens from Cloudflare and hands them over to authorized clients. Refer to [Authorization tokens](https://developers.cloudflare.com/network-quality/guides/authorization-tokens/) for more information.

[Get started](https://developers.cloudflare.com/network-quality/get-started/)

* * *

## Features

[Global network](https://developers.cloudflare.com/network-quality/reference/measurement-endpoints/)

Tests run against the closest Cloudflare data center, selected by anycast routing.

Review the measurement endpoints

[Usage control](https://developers.cloudflare.com/network-quality/guides/authorization-tokens/)

Decide who can run tests on your behalf, attribute each test to your account, cap how much data it can transfer, and optionally restrict it to specific IP addresses.

Request authorization tokens

[NextGet started](https://developers.cloudflare.com/network-quality/get-started/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/network-quality/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
