---
url: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/
title: Start from scratch \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.061833+00:00
---

# Start from scratch · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)
  4. /Start from scratch



# Start from scratch

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSteps

If you have not configured Cloudflare yet, you can build your configuration in Terraform from the start. These tutorials set up a new zone, `example.com`. Start with tutorial 1, which creates the DNS record and the shared files that the other tutorials use. Each product gets its own folder, so you can plan and apply its changes separately.

Before you start, complete [Get started](https://developers.cloudflare.com/terraform/get-started/). Each tutorial lists the API token permissions and any other prerequisites it needs.

Note

Terraform code snippets in these tutorials refer to the v5 provider only.

## Steps

  1. [Initialize Terraform](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/initialize-terraform/): create a DNS record that points `www.example.com` to a web server.
  2. [Configure HTTPS settings](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/configure-https-settings/): turn on TLS 1.3 and Automatic HTTPS Rewrites, and set the SSL mode to Full (strict).
  3. [Improve performance](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/use-load-balancing/): add a second web server, and use Load Balancing to spread traffic between both servers.
  4. [Add exceptions with Page Rules](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/add-page-rules/): raise the security level for one URL, and redirect an old URL.



[PreviousOverview](https://developers.cloudflare.com/terraform/configure-resources/)[NextInitialize Terraform](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/initialize-terraform/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/start-from-scratch/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
