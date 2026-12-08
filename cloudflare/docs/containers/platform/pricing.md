---
url: https://developers.cloudflare.com/containers/platform/pricing/
title: Pricing \u00b7 Cloudflare Containers docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:04.858632+00:00
---

# Pricing · Cloudflare Containers docs

> Source: https://developers.cloudflare.com/containers/platform/pricing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Containers](https://developers.cloudflare.com/containers/)
  3. /Platform
  4. /Pricing



# Pricing

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewvCPU, Memory and DiskNetwork EgressWorkers and Durable Objects PricingLogs and Observability

Snapshots are available at no charge during the public beta. Cloudflare will share pricing details when snapshots reach general availability.

## vCPU, Memory and Disk

Containers are billed for every 10ms that they are actively running at the following rates, with included monthly usage as part of the $5 USD per month [Workers Paid plan](https://developers.cloudflare.com/workers/platform/pricing/):

| Memory | CPU | Disk  
---|---|---|---  
**Free** | N/A | N/A |   
**Workers Paid** | 25 GiB-hours/month included   
+$0.0000025 per additional GiB-second | 375 vCPU-minutes/month   
\+ $0.000020 per additional vCPU-second | 200 GB-hours/month   
+$0.00000007 per additional GB-second  
  
You only pay for what you use — charges start when a request is sent to the container or when it is manually started. Charges stop after the container instance goes to sleep, which can happen automatically after a timeout. This makes it easy to scale to zero, and allows you to get high utilization even with bursty traffic.

Memory and disk usage are based on the _provisioned resources_ for the instance type you select, while CPU usage is based on _active usage_ only.

#### Instance Types

When you deploy a container, you specify an [instance type](https://developers.cloudflare.com/containers/platform/limits/#instance-types).

The instance type you select will impact your bill — larger instances include more memory and disk, incurring additional costs, and higher CPU capacity, which allows you to incur higher CPU costs based on active usage.

The following instance types are currently available:

Instance Type | vCPU | Memory | Disk  
---|---|---|---  
lite | 1/16 | 256 MiB | 2 GB  
basic | 1/4 | 1 GiB | 4 GB  
standard-1 | 1/2 | 4 GiB | 8 GB  
standard-2 | 1 | 6 GiB | 12 GB  
standard-3 | 2 | 8 GiB | 16 GB  
standard-4 | 4 | 12 GiB | 20 GB  
  
## Network Egress

Egress from Containers is priced at the following rates:

Region | Price per GB | Included Allotment per month  
---|---|---  
North America & Europe | $0.025 | 1 TB  
Oceania, Korea, Taiwan | $0.05 | 500 GB  
Everywhere Else | $0.04 | 500 GB  
  
Any egress to an R2 bucket is billed and priced at the above rates.

## Workers and Durable Objects Pricing

When you use Containers, incoming requests to your containers are handled by your [Worker](https://developers.cloudflare.com/workers/platform/pricing/), and each container has its own [Durable Object](https://developers.cloudflare.com/durable-objects/platform/pricing/). You are billed for your usage of both Workers and Durable Objects.

## Logs and Observability

Containers are integrated with the [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) platform, and billed at the same rate. Refer to [Workers Logs pricing](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#pricing) for details.

When you [turn on observability for your Worker](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#enable-workers-logs), or configure `observability` on a specific container, logs from that container will show in both the Containers and Observability sections of the Cloudflare dashboard.

[PreviousLimits and Instance Types](https://developers.cloudflare.com/containers/platform/limits/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/containers/platform/pricing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
