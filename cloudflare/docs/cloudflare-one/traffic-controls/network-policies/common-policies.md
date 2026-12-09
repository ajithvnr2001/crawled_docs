---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/
title: Common network policies \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:34.288517+00:00
---

# Common network policies · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)

  4. /[Network policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/)
  5. /Common policies



# Common policies

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBlock unauthorized applicationsCheck user identityTarget company devicesEnforce device postureEnforce session durationAllow only approved traffic 1\. Allow HTTP and HTTPS traffic 2\. Block all other trafficFilter HTTPS traffic when inspecting on all portsRestrict private network access to proxy endpoint users Source IP proxy endpoints Authorization proxy endpointsRestrict access to private networks 1\. Allow company employees 2\. Block everyone elseOverride IP address

The following policies are commonly used to secure network traffic. Network policies are evaluated in order from top to bottom, and the first matching policy applies. Place more specific Allow policies above broader Block policies.

For a baseline set of recommended policies, refer to [Secure your Internet traffic and SaaS apps](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/build-network-policies/recommended-network-policies/).

Refer to the [network policies page](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/) for a comprehensive list of other selectors, operators, and actions.

## Block unauthorized applications

Note

After seven days, view your [Shadow IT SaaS Analytics](https://developers.cloudflare.com/cloudflare-one/insights/analytics/shadow-it-discovery/) and block additional applications based on what your users are accessing.

To minimize the risk of [shadow IT](https://www.cloudflare.com/learning/access-management/what-is-shadow-it/), some organizations choose to limit their users' access to certain web-based tools and applications. For example, the following policy blocks known AI tools:

Selector | Operator | Value | Action  
---|---|---|---  
Application | in | _Artificial Intelligence_ | Block  
  
Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Create the policy with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create). `cf` creates policies turned off unless you pass `--enabled true`:
    
    
    cf zero-trust gateway rules create \
      --name "Block unauthorized applications" \
      --description "Block access to unauthorized AI applications" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'any(app.type.ids[*] in {25})'

In the following API examples, `filters: ["l4"]` indicates that this is a network (Layer 4) policy.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block unauthorized applications",
    		"description": "Block access to unauthorized AI applications",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "any(app.type.ids[*] in {25})",
    		"identity": "",
    		"device_posture": ""
    	}'

## Check user identity

Configure access on a per user or group basis by adding [identity-based conditions](https://developers.cloudflare.com/cloudflare-one/traffic-controls/identity-selectors/) to your policies.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Application | in | _Salesforce_ | And | Block  
User Group Names | in | _Contractors_ |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Check user identity" \
      --description "Block access to Salesforce by temporary employees and contractors" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'any(app.ids[*] in {606})' \
      --identity 'any(identity.groups.name[*] in {"Contractors"})'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Check user identity",
    		"description": "Block access to Salesforce by temporary employees and contractors",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "any(app.ids[*] in {606})",
    		"identity": "any(identity.groups.name[*] in {\"Contractors\"})",
    		"device_posture": ""
    	}'

## Target company devices

Use [device attributes](https://developers.cloudflare.com/cloudflare-one/traffic-controls/device-attributes/) to target an OS, hostname, physical-device ID, or serial number directly. For example, block access to an application when the device serial number is outside your company list:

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

## Enforce device posture

Use [device posture checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/) to require disk encryption, a running process, or an endpoint security provider result. For example, block access to an application unless the device passes a disk encryption check:

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
SNI Domain | is | `internalapp.com` | And | Block  
Passed Device Posture Checks | not in | _Disk encryption_ |  |   
  
You can combine posture checks with device attribute conditions in the same policy.

## Enforce session duration

To require users to re-authenticate after a certain amount of time has elapsed, configure [Cloudflare One Client sessions](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/client-sessions/).

## Allow only approved traffic

Restrict user access to only the specific sites or applications configured in your [HTTP policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/). This pattern uses two policies: an Allow policy to permit HTTP/HTTPS traffic, followed by a Block policy to deny everything else. Place the Allow policy above the Block policy so that matching traffic is allowed before the catch-all block applies.

### 1\. Allow HTTP and HTTPS traffic

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Detected Protocol | is | _TLS_ | And | Allow  
Destination Port | in | `80`, `443` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Allow HTTP and HTTPS traffic" \
      --description "Restrict traffic to HTTP and HTTPS traffic" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'net.detected_protocol == "tls" and net.dst.port in {80 443}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Allow HTTP and HTTPS traffic",
    		"description": "Restrict traffic to HTTP and HTTPS traffic",
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.detected_protocol == \"tls\" and net.dst.port in {80 443}",
    		"identity": "",
    		"device_posture": ""
    	}'

### 2\. Block all other traffic

Selector | Operator | Value | Action  
---|---|---|---  
Protocol | in | _TCP_ , _UDP_ | Block  
      
    
    cf zero-trust gateway rules create \
      --name "Block all other traffic" \
      --description "Block all other traffic that is not HTTP or HTTPS" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'net.protocol in {"tcp" "udp"}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block all other traffic",
    		"description": "Block all other traffic that is not HTTP or HTTPS",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.protocol in {\"tcp\" \"udp\"}",
    		"identity": "",
    		"device_posture": ""
    	}'

## Filter HTTPS traffic when inspecting on all ports

If your organization blocks traffic by default with a Network policy and you want to [inspect HTTP traffic on all ports](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/#inspect-on-all-ports), you need to explicitly allow HTTP and TLS traffic to filter it.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Detected Protocol | is | _TLS_ | Or | Allow  
Detected Protocol | is | _HTTP_ |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Allow on inspect all ports" \
      --description "Filter HTTPS traffic when using inspect all ports" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'net.detected_protocol == "tls" or net.detected_protocol == "http"'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Allow on inspect all ports",
    		"description": "Filter HTTPS traffic when using inspect all ports",
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.detected_protocol == \"tls\" or net.detected_protocol == \"http\"",
    		"identity": "",
    		"device_posture": ""
    	}'

## Restrict private network access to proxy endpoint users

When using proxy endpoints, by default all devices added to the proxy endpoint can access your internal applications and services connected through [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/). To restrict access and add an additional layer of security, create the following policies.

### Source IP proxy endpoints

When using [source IP proxy endpoints](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy-endpoints/#source-ip-endpoint), restrict access to only users connecting through the proxy endpoint from specific source IPs.

#### 1\. Allow proxy endpoint traffic from specific source IPs

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Proxy Endpoint | in | _Proxy Endpoint_ | And | Allow  
Source IP | in | `203.0.113.0/24` | And |   
Destination IP | in | `10.0.0.0/8` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Allow proxy endpoint traffic from specific source IPs" \
      --description "Allow traffic from proxy endpoint users with specific source IPs to reach private network" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'proxy.endpoint in {"<SUBDOMAIN>.proxy.cloudflare-gateway.com"} and net.src.ip in {203.0.113.0/24} and net.dst.ip in {10.0.0.0/8}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Allow proxy endpoint traffic from specific source IPs",
    		"description": "Allow traffic from proxy endpoint users with specific source IPs to reach private network",
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "proxy.endpoint in {\"<SUBDOMAIN>.proxy.cloudflare-gateway.com\"} and net.src.ip in {203.0.113.0/24} and net.dst.ip in {10.0.0.0/8}",
    		"identity": "",
    		"device_posture": ""
    	}'

Replace `<SUBDOMAIN>` with the subdomain of your proxy endpoint.

#### 2\. Block all other proxy endpoint traffic to private network

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Proxy Endpoint | in | _Proxy Endpoint_ | And | Block  
Destination IP | in | `10.0.0.0/8` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Block all other proxy endpoint traffic" \
      --description "Block any other proxy endpoint traffic from accessing the private network" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'proxy.endpoint in {"<SUBDOMAIN>.proxy.cloudflare-gateway.com"} and net.dst.ip in {10.0.0.0/8}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block all other proxy endpoint traffic",
    		"description": "Block any other proxy endpoint traffic from accessing the private network",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "proxy.endpoint in {\"<SUBDOMAIN>.proxy.cloudflare-gateway.com\"} and net.dst.ip in {10.0.0.0/8}",
    		"identity": "",
    		"device_posture": ""
    	}'

Replace `<SUBDOMAIN>` with the subdomain of your proxy endpoint.

### Authorization proxy endpoints

When using [authorization proxy endpoints](https://developers.cloudflare.com/cloudflare-one/traffic-controls/proxy-endpoints/#authorization-endpoint), add an additional layer of security by restricting access to only users connecting from specific source IPs. This prevents unauthorized access even if user credentials are compromised.

#### 1\. Allow proxy endpoint traffic from specific source IPs

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Proxy Endpoint | in | _Proxy Endpoint_ | And | Allow  
Source IP | in | `203.0.113.0/24` | And |   
Destination IP | in | `10.0.0.0/8` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Allow authorized proxy endpoint traffic from specific source IPs" \
      --description "Allow traffic from authorization proxy endpoint users with specific source IPs to reach private network" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'proxy.endpoint in {"<SUBDOMAIN>.proxy.cloudflare-gateway.com"} and net.src.ip in {203.0.113.0/24} and net.dst.ip in {10.0.0.0/8}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Allow authorized proxy endpoint traffic from specific source IPs",
    		"description": "Allow traffic from authorization proxy endpoint users with specific source IPs to reach private network",
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "proxy.endpoint in {\"<SUBDOMAIN>.proxy.cloudflare-gateway.com\"} and net.src.ip in {203.0.113.0/24} and net.dst.ip in {10.0.0.0/8}",
    		"identity": "",
    		"device_posture": ""
    	}'

Replace `<SUBDOMAIN>` with the subdomain of your proxy endpoint.

#### 2\. Block all other proxy endpoint traffic to private network

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Proxy Endpoint | in | _Proxy Endpoint_ | And | Block  
Destination IP | in | `10.0.0.0/8` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Block all other authorized proxy endpoint traffic" \
      --description "Block any other authorization proxy endpoint traffic from accessing the private network" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'proxy.endpoint in {"<SUBDOMAIN>.proxy.cloudflare-gateway.com"} and net.dst.ip in {10.0.0.0/8}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block all other authorized proxy endpoint traffic",
    		"description": "Block any other authorization proxy endpoint traffic from accessing the private network",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "proxy.endpoint in {\"<SUBDOMAIN>.proxy.cloudflare-gateway.com\"} and net.dst.ip in {10.0.0.0/8}",
    		"identity": "",
    		"device_posture": ""
    	}'

Replace `<SUBDOMAIN>` with the subdomain of your proxy endpoint.

## Restrict access to private networks

Restrict access to resources which you have connected through [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/).

The following example consists of two policies: the first allows specific users to reach your application, and the second blocks all other traffic.

### 1\. Allow company employees

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in | `10.0.0.0/8` | And | Allow  
User Email | matches regex | `.*@example.com` |  |   
      
    
    cf zero-trust gateway rules create \
      --name "Allow company employees" \
      --description "Allow any users with an organization email to reach the application" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'net.dst.ip in {10.0.0.0/8}' \
      --identity 'identity.email matches ".*@example.com"'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Allow company employees",
    		"description": "Allow any users with an organization email to reach the application",
    		"enabled": true,
    		"action": "allow",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in {10.0.0.0/8}",
    		"identity": "identity.email matches \".*@example.com\"",
    		"device_posture": ""
    	}'

### 2\. Block everyone else

Selector | Operator | Value | Action  
---|---|---|---  
Destination IP | in | `10.0.0.0/8` | Block  
      
    
    cf zero-trust gateway rules create \
      --name "Block everyone else" \
      --description "Block any other users from accessing the application" \
      --enabled true \
      --action block \
      --filters l4 \
      --traffic 'net.dst.ip in {10.0.0.0/8}'

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Block everyone else",
    		"description": "Block any other users from accessing the application",
    		"enabled": true,
    		"action": "block",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in {10.0.0.0/8}",
    		"identity": "",
    		"device_posture": ""
    	}'

## Override IP address

Override traffic directed toward a specific IP address with a different IP address.

Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in | `203.0.113.17` | And | Network Override  
Destination Port | is | `80` |  |   
  
Override IP | Override Port  
---|---  
`1.1.1.1` | `80`  
      
    
    cf zero-trust gateway rules create \
      --name "Override example.com with 1.1.1.1" \
      --description "Override a site's IP address with another IP" \
      --enabled true \
      --action l4_override \
      --filters l4 \
      --traffic 'net.dst.ip in {203.0.113.17} and net.dst.port == 80' \
      --rule-settings-l4override-ip 1.1.1.1 \
      --rule-settings-l4override-port 80

`--rule-settings-l4override-ip` and `--rule-settings-l4override-port` set the **Override IP** and **Override Port**.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zero Trust Write`

Create a Zero Trust Gateway rulebash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"name": "Override example.com with 1.1.1.1",
    		"description": "Override a site'\''s IP address with another IP",
    		"enabled": true,
    		"action": "l4_override",
    		"filters": [
    				"l4"
    		],
    		"traffic": "net.dst.ip in {203.0.113.17} and net.dst.port == 80",
    		"identity": "",
    		"device_posture": "",
    		"rule_settings": {
    				"l4override": {
    						"ip": "1.1.1.1",
    						"port": 80
    				},
    				"override_host": "",
    				"override_ips": null
    		}
    	}'

[PreviousOverview](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/)[NextProtocol detection](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/network-policies/common-policies.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
