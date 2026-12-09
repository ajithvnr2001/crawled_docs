---
url: https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-network-policies/recommended-network-policies/
title: Recommended network policies \u00b7 Cloudflare Learning Paths
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:33.730576+00:00
---

# Recommended network policies · Cloudflare Learning Paths

> Source: https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-network-policies/recommended-network-policies/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Learning Paths](https://developers.cloudflare.com/learning-paths/)
  3. /…

Secure Internet Traffic

  4. /[Build network security policies](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-network-policies/)
  5. /Recommended network policies



# Recommended network policies

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewQuarantined-Users-NET-Restricted-AccessPosture-Fail-NET-Restricted-AccessFinanceUsers-NET-HTTPS-FinanceServers (example)All-NET-Internet-BlocklistAll-NET-SSH-Internet-AllowlistAll-NET-NO-HTTP-HTTPS-Internet-DenyAll-NET-InternalNetwork-ImplicitDenyAll-NET-ApplicationAccess-Allow

We recommend you add the following network policies to build an Internet and SaaS app security strategy for your organization.

For additional commonly used network policy examples, refer to [Common network policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/). For more information on building network policies, refer to [Network policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/).

Some policies on this page include a **Cloudflare CLI (cf)** tab. To use it, install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

## Quarantined-Users-NET-Restricted-Access

Restrict access for users included in an identity provider (IdP) user group for risky users. This policy ensures your security team can restrict traffic for users of whom malicious or suspicious activity was detected.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | not in list | _Quarantined-Users-IPAllowlist_ | Or | Block  
SNI | not in list | _Quarantined-Users-HostAllowlist_ | Or |   
SNI Domain | not in list | _Quarantined-Users-DomainAllowlist_ | And |   
User Group Names | in | _Quarantined Users_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Quarantined-Users-NET-Restricted-Access",
    		"description": "Restrict access for users included in an IdP user group for risky users",
    		"precedence": 0,
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "not(net.dst.ip in $<IP_ALLOWLIST_UUID>) or not(net.sni.host in $<HOST_ALLOWLIST_UUID>) or not(any(net.sni.domains[] in $<DOMAIN_ALLOWLIST_UUID>))",
    		"identity": "any(identity.groups.name[] in {\"Quarantined Users\"})"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "quarantined_users_net_restricted_access" {
      account_id  = var.cloudflare_account_id
      name        = "Quarantined-Users-NET-Restricted-Access"
      description = "Restrict access for users included in an IdP user group for risky users"
      precedence  = 0
      enabled     = true
      action      = "block"
      filters     = ["l4"]
      traffic     = "not(net.dst.ip in ${"$"}${cloudflare_zero_trust_list.ip_allowlist.id}) or not(net.sni.host in ${"$"}${cloudflare_zero_trust_list.host_allowlist.id}) or not(any(net.sni.domains[*] in ${"$"}${cloudflare_zero_trust_list.domain_allowlist.id}))"
      identity    = "any(identity.groups.name[*] in {\"Quarantined Users\"})"
    }

## Posture-Fail-NET-Restricted-Access

Restrict access for devices where baseline posture checks have not passed. If posture checks are integrated with service providers such as Crowdstrike or Intune via the API, this policy dynamically blocks access for devices that do not meet predetermined security requirements.

Restrict access for users included in an identity provider (IdP) user group for risky users. This policy ensures your security team can restrict traffic for users of whom malicious or suspicious activity was detected.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | not in list | _Posture-Fail-IPAllowlist_ | Or | Block  
SNI | not in list | _Posture-Fail-HostAllowlist_ | Or |   
SNI Domain | not in list | _Posture-Fail-DomainAllowlist_ | And |   
Passed Device Posture Checks | not in | _Disk encryption_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Posture-Fail-NET-Restricted-Access",
    		"description": "Restrict access for devices where baseline posture checks have not passed",
    		"precedence": 10,
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "not(net.dst.ip in $<IP_ALLOWLIST_UUID>) or not(net.sni.host in $<HOST_ALLOWLIST_UUID>) or not(any(net.sni.domains[] in $<DOMAIN_ALLOWLIST_UUID>))",
    		"device_posture": "not(any(device_posture.checks.passed[] in {\"<DEVICE_POSTURE_CHECK_UUID>\"}))"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "posture_fail_net_restricted_access" {
      account_id  = var.cloudflare_account_id
      name        = "Posture-Fail-NET-Restricted-Access"
      description = "Restrict access for devices where baseline posture checks have not passed"
      precedence  = 10
      enabled     = true
      action      = "block"
      filters     = ["l4"]
      traffic     = "not(net.dst.ip in ${"$"}${cloudflare_zero_trust_list.ip_allowlist.id}) or not(net.sni.host in ${"$"}${cloudflare_zero_trust_list.host_allowlist.id}) or not(any(net.sni.domains[*] in ${"$"}${cloudflare_zero_trust_list.domain_allowlist.id}))"
      device_posture = "not(any(device_posture.checks.passed[*] in {\"${cloudflare_device_posture_rule.baseline_check.id}\"}))"
    }

To match an OS or OS version directly, use [device attribute selectors](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/). You can add Cloudflare One Client device posture checks for health requirements, such as [Disk encryption](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/disk-encryption/) and [Domain joined](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/client-checks/domain-joined/). For more information on device posture checks, refer to [Enforce device posture](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/).

## FinanceUsers-NET-HTTPS-FinanceServers (example)

Allow HTTPS access for user groups. For example, the following policy gives finance users access to any known financial applications:

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in list | _Finance Servers_ | And | Allow  
User Group Names | in | _Finance Users_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "FinanceUsers-NET-HTTPS-FinanceServers",
    		"description": "Allow HTTPS access for user groups",
    		"precedence": 20,
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in $<FINANCE_SERVERS_LIST_UUID>",
    		"identity": "any(identity.groups.name[*] in {\"Finance Users\"})"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "finance_users_net_https_finance_servers" {
      account_id  = var.cloudflare_account_id
      name        = "FinanceUsers-NET-HTTPS-FinanceServers"
      description = "Allow HTTPS access for user groups"
      precedence  = 20
      enabled     = true
      action      = "allow"
      filters     = ["l4"]
      traffic     = "net.dst.ip in ${"$"}${cloudflare_zero_trust_list.finance_servers_list.id}"
      identity    = "any(identity.groups.name[*] in {\"Finance Users\"})"
    }

## All-NET-Internet-Blocklist

Block traffic to destination IPs, SNIs, and SNI domains that are malicious or pose a threat to your organization.

You can implement this policy by either creating custom blocklists or by using blocklists provided by threat intelligence partners or regional Computer Emergency and Response Teams (CERTs). Ideally, your CERTs can update the blocklist with an [API automation](https://developers.cloudflare.com/security-center/intel-apis/) to provide real-time threat protection.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in list | _IP Blocklist_ | Or | Block  
SNI | in list | _Host Blocklist_ | Or |   
SNI Domain | in list | _Domain Blocklist_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "All-NET-Internet-Blocklist",
    		"description": "Block traffic to malicious or risky destination IPs, SNIs, and SNI domains",
    		"precedence": 30,
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in $<IP_BLOCKLIST_UUID> and net.sni.host in $<HOST_BLOCKLIST_UUID> and any(net.sni.domains[*] in $<DOMAIN_BLOCKLIST_UUID>)"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "finance_users_net_https_finance_servers" {
      account_id  = var.cloudflare_account_id
      name        = "All-NET-Internet-Blocklist"
      description = "Block traffic to malicious or risky destination IPs, SNIs, and SNI domains"
      precedence  = 30
      enabled     = true
      action      = "block"
      filters     = ["l4"]
      traffic     = "net.dst.ip in ${"$"}${cloudflare_zero_trust_list.ip_blocklist.id} and net.sni.host in ${"$"}${cloudflare_zero_trust_list.host_blocklist.id} and any(net.sni.domains[*] in ${"$"}${cloudflare_zero_trust_list.domain_blocklist.id})"
    }

Note

The **Detected Protocol** selector is only available for Enterprise users. For more information, refer to [Protocol detection](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/).

## All-NET-SSH-Internet-Allowlist

Allow SSH traffic to specific endpoints on the Internet for specific users. You can create a similar policy for other non-web endpoints that required access.

Optionally, you can include a selector to filter by source IP or IdP group.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in list | _SSHAllowList_ | Or | Allow  
SNI | in list | _SSHAllowlistFQDN_ | And |   
Detected Protocol | is | _SSH_ | And |   
User Group Names | in | _SSH-Allowed-Users_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "All-NET-SSH-Internet-Allowlist",
    		"description": "Allow SSH traffic to specific endpoints on the Internet for specific users",
    		"precedence": 40,
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in $<SSH_IP_ALLOWLIST_UUID> and net.sni.host in $<SSH_FQDN_ALLOWLIST_UUID> and net.detected_protocol == \"ssh\"",
    		"identity": "any(identity.groups.name[*] in {\"SSH-Allowed-Users\"})"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "all_net_ssh_internet_allowlist" {
      account_id  = var.cloudflare_account_id
      name        = "All-NET-SSH-Internet-Allowlist"
      description = "Allow SSH traffic to specific endpoints on the Internet for specific users"
      precedence  = 40
      enabled     = true
      action      = "allow"
      filters     = ["l4"]
      traffic     = "net.dst.ip in ${"$"}${cloudflare_zero_trust_list.ssh_ip_allowlist.id} and net.sni.host in ${"$"}${cloudflare_zero_trust_list.ssh_fqdn_allowlist.id} and net.detected_protocol == \"ssh\""
      identity    = "any(identity.groups.name[*] in {\"SSH-Allowed-Users\"})"
    }

## All-NET-NO-HTTP-HTTPS-Internet-Deny

Block all non-web traffic towards the Internet. By using the **Detected Protocol** selector, you will ensure alternative ports for HTTP and HTTPS are allowed.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | not in list | _InternalNetwork_ | And | Block  
Detected Protocol | not in | _HTTP_ , _HTTP2_ |  |   
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "All-NET-NO-HTTP-HTTPS-Internet-Deny",
    		"description": "Block all non-web traffic towards the Internet",
    		"precedence": 50,
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "not(net.dst.ip in $<INTERNAL_NETWORK_IP_LIST_UUID>) and not(net.detected_protocol in {\"http\" \"http2\"})"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "all_net_no_http_https_internet_deny" {
      account_id  = var.cloudflare_account_id
      name        = "All-NET-NO-HTTP-HTTPS-Internet-Deny"
      description = "Block all non-web traffic towards the Internet"
      precedence  = 50
      enabled     = true
      action      = "block"
      filters     = ["l4"]
      traffic     = "not(net.dst.ip in ${"$"}${cloudflare_zero_trust_list.internal_network_ip_list.id}) and not(net.detected_protocol in {\"http\" \"http2\"})"
    }

## All-NET-InternalNetwork-ImplicitDeny

Implicitly deny all of your internal IP ranges included in a list. We recommend you place this policy at the [bottom of your policy list](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/understand-policies/order-of-enforcement/#order-of-precedence) to ensure you explicitly approve traffic defined in the above policies.

Selector | Operator | Value | Action  
---|---|---|---  
Destination IP | in list | _Internal Network IPs_ | Block  
  
Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "All-NET-InternalNetwork-ImplicitDeny",
    		"description": "Implicitly deny all of your internal IP ranges included in a list",
    		"precedence": 60,
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in $<INTERNAL_NETWORK_IP_LIST_UUID>"
    	}'
    
    
    resource "cloudflare_zero_trust_gateway_policy" "all_net_internalnetwork_implicitdeny" {
      account_id  = var.cloudflare_account_id
      name        = "All-NET-InternalNetwork-ImplicitDeny"
      description = "Implicitly deny all of your internal IP ranges included in a list"
      precedence  = 60
      enabled     = true
      action      = "block"
      filters     = ["l4"]
      traffic     = "net.dst.ip in ${"$"}${cloudflare_zero_trust_list.internal_network_ip_list.id}"
    }

## All-NET-ApplicationAccess-Allow

Only allow network traffic from known and approved devices.

Use the [Device Serial Number selector](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/) with a reusable serial number list. This example blocks access to an application when the serial number is outside the list, including when no serial number is available:

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
SNI Domain | is | `internalapp.com` | And | Block  
Device Serial Number | not in list | _Device serial numbers_ |  |   
  
Create the policy with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create):
    
    
    cf zero-trust gateway rules create \
      --name "All-NET-ApplicationAccess-Allow" \
      --description "Ensure access to the application comes from authorized WARP clients" \
      --precedence 70 \
      --action block \
      --filters l4 \
      --traffic 'any(net.sni.domains[*] == "internalapp.com")' \
      --identity 'not(device.serial_number in $<DEVICE_SERIAL_NUMBERS_LIST_UUID>)'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "All-NET-ApplicationAccess-Allow",
    		"description": "Ensure access to the application comes from authorized WARP clients",
    		"precedence": 70,
    		"enabled": false,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "any(net.sni.domains[*] == \"internalapp.com\")",
    		"identity": "not(device.serial_number in $<DEVICE_SERIAL_NUMBERS_LIST_UUID>)"
    	}'

To get the list UUID, use the [List Gateway lists](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/lists/methods/list/) endpoint.
    
    
    resource "cloudflare_zero_trust_gateway_policy" "all_net_applicationaccess_allow" {
      account_id  = var.cloudflare_account_id
      name        = "All-NET-ApplicationAccess-Allow"
      description = "Ensure access to the application comes from authorized WARP clients"
      precedence  = 70
      enabled     = false
      action      = "block"
      filters     = ["l4"]
      traffic     = "any(net.sni.domains[*] == \"internalapp.com\")"
      identity    = format("not(device.serial_number in $%s)", cloudflare_zero_trust_list.allowed_devices_sn_list.id)
    }

[PreviousCreate your first network policy](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-network-policies/create-policy/)[NextOverview](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-http-policies/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/learning-paths/secure-internet-traffic/build-network-policies/recommended-network-policies.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
