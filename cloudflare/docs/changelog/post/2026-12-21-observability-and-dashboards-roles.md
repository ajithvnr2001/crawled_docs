---
url: https://developers.cloudflare.com/changelog/post/2026-12-21-observability-and-dashboards-roles/
title: New Observability and Dashboards roles \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:15.456555+00:00
---

# New Observability and Dashboards roles · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-21-observability-and-dashboards-roles/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 21, 2026

## New Observability and Dashboards roles

[Cloudflare Observability](https://developers.cloudflare.com/observability/)[Analytics](https://developers.cloudflare.com/analytics/)[Cloudflare Fundamentals](https://developers.cloudflare.com/fundamentals/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now give account members and API tokens access to observability data and [custom dashboards](https://developers.cloudflare.com/analytics/custom-dashboards/) without assigning broader roles such as Administrator, Analytics, Workers. Use the three new account-scoped roles to grant only the access that teams need to monitor, investigate, or build dashboards.

Role | Available as | Grants  
---|---|---  
Observability Read | Member role and API token permission | Read access to account and zone analytics, custom dashboards, Workers analytics, Workers Observability, Zone Observability, and Logpush jobs, and notifications.  
Observability Write | Member role and API token permission | Everything in Observability Read, plus create, edit, and delete access for custom dashboards, Workers Observability, Zone Observability, logs, Logpush jobs, and notifications.  
Dashboards | Member role | Create, edit, and delete custom dashboards, and view account and zone analytics.  
  
To get started, assign a role from the **Analytics & Logs** category when you [add or edit an account member](https://developers.cloudflare.com/fundamentals/manage-members/manage/), or select the Observability Read or Observability Write account permission when you [create an API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/).

Note

Observability Read and Observability Write are account-scoped, so their zone permissions apply to every zone in the account. To limit an API token to specific zones, use the zone-level **Zone Observability** and **Logs** permissions instead.

For more information, refer to [Roles](https://developers.cloudflare.com/fundamentals/manage-members/roles/) and [API token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/).
