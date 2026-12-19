---
url: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/configure-https-settings/
title: Configure HTTPS settings \u00b7 Cloudflare Terraform docs
method: scrapling+scrapegraph
fetched_at: 2026-12-19T07:36:45.966282+00:00
---

# Configure HTTPS settings · Cloudflare Terraform docs

> Source: https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/configure-https-settings/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Terraform](https://developers.cloudflare.com/terraform/)
  3. /…

[Configure resources](https://developers.cloudflare.com/terraform/configure-resources/)

  4. /[Start from scratch](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/)
  5. /Configure HTTPS settings



# 2 – Configure HTTPS settings

Last updated Dec 18, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisites1\. Create zone setting configuration2\. Preview and apply the changes3\. Verify the settings

After setting up basic DNS records, you can configure zone settings using Terraform. This tutorial shows how to enable [TLS 1.3](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/tls-13/), [Automatic HTTPS Rewrites](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/automatic-https-rewrites/), and [Strict SSL mode](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) using the updated v5 provider.

## Prerequisites

  * Completed [Tutorial 1](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/initialize-terraform/)
  * Your API token also needs the **Zone Settings: Edit** permission for your zone.
  * Valid SSL certificate on your origin server (use the [Cloudflare Origin CA](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) to generate one for strict SSL mode)



## 1\. Create zone setting configuration

From the `dns` folder, create a folder for your zone settings, copy the shared files into it, and initialize Terraform:
    
    
    mkdir ../zone_settings
    cp provider.tf vars.tf terraform.tfvars ../zone_settings/
    cd ../zone_settings
    terraform init

Create a file named `zone_settings.tf`:

zone_settings.tfhcl
    
    
    # Enable TLS 1.3
    resource "cloudflare_zone_setting" "tls_1_3" {
      zone_id    = var.cloudflare_zone_id
      setting_id = "tls_1_3"
      value      = "on"
    }
    
    # Enable automatic HTTPS rewrites
    resource "cloudflare_zone_setting" "automatic_https_rewrites" {
      zone_id    = var.cloudflare_zone_id
      setting_id = "automatic_https_rewrites"
      value      = "on"
    }
    
    # Set SSL mode to strict
    resource "cloudflare_zone_setting" "ssl" {
      zone_id    = var.cloudflare_zone_id
      setting_id = "ssl"
      value      = "strict"
    }

Some of these settings may already have these values on your zone. Terraform still records them in its state, and manages them from now on.

## 2\. Preview and apply the changes

Review the proposed changes:
    
    
    terraform plan

Expected output
    
    
    Terraform will perform the following actions:
    
      # cloudflare_zone_setting.automatic_https_rewrites will be created
      + resource "cloudflare_zone_setting" "automatic_https_rewrites" {
          + editable       = (known after apply)
          + enabled        = (known after apply)
          + id             = (known after apply)
          + modified_on    = (known after apply)
          + setting_id     = "automatic_https_rewrites"
          + time_remaining = (known after apply)
          + value          = "on"
          + zone_id        = "<ZONE_ID>"
        }
    
      # cloudflare_zone_setting.ssl will be created
      + resource "cloudflare_zone_setting" "ssl" {
          + editable       = (known after apply)
          + enabled        = (known after apply)
          + id             = (known after apply)
          + modified_on    = (known after apply)
          + setting_id     = "ssl"
          + time_remaining = (known after apply)
          + value          = "strict"
          + zone_id        = "<ZONE_ID>"
        }
    
      # cloudflare_zone_setting.tls_1_3 will be created
      + resource "cloudflare_zone_setting" "tls_1_3" {
          + editable       = (known after apply)
          + enabled        = (known after apply)
          + id             = (known after apply)
          + modified_on    = (known after apply)
          + setting_id     = "tls_1_3"
          + time_remaining = (known after apply)
          + value          = "on"
          + zone_id        = "<ZONE_ID>"
        }
    
    Plan: 3 to add, 0 to change, 0 to destroy.

Note

The plan also warns that zone settings cannot be destroyed from Terraform. If you remove one of these resources, the setting keeps its current value in Cloudflare.

Apply the configuration:
    
    
    terraform apply

Type `yes` when prompted.

## 3\. Verify the settings

Confirm that your zone accepts TLS 1.3 connections:
    
    
    curl -v --tlsv1.3 https://www.example.com 2>&1 | grep "SSL connection\|error"

[PreviousInitialize Terraform](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/initialize-terraform/)[NextImprove performance](https://developers.cloudflare.com/terraform/configure-resources/start-from-scratch/use-load-balancing/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/terraform/configure-resources/start-from-scratch/configure-https-settings.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
