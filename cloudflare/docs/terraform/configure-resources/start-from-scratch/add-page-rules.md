---
url: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/add-page-rules/
title: Add exceptions with Page Rules \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:46.096822+00:00
---

# Add exceptions with Page Rules · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/add-page-rules/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /…

[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)

  4. /[Start from scratch](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/)
  5. /Add exceptions with Page Rules



# 4 – Add exceptions with Page Rules

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create Page Rules configuration2\. Preview and apply the changes3\. Verify changesNext steps

In the [Configure HTTPS settings](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/configure-https-settings/) tutorial, you configured zone settings that apply to all incoming requests for `example.com`. In this tutorial, you will add an exception to these settings using [Page Rules](https://developers.cloudflare.com/rules/page-rules/).

Specifically, you will increase the security level for a URL known to be expensive to render and cannot be cached: `https://www.example.com/expensive-db-call`. Additionally, you will add a redirect from the previous URL used to host this page.

## Prerequisites

  * Completed [Tutorial 1](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/initialize-terraform/)
  * Your API token also needs the **Page Rules: Edit** permission for your zone.



## 1\. Create Page Rules configuration

From the `dns` folder, create a folder for your Page Rules, copy the shared files into it, and initialize Terraform:
    
    
    mkdir ../page_rules
    cp provider.tf vars.tf terraform.tfvars ../page_rules/
    cd ../page_rules
    terraform init

Page Rules let you override zone settings for specific URL patterns. Create a file named `page_rules.tf` with two Page Rules:

page_rules.tfhcl
    
    
    # Increase security for expensive database operations
    resource "cloudflare_page_rule" "expensive_endpoint_security" {
      zone_id  = var.cloudflare_zone_id
      target   = "www.${var.domain}/expensive-db-call"
      priority = 1
      status   = "active"
    
      actions = {
        security_level = "under_attack"
      }
    }
    
    # Redirect old URLs to new location
    resource "cloudflare_page_rule" "legacy_redirect" {
      zone_id  = var.cloudflare_zone_id
      target   = "www.${var.domain}/old-location.php"
      priority = 2
      status   = "active"
    
      actions = {
        forwarding_url = {
          url         = "https://www.${var.domain}/expensive-db-call"
          status_code = 301
        }
      }
    }

The first rule increases security to "Under Attack" mode for your database endpoint. The second rule redirects old URLs with a 301 permanent redirect.

## 2\. Preview and apply the changes
    
    
    terraform plan
    terraform apply

## 3\. Verify changes

Test the redirect functionality:
    
    
    curl -I https://www.example.com/old-location.php

Expected output:
    
    
    HTTP/1.1 301 Moved Permanently
    Location: https://www.example.com/expensive-db-call

Test the increased security (Under Attack mode returns a challenge page):
    
    
    curl -I https://www.example.com/expensive-db-call

Expected output:
    
    
    HTTP/2 403
    cf-mitigated: challenge

The `cf-mitigated: challenge` header indicates the Under Attack mode is active, presenting visitors with a challenge page before allowing access to protect against DDoS attacks.

The call works as expected. In the first case, the Cloudflare global network responds with a `301` redirecting the browser to the new location. In the second case, the Cloudflare global network responds with a `403` and a challenge page, which is consistent with the Under Attack mode.

## Next steps

To track and review changes to your configuration, refer to [Versioning with Git](https://developers.cloudflare.com/terraform/versioning-with-git/).

[PreviousImprove performance](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/use-load-balancing/)[NextOverview](https://developers.cloudflare.com/terraform/configure-resources/bring-existing-configuration-into-terraform/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/start-from-scratch/add-page-rules.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
