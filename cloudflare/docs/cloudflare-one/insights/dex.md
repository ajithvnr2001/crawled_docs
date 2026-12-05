---
url: https://developers.cloudflare.com/cloudflare-one/insights/dex/
title: Digital experience \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-05T10:23:32.662987+00:00
---

# Digital experience · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/insights/dex/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /[Insights](https://developers.cloudflare.com/cloudflare-one/insights/)
  4. /Digital experience



# Digital experience

Last updated Dec 4, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewWhen a user reports a problemTroubleshooting other Cloudflare One features Get started Troubleshooting Directory

Digital Experience Monitoring (DEX) provides visibility into device, network, and application performance across your Zero Trust organization.

With DEX, you can monitor the state of your [Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/) deployment and resolve issues impacting end-user productivity. DEX is designed for IT and security teams who need to proactively monitor and troubleshoot device and network health across distributed environments. DEX is available on all Cloudflare Zero Trust and SASE plans.

Enrolled devices automatically send device-state telemetry to DEX. Synthetic tests are optional checks that administrators create to monitor specific public or private endpoints.

DEX is compatible with Cloudflare's [Customer Metadata Boundary](https://developers.cloudflare.com/data-localization/metadata-boundary/) (CMB) for the EU (European Union). When CMB is configured for the EU, customer logs are stored exclusively in the EU region.

Refer to [Insights overview](https://developers.cloudflare.com/cloudflare-one/insights/) to learn how to use Analytics dashboards together with [Analytics Overview](https://developers.cloudflare.com/cloudflare-one/insights/analytics-overview/) and [Digital Experience Monitoring (DEX)](https://developers.cloudflare.com/cloudflare-one/insights/dex/) for complete visibility and troubleshooting.

## When a user reports a problem

If a user notifies that “the connection is not working” or “performance is slow,” DEX allows you to:

  * Use [device monitoring](https://developers.cloudflare.com/cloudflare-one/insights/dex/monitoring/) to check device health and endpoint connectivity.
  * Optionally, test network health and application responsiveness with [synthetic tests](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/) that run periodically from user devices.
  * Identify whether problems originate from the device (such as [issues with the Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/troubleshooting/troubleshooting-guide/)), the network, or Cloudflare.



## Troubleshooting other Cloudflare One features

Use DEX to troubleshoot other Cloudflare One features:

  * Test connectivity to a [SaaS application secured with Access](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/saas-apps/).
  * Verify that a website routed through [Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-controls/) is reachable from user devices.
  * Confirm that users can successfully reach internal resources after configuring a [Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/).



### Get started

To start using DEX for device, network, and application monitoring:

  1. [Create a Zero Trust organization](https://developers.cloudflare.com/cloudflare-one/setup/#2-create-a-zero-trust-organization).
  2. [Install the Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/) and sign in to register your device to the organization.
  3. (Optional) Create [tests](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/) to verify device connectivity to applications and networks.
  4. [Monitor](https://developers.cloudflare.com/cloudflare-one/insights/dex/monitoring/) device and network health across your fleet using real-time and historical metrics.
  5. Use [diagnostics](https://developers.cloudflare.com/cloudflare-one/insights/dex/diagnostics/) to run speed tests and collect remote captures from user devices.
  6. Set up [notifications](https://developers.cloudflare.com/cloudflare-one/insights/dex/notifications/) to get alerts when degraded connectivity or application performance is detected.



You can also create tests and rules, run diagnostics, and monitor your fleet with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/). To manage DEX from a terminal, a script, or a coding agent, refer to [DEX CLI commands](https://developers.cloudflare.com/cloudflare-one/insights/dex/cli-commands/).

### Troubleshooting

For help resolving common issues with Digital Experience Monitoring, refer to [Troubleshoot Digital Experience Monitoring](https://developers.cloudflare.com/cloudflare-one/insights/dex/troubleshooting/).

### Directory

Review all available documentation for DEX capabilities.

  * [Device monitoring](https://developers.cloudflare.com/cloudflare-one/insights/dex/monitoring/)
  * [Synthetic tests](https://developers.cloudflare.com/cloudflare-one/insights/dex/tests/)
  * [Rules](https://developers.cloudflare.com/cloudflare-one/insights/dex/rules/)
  * [Diagnostics](https://developers.cloudflare.com/cloudflare-one/insights/dex/diagnostics/)
  * [Notifications](https://developers.cloudflare.com/cloudflare-one/insights/dex/notifications/)
  * [IP visibility](https://developers.cloudflare.com/cloudflare-one/insights/dex/ip-visibility/)
  * [DEX MCP server](https://developers.cloudflare.com/cloudflare-one/insights/dex/dex-mcp-server/)
  * [Troubleshoot Digital Experience Monitoring](https://developers.cloudflare.com/cloudflare-one/insights/dex/troubleshooting/)
  * [DEX CLI commands](https://developers.cloudflare.com/cloudflare-one/insights/dex/cli-commands/)
  * [MCP server](https://github.com/cloudflare/mcp-server-cloudflare/tree/main/apps/dex-analysis)



[PreviousData security analytics](https://developers.cloudflare.com/cloudflare-one/insights/analytics/data-analytics/)[NextDevice monitoring](https://developers.cloudflare.com/cloudflare-one/insights/dex/monitoring/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/insights/dex/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
