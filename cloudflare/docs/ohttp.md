---
url: https://developers.cloudflare.com/ohttp/
title: Cloudflare Oblivious HTTP Suite \u00b7 Cloudflare Oblivious HTTP Suite docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.167861+00:00
---

# Cloudflare Oblivious HTTP Suite · Cloudflare Oblivious HTTP Suite docs

> Source: https://developers.cloudflare.com/ohttp/

  1. [Home](https://developers.cloudflare.com/)
  2. /Cloudflare Oblivious HTTP Suite



# Cloudflare Oblivious HTTP Suite

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Implements the [Oblivious HTTP IETF standard ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html) to improve client privacy. Supports both regular and [chunked OHTTP ↗︎](https://datatracker.ietf.org/doc/draft-ietf-ohai-chunked-ohttp/).

Oblivious HTTP is an [IETF standard ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html) that hides a client’s IP address when interacting with an application backend. OHTTP requests are encrypted using Hybrid Public Key Encryption (HPKE) at the client, then travel through two independently-operated hops: a relay and a gateway. An OHTTP relay blindly forwards encrypted requests in order to hide client identifiers from app servers. An OHTTP gateway decapsulates encrypted requests and encapsulates responses such that app servers can handle OHTTP requests as if they were plain HTTP.

OHTTP has a “double-blind” privacy model: the relay sees only client identifiers, and the gateway and app server see only request contents. No party sees both. To preserve this privacy boundary, the relay and gateway must be independently operated.

Cloudflare offers two options for developers looking to build OHTTP into their applications: [Cloudflare OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/) (formerly Privacy Gateway) and [Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/). You must choose either the [OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/) _or_ the [OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/) for a given request flow, never both: our Gateway will reject requests forwarded from a Cloudflare-operated relay, including subrequests from Workers and [O2O-enabled](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/saas-customers/how-it-works/) domains.

* * *

## Availability

[OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/) is currently in closed-beta.  
[OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/) is available as an add-on to all paid CDN plans (Pro, Business, and Enterprise).

* * *

## Privacy model

OHTTP is designed to provide a “double-blind” privacy model:

Information | Relay | Gateway & app servers  
---|---|---  
Client IP address | Yes | No  
Destination server | Yes | Yes  
Request content | Encrypted | Yes  
  
The Relay sees who the user is but not request contents. The Gateway sees request contents but not who is making the request.

* * *

## Choose the Relay or Gateway

You have two options for an OHTTP setup.

  * Third-party relay + [Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)
  * [Cloudflare OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/) \+ third-party gateway and application backend



The right choice will depend on your privacy requirements and architecture. Here are a few things to consider.

**Are your app servers on Cloudflare – for example, behind our CDN or built on Workers?** If so, you should use our Gateway to preserve OHTTP’s privacy boundary.

**Are you receiving OHTTP from a third-party client and relay?** If so, the Gateway is likely the better choice.

**Do you want to use a third party gateway or run your own?** If so, the Relay is likely the better choice.

* * *

## [Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

[Cloudflare OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/get-started/)

Enable a turnkey [OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/) for your application.

Get started

* * *

## [Cloudflare OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/)

[Cloudflare OHTTP Relay](https://developers.cloudflare.com/ohttp/relay/get-started/)

Send OHTTP requests through an IP-blinding relay.

Get started

* * *

## Related products

[Privacy Proxy](https://developers.cloudflare.com/privacy-proxy/)

A MASQUE-based forward proxy that protects user privacy while preserving geolocation accuracy.

  


[Get started](https://developers.cloudflare.com/privacy-proxy/)

[WARP Client](https://developers.cloudflare.com/warp-client/)

Cloudflare’s consumer VPN application that uses a similar privacy-preserving forward proxy.

[NextOverview](https://developers.cloudflare.com/ohttp/gateway/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ohttp/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
