---
url: https://developers.cloudflare.com/agents/platform/limits/
title: Limits \u00b7 Cloudflare Agents docs
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:20.262668+00:00
---

# Limits · Cloudflare Agents docs

> Source: https://developers.cloudflare.com/agents/platform/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Agents](https://developers.cloudflare.com/agents/)
  3. /Platform
  4. /Limits



# Limits

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Limits that apply to authoring, deploying, and running Agents are detailed below.

Many limits are inherited from those applied to Workers scripts and/or Durable Objects, and are detailed in the [Workers limits](https://developers.cloudflare.com/workers/platform/limits/) documentation.

Feature | Limit  
---|---  
Max concurrent (running) Agents per account | Tens of millions+ 1  
Max definitions per account | ~250,000+ 2  
Max state stored per unique Agent | 10 GB on Workers Paid. Refer to [Durable Objects limits](https://developers.cloudflare.com/durable-objects/platform/limits/)  
Max size of one SQLite row or stored value | 8 MB  
Max compute time per Agent | 30 seconds (refreshed per HTTP request / incoming WebSocket message) 3  
Duration (wall clock) per step 3 | Unlimited (for example, waiting on a database call or an LLM response)  
  
* * *

For a higher limit on an Agent, select **Workers** or **Durable Objects** according to which product sets the limit.

Request a limit increase

Open [Limits in the Cloudflare dashboard ↗︎](https://dash.cloudflare.com/?to=/:account/limits-usage). To find it from your account, go to **Settings** > **Limits** under **Manage account**.

Select **Request increase** , then choose the product and limit. If the product is listed but the limit is missing, select **Other** and describe the limit.

If Cloudflare can increase the limit, we will contact you with next steps.

## Footnotes

  1. Yes, really. You can have tens of millions of Agents running concurrently, as each Agent is mapped to a [unique Durable Object](https://developers.cloudflare.com/durable-objects/concepts/what-are-durable-objects/) (actor). ↩

  2. You can deploy up to [500 scripts per account](https://developers.cloudflare.com/workers/platform/limits/), but each script (project) can define multiple Agents. Each deployed script can be up to 64 MiB (uncompressed) on both the Workers Free and Paid plans. Refer to [Worker size limits](https://developers.cloudflare.com/workers/platform/limits/#worker-size) ↩

  3. Compute (CPU) time per Agent is limited to 30 seconds, but this is refreshed when an Agent receives a new HTTP request, runs a [scheduled task](https://developers.cloudflare.com/agents/agent-class/schedule-tasks/), or an incoming WebSocket message. ↩ ↩2




[PreviousCloudflare Community MCP Server](https://developers.cloudflare.com/agents/model-context-protocol/cloudflare/servers-for-cloudflare/community-mcp-server/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/agents/platform/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
