---
url: https://developers.cloudflare.com/changelog/post/2026-12-02-google-cloud-support/
title: Cloud Workload Security supports Google Cloud \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:41.832900+00:00
---

# Cloud Workload Security supports Google Cloud · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-02-google-cloud-support/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 2, 2026

## Cloud Workload Security supports Google Cloud

[Cloud Workload Security](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Cloud Workload Security (CWS)](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/) now supports Google Cloud, in addition to Cloudflare and Amazon Web Services (AWS). Route Google Cloud API requests through the CWS proxy to apply policy guardrails before requests reach Google Cloud.

You can use workload filters and policies to allow approved operations and, when enforcement is enabled, block requests that violate your rules. For example, apply stricter controls to production projects than to development projects.

Use `application.name == "GCP"` in workload and policy filters to select Google Cloud requests. Target projects and locations with the `application.gcp.project_id`, `application.gcp.project_number`, and `application.gcp.location` fields. The proxy evaluates each part of a Google Cloud batch request as its own request.

Google Cloud support requires version 0.2.0 or later of the CWS proxy. Upgrade your proxies before you use the new fields in filters.

Starting in this version, the systemd service installed by the proxy's Linux packages writes logs to `/var/log/cws-proxy/` with daily rotation.

For field descriptions and request handling, refer to [Supported cloud providers](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/platform/#supported-cloud-providers).
