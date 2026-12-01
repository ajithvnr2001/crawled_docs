---
url: https://developers.cloudflare.com/byoip/troubleshooting/
title: Troubleshooting \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:48.245410+00:00
---

# Troubleshooting · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/troubleshooting/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /Troubleshooting



# Troubleshooting

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewuRPF filtering and packet lossNon-SNI supportSelf-serve onboarding API errors

The following topics are useful for troubleshooting BYOIP issues.

## uRPF filtering and packet loss

Routers receive IP packets and forward the packets to the destination IP address. Unicast Reverse Path Forwarding (uRPF) is a security feature that can prevent spoofing attacks. uRPF operates under two modes: strict and loose mode.

Under **strict mode** , the router performs two checks on incoming packets to look for a matching entry in the source routing table and to determine whether the interface that received the packet can be used to reach the source. If the incoming IP packets pass both checks, the packets are forwarded; if the checks do not pass, the packets are dropped.

When uRPF is set to loose mode, the router performs a single check when it receives an IP packet to look for a source's matching entry in the routing table.

If you are experiencing packet loss as a result of an upstream ISP implementing uRPF filtering, contact your ISP and request the link be set to **loose mode**.

## Non-SNI support

Currently, BYOIP cannot be used with [legacy custom certificates](https://developers.cloudflare.com/ssl/edge-certificates/custom-certificates/uploading/) to support [non-SNI](https://developers.cloudflare.com/ssl/reference/browser-compatibility/#non-sni-support) requests.

Instead, you can use Address Maps to set a default SNI for IPs on your account or zone. Refer to [Setup](https://developers.cloudflare.com/byoip/address-maps/setup/#non-sni-support) for further guidance.

## Self-serve onboarding API errors

When onboarding BYOIP prefixes via the API, you may encounter the following errors:

Error code | Meaning | Resolution  
---|---|---  
`prefix_not_valid_and_approved` | The prefix has not passed all applicable validation checks or manual approval. | Use the [Prefix Details endpoint](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/methods/get/) and follow [Prefix validation checks](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/). When you use your own ASN, check ASN ownership and Autonomous System Provider Authorization (ASPA) validation. If all applicable checks pass but you still see this error, contact support for manual approval.  
`incomplete_bgp_deployment` | Cannot create a BGP prefix without a default edge service binding configured. | Configure a default edge service binding before creating BGP prefixes.  
`advertise_state_locked` | Cannot create a BGP prefix — the default edge service binding is still deploying. | Wait for the edge service binding deployment to complete, then retry.  
  
Note

Self-serve BYOIP onboarding is not available for prefixes used with Cloudflare Magic Transit by default. If you are an existing Magic Transit customer and want to test self-serve BYOIP onboarding, contact your account team to confirm eligibility and enable the required account configuration.

[PreviousRoute Leak Detection](https://developers.cloudflare.com/byoip/route-leak-detection/)[NextPrefix validation checks](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/troubleshooting/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
