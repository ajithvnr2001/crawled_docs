---
url: https://developers.cloudflare.com/cloudflare-one/tutorials/mysql-network-policy/
title: Access and secure a MySQL database using Cloudflare Tunnel and network policies \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:06.921005+00:00
---

# Access and secure a MySQL database using Cloudflare Tunnel and network policies · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/tutorials/mysql-network-policy/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /[Tutorials](https://developers.cloudflare.com/cloudflare-one/tutorials/)
  4. /Access and secure a MySQL database using Cloudflare Tunnel and network policies



# Access and secure a MySQL database using Cloudflare Tunnel and network policies

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBefore you beginCreate a Cloudflare TunnelAdd private network routesCreate a Gateway network policy(Optional) Create a Gateway resolver policy

Using Cloudflare Tunnel's private networks, users can connect to arbitrary non-browser based TCP/UDP applications, like databases. You can set up network policies that implement zero trust controls to define who and what can access those applications using the Cloudflare One Client.

By the end of this tutorial, users that pass network policies will be able to access a remote MySQL database available through a Cloudflare Tunnel on TCP port 3306.

## Before you begin

Make sure you have:

  * A MySQL database listening for remote connections and configured with users that can connect remotely
  * (Optional)[Resolver policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-policies/) enabled on your account



## Create a Cloudflare Tunnel

Install `cloudflared` on a server in your private network. This server should have connectivity to the MySQL database.

  1. Log in to the Cloudflare dashboard and go to **Networking** > **Tunnels**.

[ Go to **Tunnels** ↗ ](https://dash.cloudflare.com/?to=/:account/tunnels)
  2. Select **Create a tunnel**.

  3. Enter a name for your tunnel. We suggest choosing a name that reflects the type of resources you want to connect through this tunnel (for example, `enterprise-VPC-01`).

  4. Select **Create Tunnel**.

  5. Choose your operating system, then copy the installation command and run it in a terminal on your origin server.

  6. Wait for the tunnel to connect. Once the connection is established, select **Continue**.




## Add private network routes

  1. In the Cloudflare dashboard, go to **Networking** > **Routes**.

[ Go to **Routes** ↗ ](https://dash.cloudflare.com/?to=/:account/magic-networks/routes)
  2. Select **Create route** > **Tunnel CIDR**. Select the tunnel you just created, enter the private IP/CIDR of your MySQL server (for example, `10.128.0.175/32`), and select **Create route**.

  3. (Optional) Repeat to create a second route for the private IP/CIDR of your internal DNS server.




The application and (optional) DNS server are now connected to Cloudflare.

## Create a Gateway network policy

  1. Go to **Traffic controls** > **Firewall policies** > **Network**.
  2. Add a [network policy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/) that targets the private IP address and the port of the MySQL database (port 3306 by default). The following example allows access to the database to the users that enrolled into the Cloudflare One Client using an `@example.com` email address. The network policies can also take into consideration [device posture checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/).



Selector | Operator | Value | Logic | Action  
---|---|---|---|---  
Destination IP | in | `10.128.0.175` | And | Allow  
Destination Port | in | `3306` | And |   
User Email | matches regex | `.*example.com` |  |   
  
Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Add a [network policy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/) that targets the private IP address and the port of the MySQL database with [`cf zero-trust gateway rules create`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-rules-create). The following example allows access to the database to the users that enrolled into the Cloudflare One Client using an `@example.com` email address:
    
    
    cf zero-trust gateway rules create \
      --name "Allow MySQL for example.com users" \
      --enabled true \
      --action allow \
      --filters l4 \
      --traffic 'net.dst.ip in {10.128.0.175} and net.dst.port in {3306}' \
      --identity 'identity.email matches ".*example.com"'

`cf` creates policies turned off unless you pass `--enabled true`. To add [device posture checks](https://developers.cloudflare.com/cloudflare-one/reusable-components/posture-checks/), pass a `--device-posture` expression.

In addition to the Allow rule above, Cloudflare recommends adding a [catch-all block policy](https://developers.cloudflare.com/learning-paths/replace-vpn/build-policies/) to the bottom of your network policy list to enforce a default-deny model.

Allowed Cloudflare One Client users can now connect to the MySQL server at `10.128.0.175` using the MySQL client of their choice.

## (Optional) Create a Gateway resolver policy

To allow users to access the MySQL database using an internal hostname instead of the private IP address, configure a Gateway resolver policy.

  1. Go to **Traffic controls** > **Resolver policies**.

  2. Select **Add a policy**.

  3. Create an expression to match against the private [domain](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-policies/#domain) or [hostname](https://developers.cloudflare.com/cloudflare-one/traffic-controls/resolver-policies/#host) of the application, like in the following example:

Selector | Operator | Value  
---|---|---  
Domain | in | `internalrecord.com`  
  
  4. In **Select DNS resolver** , select _Configure custom DNS resolvers_.

  5. Enter the private IP address of your DNS server.

  6. In the dropdown menu, select _`<IP-address> - Private`_.

  7. (Optional) Enter a custom port.

  8. Select **Create policy**.




Create a resolver policy that sends queries for the private domain to your DNS server:
    
    
    cf zero-trust gateway rules create \
      --name "Resolve internalrecord.com" \
      --enabled true \
      --action resolve \
      --filters dns_resolver \
      --traffic 'any(dns.domains[*] in {"internalrecord.com"})' \
      --rule-settings-dns-resolvers-ipv4 '[{"ip": "<DNS_SERVER_PRIVATE_IP>", "route_through_private_network": true}]'

`"route_through_private_network": true` is the _`<IP-address> - Private`_ option. To use a custom port, add `"port": <PORT>` to the resolver.

If your internal DNS server has an `A` record for the MySQL database, users can connect to the server using this record. For example, assuming a BIND server that includes the entry:

`mysql IN A 10.128.0.175`

Allowed Cloudflare One Client users can connect to the MySQL database at `mysql.internalrecord.com` using the MySQL client of their choice.

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/tutorials/mysql-network-policy.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
