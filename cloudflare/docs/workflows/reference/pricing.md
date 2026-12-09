---
url: https://developers.cloudflare.com/workflows/reference/pricing/
title: Pricing \u00b7 Cloudflare Workflows docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:40.524803+00:00
---

# Pricing · Cloudflare Workflows docs

> Source: https://developers.cloudflare.com/workflows/reference/pricing/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Workflows](https://developers.cloudflare.com/workflows/)
  3. /Platform
  4. /Pricing



# Pricing

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overview Workflows pricing Storage UsageFrequently Asked Questions Are there additional costs for Workflows? Are Workflows available on the Workers Free plan? What is a Workflow invocation? How do Workflows show up on my bill? Are there any limits to Workflows?

Note

Workflows is included in both the Free and Paid [Workers plans](https://developers.cloudflare.com/workers/platform/pricing/#workers). Billing for Workflows steps and storage will apply [starting August 10th, 2026](https://developers.cloudflare.com/changelog/post/2026-07-07-workflows-billing-updates/).

Workflows uses [Workers Standard pricing](https://developers.cloudflare.com/workers/platform/pricing/#workers) for CPU time and requests. Workflows are billed on four dimensions:

  * **CPU time** : the total amount of compute (measured in milliseconds) consumed by a given Workflow.
  * **Requests** (invocations): the number of Workflow invocations. [Subrequests](https://developers.cloudflare.com/workers/platform/limits/#subrequests) made from a Workflow do not incur additional request costs.
  * **Storage** : the total amount of storage (measured in GB) persisted by your Workflows.
  * **Steps** : the number of steps executed by your Workflows.



A Workflow that is waiting on a response to an API call, paused as a result of calling `step.sleep`, or otherwise idle, does not incur CPU time.

Note

Step count does not include rollback handlers or retries.

### Workflows pricing

Unit | Workers Free | Workers Paid  
---|---|---  
Requests (millions) | 100,000 per day ([shared with Workers requests](https://developers.cloudflare.com/workers/platform/pricing/#workers)) | 10 million included per month + $0.30 per additional million  
CPU time (ms) | 10 milliseconds of CPU time per invocation | 30 million CPU milliseconds included per month + $0.02 per additional million CPU milliseconds  
Storage (GB-mo) | 1 GB-month | 1 GB-month included + $0.20/ GB-month  
Steps | 3,000 per day | 500,000 included per month + $0.80/ additional 100,000 per month  
  
Cloudflare will not bill step and storage usage before the start date announced in the [Workflows billing changelog](https://developers.cloudflare.com/changelog/post/2026-07-07-workflows-billing-updates/).

CPU limits

You can increase the CPU limit available to your Workflow instances up to 5 minutes per Workflow by [setting `limits.cpu_ms`](https://developers.cloudflare.com/workers/wrangler/configuration/#limits) in your Wrangler configuration, or `worker.limits.cpuMs` in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/#configure-the-worker).

### Storage Usage

Storage is billed using gigabyte-month (GB-month) as the billing metric, identical to [Durable Objects SQL storage](https://developers.cloudflare.com/durable-objects/platform/pricing/#sqlite-storage-backend). A GB-month is calculated by averaging the peak storage per day over a billing period (30 days).

  * Storage is calculated across all instances, and includes running, errored, sleeping, and completed instances.
  * By default, instance state is retained for [3 days on the Free plan](https://developers.cloudflare.com/workflows/reference/limits/) and [7 days on the Paid plan](https://developers.cloudflare.com/workflows/reference/limits/). Workflows on the Paid plan created before the [default changed](https://developers.cloudflare.com/changelog/post/2026-09-10-paid-retention-default/) retain instance state for 30 days by default. You can configure retention up to 30 days on the Paid plan.
  * If you do not need to retain state for errored or completed Workflows, you can set a shorter retention period for every instance of a Workflow with [`default_retention`](https://developers.cloudflare.com/workflows/build/workers-api/#default-instance-retention) (`defaultRetention` in `cloudflare.config.ts`), or per instance with the [`retention` option in `WorkflowInstanceCreateOptions`](https://developers.cloudflare.com/workflows/build/workers-api/#workflowinstancecreateoptions).
  * Deleting instances via the [Workers API](https://developers.cloudflare.com/workflows/build/workers-api/), [Wrangler or Cloudflare CLI (`cf`)](https://developers.cloudflare.com/workflows/reference/cli-commands/), REST API, or dashboard will free up storage. It may take a few minutes for storage limits to update.



An instance that attempts to store state when you have reached the storage limit on the Free plan will throw an error.

## Frequently Asked Questions

Frequently asked questions related to Workflows pricing:

### Are there additional costs for Workflows?

Yes. Workflows are priced based on the same compute (CPU time) and requests (invocations) as Workers, as well as storage (state from a Workflow) and steps.

### Are Workflows available on the [Workers Free](https://developers.cloudflare.com/workers/platform/pricing/#workers) plan?

Yes.

### What is a Workflow invocation?

A Workflow invocation is when you trigger a new Workflow instance: for example, via the [Workers API](https://developers.cloudflare.com/workflows/build/workers-api/), Wrangler, the Cloudflare CLI (`cf`), or the REST API. Steps within a Workflow are not invocations.

### How do Workflows show up on my bill?

Workflows are billed as Workers, and share the same CPU time and request SKUs. Workflows billing also includes storage and step usage.

### Are there any limits to Workflows?

Refer to the published [limits](https://developers.cloudflare.com/workflows/reference/limits/) documentation.

[PreviousAgents ↗︎](https://developers.cloudflare.com/agents/)[NextLimits](https://developers.cloudflare.com/workflows/reference/limits/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/workflows/reference/pricing.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
