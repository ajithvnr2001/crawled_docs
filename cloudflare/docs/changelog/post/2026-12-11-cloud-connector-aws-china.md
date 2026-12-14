---
url: https://developers.cloudflare.com/changelog/post/2026-12-11-cloud-connector-aws-china/
title: Cloud Connector supports Amazon S3 in the AWS China Regions \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-14T17:01:09.922156+00:00
---

# Cloud Connector supports Amazon S3 in the AWS China Regions · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-11-cloud-connector-aws-china/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 11, 2026

## Cloud Connector supports Amazon S3 in the AWS China Regions

[Rules](https://developers.cloudflare.com/rules/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

[Cloud Connector](https://developers.cloudflare.com/rules/cloud-connector/) rules for Amazon S3 can now use hostnames in the AWS China Regions, which end in `.amazonaws.com.cn`. Supported formats are `*s3.<REGION>.amazonaws.com.cn`, `*s3.dualstack.<REGION>.amazonaws.com.cn`, and `*s3-website.<REGION>.amazonaws.com.cn`.

Create these rules with the [API](https://developers.cloudflare.com/rules/cloud-connector/create-api/) or [Terraform](https://developers.cloudflare.com/rules/cloud-connector/create-terraform/). Refer to [Amazon Web Services - S3](https://developers.cloudflare.com/rules/cloud-connector/providers/#amazon-web-services---s3) for details.
