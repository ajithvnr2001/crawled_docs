---
url: https://developers.cloudflare.com/byoip/troubleshooting/
title: Troubleshooting \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-17T08:12:49.087172+00:00
---

# Troubleshooting · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/troubleshooting/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /Troubleshooting



# Troubleshooting

Last updated Dec 16, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewuRPF filtering and packet lossNon-SNI supportSelf-serve onboarding API errorsPrefix delegations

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

For errors when you add a prefix, refer to [Add Prefix errors](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/#add-prefix-errors).

When onboarding BYOIP prefixes via the API, you may encounter the following errors:

Error code | Meaning | Resolution  
---|---|---  
`prefix_not_valid_and_approved` | The prefix has not passed all applicable validation checks or manual approval. | Use the [Prefix Details endpoint](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/methods/get/) and follow [Prefix validation checks](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/). When you use your own ASN, check ASN ownership and Autonomous System Provider Authorization (ASPA) validation. If all applicable checks pass but you still see this error, contact support for manual approval.  
`incomplete_bgp_deployment` | Cannot create a BGP prefix without a default edge service binding configured. | Configure a default edge service binding before creating BGP prefixes.  
`advertise_state_locked` | Cannot create a BGP prefix — the default edge service binding is still deploying. | Wait for the edge service binding deployment to complete, then retry.  
  
Note

Magic Transit customers can use self-serve BYOIP onboarding, with Cloudflare's ASN or their own ASN. The self-serve flow is not turned on by default for Magic Transit accounts. Contact your account team to turn it on for your account. Turning on the flow can take up to 10 business days.

## Prefix delegations

Use the following table to fix common problems when you create, use, or remove a [prefix delegation](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/). Account A owns the prefix, and Account B receives the delegation:

Problem | Cause | Solution  
---|---|---  
Account B is not in the **Edit IP Prefixes** list. | Your user is not a member of Account B. Account B can also be outside your first 50 accounts, sorted by name. | Use the [API](https://developers.cloudflare.com/byoip/delegate-a-prefix/#create-a-delegation) with the account ID of Account B.  
The **BYOIP addresses** tab shows an account ID instead of a name. | Account B is not in your first 50 accounts, sorted by name. | This is expected. Ask the owner of Account B to confirm the account ID.  
The API returns `cidr_not_within_prefix`. | The CIDR is not inside the prefix, or the prefix is not approved. | Use a CIDR inside the prefix. Make sure that the prefix is approved.  
The API returns `invalid_account_id`. | The account ID is not valid, or the account does not exist. | Copy the account ID again from the dashboard of Account B.  
The API returns `delegation_exists`. | A delegation for the same CIDR and account already exists. | List the delegations to confirm. No action is necessary.  
The removal returns `address_map_has_memberships`. | Account B has an address map that uses the delegated IP addresses and has zones or accounts attached. The removal would leave this address map with no IP addresses. | Refer to [If the removal fails](https://developers.cloudflare.com/byoip/delegate-a-prefix/#if-the-removal-fails).  
Account B gets `address_maps_not_enabled_on_account` when it saves an address map. | Address maps are not enabled on Account A. No other account with address maps delegated IP addresses to Account B. | Contact your account team to enable address maps on Account A.  
Account B cannot use the IP addresses with a service. | Account A did not bind the IP addresses to that service. | Ask Account A to update the [service binding](https://developers.cloudflare.com/byoip/service-bindings/).  
  
[PreviousRoute Leak Detection](https://developers.cloudflare.com/byoip/route-leak-detection/)[NextPrefix validation checks](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/troubleshooting/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
