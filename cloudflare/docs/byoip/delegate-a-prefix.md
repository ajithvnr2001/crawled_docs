---
url: https://developers.cloudflare.com/byoip/delegate-a-prefix/
title: Delegate a prefix \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:40.989177+00:00
---

# Delegate a prefix · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/delegate-a-prefix/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /Delegate a prefix



# Delegate a prefix

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you beginChoose the dashboard or the APICreate a delegationVerify a delegationChange a delegationRemove a delegation If the removal failsRelated resources

Use a prefix delegation to let another Cloudflare account use IP addresses from your BYOIP prefix. To learn how delegations work, refer to [Prefix delegations](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/).

In this page, Account A owns the prefix, and Account B receives the delegation.

## Before you begin

  * Account A has an approved BYOIP prefix. Refer to [Get started](https://developers.cloudflare.com/byoip/get-started/).
  * You have the account ID of Account B. To find an account ID, refer to [Find account and zone IDs](https://developers.cloudflare.com/fundamentals/account/find-account-and-zone-ids/).
  * If Account B will use address maps, address maps are enabled on Account A.



## Choose the dashboard or the API

In the dashboard, you create and remove delegations in the **Edit IP Prefixes** form. The form has these limits:

Requirement | Dashboard (Edit IP Prefixes form) | API  
---|---|---  
Delegate the entire prefix | Yes | Yes  
Delegate part of the prefix (a smaller CIDR) | No | Yes  
Delegate to an account that you are not a member of | No | Yes  
Delegate to an account that is not in your first 50 accounts, sorted by name | No | Yes  
  
On the **BYOIP addresses** tab, the dashboard shows an account name only for your first 50 accounts. For other delegated accounts, it shows the account ID. The delegation is still valid.

## Create a delegation

  1. In the Cloudflare dashboard for Account A, go to **IP addresses** > **Address space**.

[ Go to **Address space** ↗ ](https://dash.cloudflare.com/?to=/:account/ip-addresses/address-space)
  2. Select the **BYOIP addresses** tab.

  3. Find the prefix, and then select **Edit**. **Edit IP Prefixes** opens.

  4. Under **Delegations** , select **Add Delegation**.

  5. In the new list, select Account B. The list shows the first 50 accounts that your user is a member of, sorted by name. Accounts that already have a delegation for this prefix are not available.

  6. Select **Save**.




Send a `POST` request with the CIDR to delegate and the account ID of Account B. The CIDR must be inside the prefix.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `IP Prefixes: Write`

Create Prefix Delegationbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"cidr": "203.0.113.16/28",
    		"delegated_account_id": "<ACCOUNT_B_ID>"
    	}'

The response includes an `id` for the delegation. You need this ID to remove the delegation.

To delegate one IP address, use a `/32` CIDR for IPv4 or a `/128` CIDR for IPv6. For example, `203.0.113.17/32` or `2001:db8::17/128`.

To delegate IP addresses to more than one account, send one request for each account.

Account B can use the IP addresses only with the service that Account A bound them to. Refer to [Service bindings](https://developers.cloudflare.com/byoip/service-bindings/).

## Verify a delegation

To list the delegations for a prefix, send a `GET` request:

List Prefix Delegationsbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Each delegation includes the `cidr` and the `delegated_account_id`. Compare the `delegated_account_id` with the account ID of Account B.

In Account B, confirm that the delegated IP addresses are available. For example, add one IP address to an [address map](https://developers.cloudflare.com/byoip/address-maps/setup/) or a [Spectrum application](https://developers.cloudflare.com/spectrum/about/byoip/).

## Change a delegation

To change the CIDR or the account, remove the delegation, and then create a new one.

## Remove a delegation

Caution

Removing a delegation can stop services in Account B that use the delegated IP addresses. Tell the owner of Account B before you remove a delegation.

Before you remove a delegation, ask the owner of Account B to check its address maps. If an address map has zones or accounts attached and contains only delegated IP addresses, the removal fails. Refer to If the removal fails.

  1. In the Cloudflare dashboard for Account A, go to **IP addresses** > **Address space**.

[ Go to **Address space** ↗ ](https://dash.cloudflare.com/?to=/:account/ip-addresses/address-space)
  2. Select the **BYOIP addresses** tab.

  3. Find the prefix, and then select **Edit**. **Edit IP Prefixes** opens.

  4. Under **Delegations** , find Account B, and then select **Remove**.

  5. Select **Save**.




Note

If Account B has more than one delegation on the same prefix, use the API to remove them. The dashboard cannot remove these delegations correctly.

  1. Get the delegation ID. Refer to Verify a delegation.

  2. Send a `DELETE` request:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `IP Prefixes: Write`
Delete Prefix Delegationbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations/$DELEGATION_ID" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"




For what Cloudflare removes in Account B, refer to [Effects of removing a delegation](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/#effects-of-removing-a-delegation).

### If the removal fails

The removal returns `address_map_has_memberships` when an address map in Account B blocks it. Cloudflare then makes no changes. To learn why, refer to [Effects of removing a delegation](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/#effects-of-removing-a-delegation).

**If you own Account A (the prefix owner):** ask the owner of Account B to change the address map. Then remove the delegation again.

**If you own Account B (the delegated account):** change the address map that uses the delegated IP addresses. Do one of the following:

  * Add other IP addresses to the address map. Your zones then use those IP addresses.
  * Remove all zones and accounts from the address map. Those zones then stop using the address map.
  * Turn off the address map, and then delete it. Those zones then stop using the address map.



Then tell the owner of Account A to remove the delegation again.

## Related resources

  * [Prefix delegations](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/)
  * [Troubleshooting](https://developers.cloudflare.com/byoip/troubleshooting/#prefix-delegations)
  * [Service bindings](https://developers.cloudflare.com/byoip/service-bindings/)
  * [Address maps](https://developers.cloudflare.com/byoip/address-maps/)
  * [Prefix Delegations API](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/subresources/delegations/methods/list/)



[PreviousCDN and Spectrum](https://developers.cloudflare.com/byoip/service-bindings/cdn-and-spectrum/)[NextRoute Leak Detection](https://developers.cloudflare.com/byoip/route-leak-detection/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/delegate-a-prefix.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
