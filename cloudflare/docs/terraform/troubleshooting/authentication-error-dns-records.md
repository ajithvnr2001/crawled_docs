---
url: https://developers.cloudflare.com/terraform/troubleshooting/authentication-error-dns-records/
title: 403 Authentication error when creating DNS records \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:53.854696+00:00
---

# 403 Authentication error when creating DNS records · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/troubleshooting/authentication-error-dns-records/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /Troubleshooting
  4. /403 Authentication error when creating DNS records



# 403 Authentication error when creating DNS records

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

When creating DNS records using Terraform, the API returns a `403` error with `Authentication error (10000)`.

This means your API token does not have the **DNS: Edit** permission for the zone. Add the permission to the token, and run `terraform apply` again.

[PreviousWorkers ↗︎](https://developers.cloudflare.com/workers/platform/infrastructure-as-code/)[NextRule IDs change when I modify a ruleset](https://developers.cloudflare.com/terraform/troubleshooting/rule-id-changes/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/troubleshooting/authentication-error-dns-records.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
