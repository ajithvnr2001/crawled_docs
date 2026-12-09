---
url: https://developers.cloudflare.com/changelog/post/2026-12-09-security-center-terraform/
title: Manage security.txt and security scans with Terraform \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:12.240794+00:00
---

# Manage security.txt and security scans with Terraform · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-09-security-center-terraform/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 9, 2026

## Manage security.txt and security scans with Terraform

[Security Center](https://developers.cloudflare.com/security-center/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can now manage your `security.txt` file and turn Security Insights scans on or off with Terraform. Define and version these settings alongside your other Cloudflare configuration.

#### Manage your security.txt file

Use the [`cloudflare_security_txt` ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/security_txt) resource to manage your `security.txt` file.

The following example publishes a `security.txt` file with a contact email address and expiration date:
    
    
    resource "cloudflare_security_txt" "example" {
      zone_id = "<ZONE_ID>"
      enabled = true
      contact = ["mailto:security@example.com"]
      expires = "2027-06-01T00:00:00Z"
    }

For setup instructions, optional fields, and importing an existing configuration, refer to [Set up your security.txt file](https://developers.cloudflare.com/security-center/infrastructure/security-file/).

#### Control security scans

Use `cloudflare_security_insights_configuration` to turn Security Insights scans on or off for your account:
    
    
    resource "cloudflare_security_insights_configuration" "example" {
      account_id    = "<ACCOUNT_ID>"
      scans_enabled = true
    }

Set `scans_enabled` to `false` to turn scans off.

For resource arguments and examples, refer to the [Security Insights Terraform reference ↗︎](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/security_insights_configuration).
