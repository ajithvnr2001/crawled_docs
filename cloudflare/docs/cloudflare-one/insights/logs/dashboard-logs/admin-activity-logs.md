---
url: https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/admin-activity-logs/
title: Admin activity logs \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:24.217393+00:00
---

# Admin activity logs · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/admin-activity-logs/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Insights](https://developers.cloudflare.com/cloudflare-one/insights/)[Logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/)

  4. /[Dashboard logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/)
  5. /Admin activity logs



# Admin activity logs

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewExplanation of the fieldsExport admin activity logs

Admin activity logs record configuration changes made by members of your Cloudflare account. These logs are useful for auditing who changed a policy or setting and investigating unexpected configuration changes. Use these logs to monitor when a member creates, updates, or deletes configurations in your [Zero Trust organization](https://developers.cloudflare.com/cloudflare-one/setup/#create-a-zero-trust-organization).

To view admin activity logs, log in to the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) and go to **Zero Trust** > **Insights** > **Logs** > **Admin activity logs**.

To list admin activity logs with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), run `cf accounts logs audit list` and filter by the Zero Trust product category. The API token needs **Account Settings Read** permission.
    
    
    cf accounts logs audit list \
      --product-category zerotrust \
      --since 2026-01-01T00:00:00Z \
      --before 2026-01-02T00:00:00Z \
      --limit 25

`--since` and `--before` are required. To filter by product, use `--resource-product` (for example, `access`, `gateway`, or `devices`). To list all valid values, run `cf accounts logs audit product-categories`. To filter by the member who made the change, use `--actor-email user@example.com`.

## Explanation of the fields

Field | Description | Example Value  
---|---|---  
Email | User who performed the action | [josephli@cloudflare.com](mailto:josephli@cloudflare.com)  
Product | Cloudflare product being modified | Tunnel  
Resource | Specific resource type within the product | Route  
Event | Action performed (Create, Update, Delete) | Create  
Date | Timestamp of when the action occurred | April 30, 2026 • 12:19 AM  
User IP Address | IP address of the user who made the change | 2a09:bac6:6447:523::83:30  
Interface | How the change was initiated | API  
Audit record | Unique identifier for the audit log entry | caf1a547-17cc-484a-b4ce-5d3b32771a8f  
Old value | Previous configuration state (empty for creates) |   
New value | New configuration state after the change | JSON object with fields like comment, network, tun_type, tunnel_id, virtual_network_id  
  
## Export admin activity logs

Enterprise users can export admin activity logs to a third-party storage destination or SIEM using [Logpush](https://developers.cloudflare.com/cloudflare-one/insights/logs/logpush/). For a list of all available fields, refer to [Audit Logs V2](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/audit_logs_v2/).

[PreviousOverview](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/)[NextAccess authentication logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/access-authentication-logs/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/insights/logs/dashboard-logs/admin-activity-logs.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
