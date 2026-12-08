---
url: https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/
title: Protocol detection \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:08.200735+00:00
---

# Protocol detection · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/protocol-detection/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Traffic controls](https://developers.cloudflare.com/cloudflare-one/traffic-controls/)

  4. /[Network policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/)
  5. /Protocol detection



# Protocol detection

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewTurn on protocol detection Inspect on all portsSupported protocolsExample network policy

Gateway supports the detection, logging, and filtering of network protocols using packet attributes.

Protocol detection only applies to devices connected to Cloudflare One via the Cloudflare One Client in [Traffic and DNS mode](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/modes/#traffic-and-dns-mode-default) mode.

## Turn on protocol detection

To turn on protocol detection:

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Traffic controls** > **Traffic settings** > **Proxy and inspection settings**.
  2. Turn on **Allow protocol detection**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Write** permission.

Turn on protocol detection with [`cf zero-trust gateway configurations edit`](https://developers.cloudflare.com/cloudflare-one/traffic-controls/cli-commands/#cf-zero-trust-gateway-configurations-edit):
    
    
    cf zero-trust gateway configurations edit --settings-protocol-detection-enabled true

You can now use _Detected Protocol_ as a selector in a [Network policy](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/#detected-protocol).

### Inspect on all ports

By default, Gateway will only inspect HTTP traffic through port `80`. Additionally, if you [turn on TLS decryption](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tls-decryption/#turn-on-tls-decryption), Gateway will inspect HTTPS traffic through port `443`.

To detect and inspect HTTP and HTTPS traffic on ports in addition to `80` and `443`, under **Manage HTTP inspection by port** , choose _Inspect on all ports_.

#### Important considerations

**TLS interception on all ports** : When you turn on this setting, Gateway will attempt to intercept TLS traffic on every port, not just port `443`. This means all applications using TLS on non-standard ports will have their traffic intercepted by the Gateway proxy. If you only want to turn on SNI detection for Network policy filtering without full TLS interception, you will need to create [Do Not Inspect policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/tls-decryption/#do-not-inspect) for the specific applications or domains that use TLS on non-standard ports.

Non-HTTP protocols inside TLS bypass network policy filtering

Once a Network policy allows a TLS connection at Layer 4, Gateway decrypts the TLS traffic. However, Gateway cannot filter non-HTTP protocols inside the TLS connection. All non-HTTPS traffic inside TLS (such as SSH over TLS, database protocols, or custom protocols) is allowed by default with no further filtering applied. If your organization uses a default-block Network policy, Gateway will still allow all non-HTTPS TLS traffic through.

To use HTTP policies to filter all HTTPS traffic on all ports when using a default Block Network policy, [create a Network policy to explicitly allow HTTP and TLS traffic](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/#filter-https-traffic-when-inspecting-on-all-ports).

## Supported protocols

Gateway supports detection and filtering of the following protocols:

Protocol | Notes  
---|---  
HTTP | Hypertext Transfer Protocol (HTTP/1.1).  
HTTP2 | Hypertext Transfer Protocol Version 2.  
SSH | Secure Shell Protocol — remote login and command execution.  
TLS | Transport Layer Security. Gateway detects TLS versions 1.1 through 1.3 with the _TLS_ value.  
DCERPC | Distributed Computing Environment / Remote Procedure Call.  
MQTT | Message Queuing Telemetry Transport — lightweight IoT messaging protocol.  
TPKT | TPKT commonly initiates RDP sessions, so you can use it to identify and filter RDP traffic.  
IMAP | Internet Message Access Protocol — email retrieval.  
POP3 | Post Office Protocol v3 — email retrieval.  
SMTP | Simple Mail Transfer Protocol — email sending.  
MYSQL | MySQL database wire protocol.  
RSYNC-DAEMON | rsync daemon protocol.  
LDAP | Lightweight Directory Access Protocol.  
NTP | Network Time Protocol.  
  
## Example network policy

You can create network policies that filter traffic based on protocol detections rather than common ports. For example, you can block all SSH traffic on your network without blocking port 22 or any other non-default ports:

Selector | Operator | Value | Action  
---|---|---|---  
Detected Protocol | in | _SSH_ | Block  
  
[PreviousCommon policies](https://developers.cloudflare.com/cloudflare-one/traffic-controls/network-policies/common-policies/)[NextOverview](https://developers.cloudflare.com/cloudflare-one/traffic-controls/http-policies/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/traffic-controls/network-policies/protocol-detection.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
