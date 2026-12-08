---
url: https://developers.cloudflare.com/cloudflare-one/tutorials/user-selectable-egress-ips/
title: Use virtual networks to change user egress IPs \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:06.534489+00:00
---

# Use virtual networks to change user egress IPs · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/tutorials/user-selectable-egress-ips/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /[Tutorials](https://developers.cloudflare.com/cloudflare-one/tutorials/)
  4. /Use virtual networks to change user egress IPs



# Use virtual networks to change user egress IPs

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you beginCreate a virtual network for each egress routeAssign each virtual network to each tunnelCreate virtual network egress policiesTest virtual network egress

Note

Only available on Enterprise plans.

This tutorial gives administrators an easy way to allow their users to change their egress IP address between any of your assigned dedicated egress IP addresses. Your users can choose which egress IP to use by switching virtual networks directly from in the Cloudflare One Client.

Changing egress IPs can be useful in quality assurance (QA) and other similar scenarios in which users both use their local egress location and either switch to or simulate other remote locations.

## Before you begin

Make sure you have:

  * [Deployed the Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/) on your users' devices.
  * [Configured tunnels](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/private-net/cloudflared/) to connect your private network to Cloudflare. This tutorial assumes you have: 
    * Created two tunnels [through the dashboard](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/).
    * Routed `10.0.0.0/8` through one tunnel.
    * Routed `192.168.88.0/24` through the other tunnel.
  * Received multiple [dedicated egress IP addresses](https://developers.cloudflare.com/cloudflare-one/traffic-controls/egress-policies/dedicated-egress-ips/).



## Create a virtual network for each egress route

First, create [virtual networks](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/private-net/cloudflared/tunnel-virtual-networks/) corresponding to your dedicated egress IPs.

  1. In the Cloudflare dashboard, go to **Networking** > **Routes**.

[ Go to **Routes** ↗ ](https://dash.cloudflare.com/?to=/:account/magic-networks/routes)
  2. In **Virtual networks** , select **Create virtual network**.

  3. Name your virtual network. We recommend using a name related to the location of the corresponding dedicated egress IP. For example, if your users will egress from the Americas, you can name the virtual network `vnet-AMER`.

  4. Select **Save**.

  5. Repeat Steps 2-4 for each dedicated egress IP you want users to switch between. For example, you can create another virtual network called `vnet-EMEA` for egress from Europe, the Middle East, and Africa.




  1. Create a [virtual network](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/private-net/cloudflared/tunnel-virtual-networks/) corresponding to one of your dedicated egress IPs. We recommend using a name related to the location of the corresponding dedicated egress IP. For example, if your users will egress from the Americas, you can name the virtual network `vnet-AMER`.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Cloudflare One Networks Write`
     * `Cloudflare Tunnel Write`
Create a virtual networkbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/virtual_networks" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"comment": "Virtual network to egress from the Americas",
    		"is_default": false,
    		"name": "vnet-AMER"
    	}'

For more information, refer to [Create a virtual network](https://developers.cloudflare.com/api/resources/zero_trust/subresources/networks/subresources/virtual_networks/methods/create/).

  2. Repeat Step 1 for each dedicated egress IP you want users to switch between. For example, you can create another virtual network called `vnet-EMEA` for egress from Europe, the Middle East, and Africa.




## Assign each virtual network to each tunnel

After creating your virtual networks, route your private network CIDRs over each virtual network. This ensures that users can reach all services on your network regardless of which egress IP they use.

  1. Go to **Networking** > **Routes**.

[ Go to **Routes** ↗ ](https://dash.cloudflare.com/?to=/:account/magic-networks/routes)
  2. Select **Create route** , then choose **Tunnel CIDR**.

  3. Select the tunnel that routes `10.0.0.0/8` and enter `10.0.0.0/8` as the network.

  4. Under **Virtual network** , choose your first virtual network. For example, `vnet-AMER`.

  5. Select **Create route**.

  6. To route `10.0.0.0/8` over another virtual network, repeat Steps 2-5 using a different virtual network (for example, `vnet-EMEA`).

  7. Repeat for each virtual network you created and for each private network tunnel route.




  1. Assign your first virtual network to your private network route. For example, assign `vnet-AMER` to your tunnel that routes `10.0.0.0/8`:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Cloudflare One Networks Write`
     * `Cloudflare Tunnel Write`
Update a tunnel routebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/routes/$ROUTE_ID" \
    	--request PATCH \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"network": "10.0.0.0/8",
    		"tunnel_id": "<TUNNEL_UUID>",
    		"virtual_network_id": "<VNET_AMER_UUID>"
    	}'

For more information, refer to [Update a tunnel route](https://developers.cloudflare.com/api/resources/zero_trust/subresources/networks/subresources/routes/methods/edit/).

  2. Repeat this process for each virtual network you created. For example:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Cloudflare One Networks Write`
     * `Cloudflare Tunnel Write`
Update a tunnel routebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/routes/$ROUTE_ID" \
    	--request PATCH \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"network": "10.0.0.0/8",
    		"tunnel_id": "<TUNNEL_UUID>",
    		"virtual_network_id": "<VNET_EMEA_UUID>"
    	}'

  3. Repeat Steps 1-2 for each private network tunnel route.




Each tunnel connected to your private network should have each of your virtual networks assigned to it. For example, if you have tunnels routing `10.0.0.0/8` and `192.168.88.0/24`, both tunnels should have the `vnet-AMER` and `vnet-EMEA` virtual networks assigned.

Tunnel | CIDR | Virtual network  
---|---|---  
**Tunnel 1** | `10.0.0.0/8` | `vnet-AMER`  
| `10.0.0.0/8` | `vnet-EMEA`  
**Tunnel 2** | `192.168.88.0/24` | `vnet-AMER`  
| `192.168.88.0/24` | `vnet-EMEA`  
  
## Create virtual network egress policies

Next, assign your dedicated egress IPs to each virtual network using Gateway egress policies.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Traffic controls** > **Egress policies**.

  2. Select **Add a policy**.

  3. Name your policy. We recommend including the country or region traffic will egress from.

  4. Add the virtual network with the _Virtual Network_ selector. For example:

Selector | Operator | Value  
---|---|---  
Virtual Network | is | _vnet-AMER_  
  
  5. In **Select an egress IP** , choose **Use dedicated Cloudflare egress IPs**. Choose the dedicated IPv4 and IPv6 addresses you want traffic to egress with.

  6. Select **Create policy**.

  7. Repeat Steps 1-6 to create a separate egress policy for each virtual network you created.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

  1. Add a Gateway egress policy that matches the corresponding virtual network with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create). For example:
         
         cf zero-trust gateway rules create \
           --name "Egress AMER vnet" \
           --description "Egress via North America by connecting to vnet-AMER" \
           --precedence 0 \
           --enabled true \
           --action egress \
           --filters egress \
           --traffic 'net.vnet_id == "<VNET_AMER_UUID>"' \
           --rule-settings-egress-ipv4 <DEDICATED_IPV4_ADDRESS> \
           --rule-settings-egress-ipv4-fallback <SECONDARY_DEDICATED_IPV4_ADDRESS> \
           --rule-settings-egress-ipv6 <DEDICATED_IPV6_ADDRESS>

     * `--traffic`: The _Virtual Network_ selector. Enclose the virtual network ID in double quotes.
     * `--rule-settings-egress-ipv4-fallback`: Required when you set an IPv4 address. Use `0.0.0.0` to fall back to Cloudflare's shared egress IPs.
     * `--enabled true`: Turns on the policy. `cf` creates policies turned off unless you pass this flag.
  2. Repeat step 1 to create an egress policy for each virtual network you created.




  1. Add a Gateway egress policy that matches the corresponding virtual network. For example:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Zero Trust Write`
Create a Zero Trust Gateway rulebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/rules" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"action": "egress",
    		"description": "Egress via North America by connecting to vnet-AMER",
    		"enabled": true,
    		"filters": [
    				"egress"
    		],
    		"name": "Egress AMER vnet",
    		"precedence": 0,
    		"traffic": "net.vnet_id == \"<VNET_AMER_UUID>\"",
    		"rule_settings": {
    				"egress": {
    						"ipv4": "<DEDICATED_IPV4_ADDRESS>",
    						"ipv4_fallback": "<SECONDARY_DEDICATED_IPV6_ADDRESS>",
    						"ipv6": "<DEDICATED_IPV6_ADDRESS>"
    				}
    		}
    	}'

For more information, refer to [Create a Zero Trust Gateway rule](https://developers.cloudflare.com/api/resources/zero_trust/subresources/gateway/subresources/rules/methods/create/).

  2. Repeat Step 1 to create an egress policy for each virtual network you created.




Each policy you create should correspond to a different primary dedicated egress IP.

## Test virtual network egress

Windows, macOS, and Linux

  1. On your user's device, log in to your Zero Trust organization in the Cloudflare One Client.

  2. In a terminal, run the following command to check the default egress IP address.
         
         curl ifconfig.me -4

The command should output your organization's default egress IP.

  3. In the client GUI, use the **VNET** dropdown to switch to a virtual network you created.

Version 2026.1 and earlier

In the Cloudflare One Client, select the gear icon > **Virtual Networks**.

  4. Check the egress IP address by running `curl ifconfig.me -4` again. The command should output the IP address specified in your egress policy.




iOS and Android

  1. On your user's device, log in to your Zero Trust organization in the Cloudflare One Agent app.
  2. In a browser, go to [ifconfig.me ↗︎](https://ifconfig.me/). Your organization's default egress IP should appear in **IP Address**.
  3. In Cloudflare One Agent, go to **Advanced** > **Connection options** > **Virtual networks**. Choose a virtual network you created.
  4. Check the egress IP address by reloading the browser page from Step 1. The IP address specified in your egress policy should appear in **IP Address**.



While your users are connected to a virtual network, their traffic will route via the dedicated egress IP specified. You can repeat these steps to test that each virtual network is egressing from the correct IP.

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/tutorials/user-selectable-egress-ips.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
