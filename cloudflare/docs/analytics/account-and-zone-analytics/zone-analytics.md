---
url: https://developers.cloudflare.com/analytics/account-and-zone-analytics/zone-analytics/
title: Zone Analytics \u00b7 Cloudflare Analytics docs
method: scrapling+scrapegraph
fetched_at: 2026-12-29T09:16:20.393683+00:00
---

# Zone Analytics · Cloudflare Analytics docs

> Source: https://developers.cloudflare.com/analytics/account-and-zone-analytics/zone-analytics/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Analytics](https://developers.cloudflare.com/analytics/)
  3. /Account and zone analytics
  4. /Zone Analytics



# Zone Analytics

Last updated Dec 28, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewView your website analyticsReview your website metrics Requests Security Performance Workers Logs

The Cloudflare zone analytics is a major component of the overall Cloudflare Analytics product line. Specifically, this app gives you access to a wide range of metrics, collected at the website or domain level.

Note

Read [Cloudflare Analytics](https://developers.cloudflare.com/analytics/faq/about-analytics/) for general information about all of Cloudflare's analytics offerings. You can also understand the characteristics of the data that Cloudflare captures and processes.

* * *

## View your website analytics

To view metrics for your website, in the Cloudflare dashboard, select your domain and go to **Analytics**.

[ Go to **Requests** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/analytics/requests)

The Analytics page has tabs for **Requests** , **Visitors** , **Performance** , **Security** , **Cache** , **Origin** , **DNS** , and **Rules** , with one time range and one set of filters shared across all tabs. The detailed Requests, Security, Performance, and Workers views described in this page remain available from those tabs. To understand the various metrics available, refer to Review your website metrics.

* * *

## Review your website metrics

This section outlines the metrics available under each Analytics app tab. Before proceeding, note that each tab may contain:

  * One or more panels to further categorize the underlying metrics.
  * A dropdown (on the panel's top right) to filter metrics for a specific time period. Every plan can view at least the last 30 days. Longer time periods depend on the Cloudflare plan that your domain is associated with.



Note

Cloudflare analytics are case sensitive for paths and URIs. Make sure that filters or queries use the correct case.

Below is a summary of each Analytics app tab.

### Requests

#### Free plan

These metrics include legitimate user requests as well as crawlers and threats. The Requests tab features the following panels:

  * **Total requests** , **Total data transfer** , and **Total visits** \- Display totals for the selected time period. If you are using Cloudflare Workers, subrequests data will not be visible in zone analytics. Instead, you can find subrequests analytics under the **Workers & Pages** tab in the **Overview** section. Refer to [Worker Analytics](https://developers.cloudflare.com/analytics/account-and-zone-analytics/analytics-with-workers/#worker-analytics) for more information.
  * **Top countries** \- Lists the countries with the most requests. For a map of page views by country, go to the **Visitors** tab.



#### Pro, Business, or Enterprise plan

Analytics are based on Cloudflare's edge logs, with no need for third party scripts or trackers. The Requests tab features the following metrics:

  * **Requests** \- An HTTP request. A typical page view requires many requests. If you are using Cloudflare Workers, subrequests data will not be visible in zone analytics. Instead, you can find subrequests analytics under the **Workers & Pages** tab in the **Overview** section. Refer to [Worker Analytics](https://developers.cloudflare.com/analytics/account-and-zone-analytics/analytics-with-workers/#worker-analytics) for more information.
  * **Data Transfer** \- Total HTTP data transferred in responses.
  * **Page views** \- A page view is defined as a successful HTTP response with a content-type of HTML. Page views are available on the **Visitors** tab.
  * **Visits** \- A visit is defined as a page view that originated from a different website, or direct link. Cloudflare checks where the HTTP referer does not match the hostname. One visit can consist of multiple page views.



To receive more detailed metrics, **Add filter**. You can also filter each metric by:

  * Cache status
  * Data center
  * Source ASN
  * Country
  * Source device type
  * Source IP
  * Referer host
  * Host
  * HTTP method
  * HTTP version
  * Path
  * Query string
  * Content type
  * Edge status code
  * Origin status code
  * Security Action
  * Security Source
  * Source browser
  * Source operating system
  * Source user agent
  * X-Requested-With header



In addition, the following filters are available to Enterprise [Bot Management](https://developers.cloudflare.com/bots/get-started/bot-management/) customers only.

  * Source JA4 fingerprint
  * Source JA3 fingerprint



To change the time period, use the dropdown menu on the right-hand side above the graph. You can also drag to zoom on the graph.

### Security

For this tab, the number and type of charts may vary based on existing data and customer plan. Most of the metrics in this tab come from the Cloudflare Firewall app. The panels available include:

  * **Threats** \- Displays a data summary and an area chart showing threats against the site.
  * **Threats by Country** \- Is an interactive map highlighting the countries where threats originated. It also includes data tables with statistics on **Top Threat Countries / Regions** and **Top Crawlers / Bots.**
  * **Rate Limiting** (add-on service) - Features a line chart highlighting matching and blocked requests, based on rate limits. To learn more, consult [Rate Limiting Analytics](https://developers.cloudflare.com/waf/reference/legacy/old-rate-limiting/#analytics).
  * **Overview** \- Displays a set of pie charts for: **Total Threats Stopped** , **Traffic Served Over SSL** , and **Types of Threats Mitigated**. If available, the expandable **Details** link display a table with numerical data.



### Performance

The metrics aggregated under this tab span multiple Cloudflare services. The panels available include:

  * **Origin Performance (Argo)** (add-on service) - Displays metrics related to response time between the Cloudflare edge network and origin servers for the last 48 hours. For additional details, refer to [Argo Analytics](https://developers.cloudflare.com/argo-smart-routing/analytics/).
  * **Overview** \- Displays a set of pie charts for: **Client HTTP Version Used** , **Bandwidth Saved** , and **Content Type Breakdown**. If available, the expandable **Details** link display a table with numerical data.



### Workers

This panel features metrics for Cloudflare Workers. To learn more, read [Cloudflare analytics with Workers](https://developers.cloudflare.com/analytics/account-and-zone-analytics/analytics-with-workers/).

### Logs

The Logs tab is not a metrics feature. Instead, Customers in the Enterprise plan can enable the [Cloudflare Logs Logpush](https://developers.cloudflare.com/logs/logpush/) service. You can use Logpush to download and analyze data using any analytics tool of your choice. 

[PreviousUnderstanding sampling in Cloudflare Analytics](https://developers.cloudflare.com/analytics/sampling/)[NextAccount analytics (beta)](https://developers.cloudflare.com/analytics/account-and-zone-analytics/account-analytics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/analytics/account-and-zone-analytics/zone-analytics.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
