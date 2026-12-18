---
url: https://developers.cloudflare.com/tunnel/configuration/
title: Configuration \u00b7 Cloudflare Docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:58.922228+00:00
---

# Configuration · Cloudflare Docs

> Source: https://developers.cloudflare.com/tunnel/configuration/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)
  3. /Configuration



# Configuration

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewReplicas and high availability Deploy a replicaPost-quantum authentication (beta)Firewall rules Required portsRun parametersOrigin parametersPermissions

This page covers the most common configuration options for `cloudflared` tunnels, including high availability, firewall rules, and runtime parameters.

## Replicas and high availability

When you run a tunnel, `cloudflared` establishes four outbound-only, [post-quantum encrypted](https://developers.cloudflare.com/ssl/post-quantum-cryptography/) connections to at least two distinct Cloudflare data centers. If any connection, server, or data center goes offline, your resources remain available.

A replica is an additional `cloudflared` instance that points to the same tunnel. Each replica creates four new connections, providing additional ingress points to your origin. You can run up to 25 replicas (100 connections) per tunnel. Traffic routes to the geographically closest replica. To see which replica received a specific session, refer to [Network session logs](https://developers.cloudflare.com/tunnel/observability/#network-session-logs).

Cloudflare network

Forwards each request to the geographically closest replica

4 outbound connections per replica

Your network

  * cloudflared

Replica 1 on `host-a`

tunnel-01
  * cloudflared

Replica 2 on `host-b`

tunnel-01



Application

### Deploy a replica

To deploy a replica for a remotely-managed tunnel:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Networking** > **Tunnels**.

[ Go to **Tunnels** ↗ ](https://dash.cloudflare.com/?to=/:account/tunnels)
  2. Select your tunnel.

  3. Select **Add a replica**.

  4. Select the operating system of the host where you want to deploy a replica.

  5. Copy the installation command and run it on the host.




To deploy a replica for a remotely-managed or [locally-managed tunnel](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/):

  1. Get the tunnel token:
         
         cf tunnels token get <TUNNEL_ID> | jq -r '.'

  2. On the additional host, run the tunnel with the token:
         
         cf tunnels run --token <TUNNEL_TOKEN>

If `cf` is signed in on that host with access to read tunnel tokens, you can run `cf tunnels run <TUNNEL_ID or NAME>` instead.

For a locally-managed tunnel, the host also needs the same [configuration file](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/), which defines the tunnel's ingress rules.




To confirm that the replica connected, run `cf tunnels connections list --tunnel-id <TUNNEL_ID>`. Each replica appears as a separate connector.

To deploy a replica for a [locally-managed tunnel](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/), run `cloudflared tunnel run <NAME>` on an additional host using the same [tunnel credentials](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/tunnel-permissions/).

Note

For intelligent traffic steering, failover logic, or health alerts, use [Cloudflare Load Balancing](https://developers.cloudflare.com/tunnel/concepts/routing/#load-balancing) instead of replicas.

## Post-quantum authentication (beta)

All Cloudflare Tunnel connections use TLS 1.3 with [X25519MLKEM768 key agreement](https://developers.cloudflare.com/ssl/post-quantum-cryptography/#hybrid-key-agreement) by default. This hybrid key agreement protects tunnel traffic against [harvest-now, decrypt-later attacks ↗︎](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later). By default, `cloudflared` prefers X25519MLKEM768 and falls back to classical encryption if a connection issue occurs.

Starting with [`cloudflared` version 2026.12.2 ↗︎](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.2), you can also authenticate Cloudflare tunnel endpoints with [ML-DSA-44 certificates ↗︎](https://csrc.nist.gov/pubs/fips/204/final). To opt in to the beta:

  1. [Update](https://developers.cloudflare.com/tunnel/guides/update-cloudflared/) every `cloudflared` replica to version 2026.12.2 or later.

  2. Allow outbound HTTPS connections to `api.cftunnel.com` on port `443`, as described in Firewall rules.

  3. Start each replica with the `--pq` flag:
         
         cloudflared tunnel run --pq --token <TUNNEL_TOKEN>




[`--pq`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#post-quantum) is an alias for [`--post-quantum`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#post-quantum). You can also set `TUNNEL_POST_QUANTUM=true`. When this setting is active, `cloudflared` authenticates the Cloudflare tunnel endpoint using a certificate signed by Cloudflare's private [ML-DSA-44 ↗︎](https://csrc.nist.gov/pubs/fips/204/final) certificate authority. It also requires post-quantum key agreement and does not permit classical key-exchange fallback.

WebPKI dependency

Post-quantum authentication protects the tunnel connection after `cloudflared` establishes trust. Downloading `cloudflared` and retrieving the [ML-DSA ↗︎](https://csrc.nist.gov/pubs/fips/204/final) trust anchor at startup still use certificates from the [public WebPKI ↗︎](https://blog.cloudflare.com/pq-ca-with-mtcs/). These bootstrap steps are not yet post-quantum authenticated because browsers and operating systems do not yet trust [Merkle Tree Certificates ↗︎](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/).

## Firewall rules

`cloudflared` connects outbound to Cloudflare on port `7844`. Your firewall must allow egress to the following destinations. Block all ingress traffic for a positive security model — only the services in your tunnel configuration will be exposed.

### Required ports

#### `region1.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocols  
---|---|---|---  
`198.41.192.167` `198.41.192.67` `198.41.192.57` `198.41.192.107` `198.41.192.27` `198.41.192.7` `198.41.192.227` `198.41.192.47` `198.41.192.37` `198.41.192.77` | `2606:4700:a0::1` `2606:4700:a0::2` `2606:4700:a0::3` `2606:4700:a0::4` `2606:4700:a0::5` `2606:4700:a0::6` `2606:4700:a0::7` `2606:4700:a0::8` `2606:4700:a0::9` `2606:4700:a0::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
#### `region2.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocols  
---|---|---|---  
`198.41.200.13` `198.41.200.193` `198.41.200.33` `198.41.200.233` `198.41.200.53` `198.41.200.63` `198.41.200.113` `198.41.200.73` `198.41.200.43` `198.41.200.23` | `2606:4700:a8::1` `2606:4700:a8::2` `2606:4700:a8::3` `2606:4700:a8::4` `2606:4700:a8::5` `2606:4700:a8::6` `2606:4700:a8::7` `2606:4700:a8::8` `2606:4700:a8::9` `2606:4700:a8::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
US region IPs

When using the `--region us` flag, ensure your firewall allows outbound connections to these US-region destinations on port `7844` (TCP/UDP).

#### `us-region1.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocol  
---|---|---|---  
`198.41.218.1` `198.41.218.2` `198.41.218.3` `198.41.218.4` `198.41.218.5` `198.41.218.6` `198.41.218.7` `198.41.218.8` `198.41.218.9` `198.41.218.10` | `2606:4700:a1::1` `2606:4700:a1::2` `2606:4700:a1::3` `2606:4700:a1::4` `2606:4700:a1::5` `2606:4700:a1::6` `2606:4700:a1::7` `2606:4700:a1::8` `2606:4700:a1::9` `2606:4700:a1::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
#### `us-region2.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocol  
---|---|---|---  
`198.41.219.1` `198.41.219.2` `198.41.219.3` `198.41.219.4` `198.41.219.5` `198.41.219.6` `198.41.219.7` `198.41.219.8` `198.41.219.9` `198.41.219.10` | `2606:4700:a9::1` `2606:4700:a9::2` `2606:4700:a9::3` `2606:4700:a9::4` `2606:4700:a9::5` `2606:4700:a9::6` `2606:4700:a9::7` `2606:4700:a9::8` `2606:4700:a9::9` `2606:4700:a9::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
FedRAMP High IPs

When deploying `cloudflared` in a [FedRAMP High ↗︎](https://www.cloudflare.com/cloudflare-for-government/) environment, `cloudflared` automatically routes to FedRAMP data centers based on the [tunnel token](https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/). Ensure your firewall allows outbound connections to these FedRAMP-specific destinations on port `7844` (TCP/UDP).

#### `fed-region1.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocols  
---|---|---|---  
`162.159.234.1` `162.159.234.2` `162.159.234.3` `162.159.234.4` `162.159.234.5` `162.159.234.6` `162.159.234.7` `162.159.234.8` `162.159.234.9` `162.159.234.10` | `2a06:98c1:4d::1` `2a06:98c1:4d::2` `2a06:98c1:4d::3` `2a06:98c1:4d::4` `2a06:98c1:4d::5` `2a06:98c1:4d::6` `2a06:98c1:4d::7` `2a06:98c1:4d::8` `2a06:98c1:4d::9` `2a06:98c1:4d::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
#### `fed-region2.v2.argotunnel.com`

IPv4 | IPv6 | Port | Protocols  
---|---|---|---  
`172.64.234.1` `172.64.234.2` `172.64.234.3` `172.64.234.4` `172.64.234.5` `172.64.234.6` `172.64.234.7` `172.64.234.8` `172.64.234.9` `172.64.234.10` | `2606:4700:f6::1` `2606:4700:f6::2` `2606:4700:f6::3` `2606:4700:f6::4` `2606:4700:f6::5` `2606:4700:f6::6` `2606:4700:f6::7` `2606:4700:f6::8` `2606:4700:f6::9` `2606:4700:f6::10` | 7844 | TCP/UDP (`http2`/`quic`)  
  
SNI-enforcing firewalls

If your firewall enforces Server Name Indication (SNI), also allow these hostnames on port `7844`:

Hostname | Port | Protocols  
---|---|---  
`_v2-origintunneld._tcp.argotunnel.com` | 7844 | TCP (`http2`)  
`cftunnel.com` | 7844 | TCP/UDP (`http2`/`quic`)  
`h2.cftunnel.com` | 7844 | TCP (`http2`)  
`quic.cftunnel.com` | 7844 | UDP (`quic`)  
  
Optional port 443 destinations

Opening port `443` enables optional features like software auto-updates and Access JWT validation. `cloudflared` runs correctly without these connections, except `api.cftunnel.com`, which is required when `--pq` is active.

Destination | Purpose  
---|---  
`api.cftunnel.com` | Tunnel bootstrap and ML-DSA trust anchor retrieval  
`api.cloudflare.com` | Software update checks  
`update.argotunnel.com` | Software update checks  
`github.com` | Download latest release  
`<team-name>.cloudflareaccess.com` | Access JWT validation (if Access enabled)  
`pqtunnels.cloudflareresearch.com` | Post-quantum error reporting  
`cfd-features.argotunnel.com` (DNS TXT) | UDP datagram version negotiation  
  
To verify your firewall allows tunnel traffic, refer to [Connection errors](https://developers.cloudflare.com/tunnel/troubleshooting/#connection-errors).

## Run parameters

These flags apply to the `cloudflared tunnel run` command. They control how the tunnel runs on your operating system.

The most commonly used parameters:

Parameter | Default | Description  
---|---|---  
[`--loglevel`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#loglevel) | `info` | Log verbosity: `debug`, `info`, `warn`, `error`, `fatal`  
[`--logfile`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#logfile) | stdout | Path to write log output  
[`--metrics`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#metrics) | `127.0.0.1:20241`–`20245` | Prometheus metrics endpoint address (first available port in range)  
[`--protocol`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#protocol) | `auto` | Connection protocol: `auto`, `quic`, `http2`  
[`--region`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#region) | global | Route through US-only data centers with `us`  
[`--token`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#token) | — | Tunnel token (remotely-managed tunnels)  
  
The following example shows how to manually run a tunnel with configuration flags:
    
    
    cloudflared tunnel --loglevel info --logfile /var/log/cloudflared/cloudflared.log run --token <TOKEN VALUE>

For the complete list of run parameters and instructions on how to add them to a tunnel service, refer to [Run parameters](https://developers.cloudflare.com/tunnel/reference/run-parameters/).

## Origin parameters

Origin configuration parameters control how `cloudflared` proxies traffic to your origin server.

The most commonly used parameters:

Parameter | Default | Description  
---|---|---  
[`originServerName`](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#originservername) | `""` | Hostname expected from origin certificate  
[`noTLSVerify`](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#notlsverify) | `false` | Disable TLS certificate verification  
[`httpHostHeader`](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#httphostheader) | `""` | Override HTTP Host header  
[`connectTimeout`](https://developers.cloudflare.com/tunnel/reference/origin-parameters/#connecttimeout) | `30s` | TCP connection timeout to origin  
  
For the complete list of origin parameters and setup instructions, refer to [Origin parameters](https://developers.cloudflare.com/tunnel/reference/origin-parameters/).

## Permissions

You can scope Cloudflare member permissions to individual [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) instances instead of granting account-wide access. This lets you delegate management of specific Tunnels — for example, letting an application team manage one Tunnel without exposing the rest of your account.

Refer to [Granular permissions](https://developers.cloudflare.com/tunnel/guides/granular-permissions/).

[PreviousTutorials](https://developers.cloudflare.com/tunnel/tutorials/)[NextRun parameters](https://developers.cloudflare.com/tunnel/reference/run-parameters/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/tunnel/configuration/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
