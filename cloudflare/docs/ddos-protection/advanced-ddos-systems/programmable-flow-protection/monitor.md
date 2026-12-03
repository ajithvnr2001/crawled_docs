---
url: https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/monitor/
title: Monitor programs \u00b7 Cloudflare DDoS Protection docs
method: scrapling+scrapegraph
fetched_at: 2026-12-03T00:04:53.164748+00:00
---

# Monitor programs · Cloudflare DDoS Protection docs

> Source: https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/monitor/

  1. [Home](https://developers.cloudflare.com/)
  2. /[DDoS Protection](https://developers.cloudflare.com/ddos-protection/)
  3. /…

Advanced DDoS systems

  4. /[Programmable Flow Protection](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/)
  5. /Monitor programs



# Monitor programs

Last updated Dec 2, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewReview traffic in the dashboardUnderstand the dataQuery the data with GraphQLAlerts

Use [Network Analytics](https://developers.cloudflare.com/analytics/network-analytics/) to review the traffic that your programs inspect, the verdicts they return, and the tags they set.

## Review traffic in the dashboard

  1. In the Cloudflare dashboard, go to the **Network Analytics** page.

[ Go to **Network analytics** ↗ ](https://dash.cloudflare.com/?to=/:account/networking-insights/analytics/network-analytics/transport-analytics)
  2. Select the **Flow Protection** tab.

  3. Filter by **Program name** , **Rule ID** , or **Custom tag** , and by action, source and destination IP, and ports.




For a rule in monitoring mode, Network Analytics shows the verdict the program would have applied. Compare the traffic the program would drop with what you expect before you switch the rule to enabled mode.

## Understand the data

Network Analytics shows samples of the packets that Programmable Flow Protection inspects. Each Cloudflare server samples one in every 1,000 packets, so the numbers in Network Analytics are estimates.

To find the traffic of a program, filter by program name or rule ID. The program ID in Network Analytics matches the program ID in the API only for version `1` of a program. Each later version has a different ID in Network Analytics.

Each sample includes:

  * The action that Cloudflare applied, or would have applied in monitoring mode.
  * The rule and program that processed the packet, if the packet matched a rule. Samples of packets that did not match the rule expression do not include a rule or program.
  * The custom tag the program set with `set_network_analytics_tag`, if any. A tag of `0` means that the program did not set a tag. Packets that Cloudflare drops because the source IP is blocklisted have no tag, because the program does not run.



To tell drop reasons apart, set a different tag for each reason in your program. For an example, refer to [Header validation](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/header-validation/).

## Query the data with GraphQL

To query Programmable Flow Protection data programmatically, use the `programmableFlowProtectionNetworkAnalyticsAdaptiveGroups` dataset of the [GraphQL Analytics API](https://developers.cloudflare.com/analytics/graphql-api/). In addition to the common Network Analytics fields, the dataset includes the following dimensions:

Dimension | Description  
---|---  
`programId` | Identifier of the program version that processed the packet.  
`programName` | Name of the program that processed the packet.  
`ruleId` | ID of the rule that ran the program.  
`pfpCustomTag` | Tag that the program set with `set_network_analytics_tag`.  
  
The dataset supports the [Data Localization Suite metadata boundary](https://developers.cloudflare.com/data-localization/metadata-boundary/graphql-datasets/).

## Alerts

DDoS attack alerts are not available for Programmable Flow Protection. For the available alerts, refer to [DDoS alerts](https://developers.cloudflare.com/ddos-protection/reference/alerts/).

[PreviousDeploy programs](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/deploy-programs/)[NextOverview](https://developers.cloudflare.com/ddos-protection/advanced-ddos-systems/programmable-flow-protection/examples/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ddos-protection/advanced-ddos-systems/programmable-flow-protection/monitor.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
