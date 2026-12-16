---
url: https://developers.cloudflare.com/spectrum/protocols-per-plan/
title: Protocols per plan \u00b7 Cloudflare Spectrum docs
method: scrapling+scrapegraph
fetched_at: 2026-12-16T13:18:19.489505+00:00
---

# Protocols per plan · Cloudflare Spectrum docs

> Source: https://developers.cloudflare.com/spectrum/protocols-per-plan/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Spectrum](https://developers.cloudflare.com/spectrum/)
  3. /Protocols per plan



# Protocols per plan

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

On this table, you have information about which protocols are available per plan.

| Free | Pro | Business | Enterprise  
---|---|---|---|---  
Availability | No | Paid add-on | Paid add-on | Yes  
TCP (IP or DNS origin) | No | No | No | Paid add-on  
TCP (Worker origin, beta) | No | One app per zone | One app per zone | Paid add-on  
UDP (IP or DNS origin) | No | No | No | Paid add-on  
UDP (Worker origin, beta) | No | One app per zone | One app per zone | Paid add-on  
HTTP | No | No | No | Paid add-on  
HTTPS | No | No | No | Paid add-on  
Minecraft (one app allowed) | No | Yes | Yes | Yes  
SSH (one app allowed) | No | Yes | Yes | Yes  
RDP (one app allowed) | No | No | Yes | Yes  
  
On Pro and Business zones without Spectrum Enterprise, you can create one TCP and one UDP application with a [Worker origin](https://developers.cloudflare.com/spectrum/how-to/route-traffic-to-a-worker/) in addition to your other plan-supported applications. Each application uses a single port. With Spectrum Enterprise, check that UDP is enabled before creating a UDP application.

The Enterprise column requires Spectrum Enterprise access, which is separate from a zone's Enterprise plan. [TLS termination](https://developers.cloudflare.com/spectrum/reference/settings-by-plan/) requires Spectrum Enterprise. Applications on Pro and Business subscriptions without Spectrum Enterprise pass TCP traffic through without terminating TLS.

[PreviousOverview](https://developers.cloudflare.com/spectrum/)[NextBYOIP](https://developers.cloudflare.com/spectrum/about/byoip/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/spectrum/protocols-per-plan.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
