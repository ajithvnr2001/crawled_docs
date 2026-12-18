---
url: https://developers.cloudflare.com/changelog/post/2026-12-17-pq-mldsa-certificates/
title: Post-quantum ML-DSA-44 certificates available in Cloudflare Tunnel beta \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.526321+00:00
---

# Post-quantum ML-DSA-44 certificates available in Cloudflare Tunnel beta · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-17-pq-mldsa-certificates/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## Post-quantum ML-DSA-44 certificates available in Cloudflare Tunnel beta

[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/)[Cloudflare Tunnel for SASE](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Starting with [`cloudflared` version 2026.12.2 ↗︎](https://github.com/cloudflare/cloudflared/releases/tag/2026.12.2), [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) supports post-quantum [ML-DSA-44 certificate authentication ↗︎](https://csrc.nist.gov/pubs/fips/204/final) in beta for the TLS connection that carries tunnel traffic between `cloudflared` and Cloudflare's network.

All [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) connections prefer [X25519MLKEM768 post-quantum key agreement](https://developers.cloudflare.com/ssl/post-quantum-cryptography/#hybrid-key-agreement) by default to encrypt tunnel traffic and protect it against harvest-now, decrypt-later attacks. Post-quantum certificate support protects a different part of the TLS handshake: it authenticates Cloudflare's tunnel endpoint to `cloudflared`, protecting against impersonation and unauthorized access.

To opt in, start every `cloudflared` replica with [`--pq`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#post-quantum) (an alias for [`--post-quantum`](https://developers.cloudflare.com/tunnel/reference/run-parameters/#post-quantum)):
    
    
    cloudflared tunnel run --pq --token <TUNNEL_TOKEN>

The flag activates [ML-DSA-44 certificate authentication ↗︎](https://csrc.nist.gov/pubs/fips/204/final) and requires post-quantum key agreement without classical fallback.

Downloading the `cloudflared` software package and bootstrapping trust in the private ML-DSA-44 CA still depend on the public WebPKI, which does not yet support post-quantum certificates. This dependency is temporary: once browsers and operating systems trust post-quantum certificates in the public WebPKI, these bootstrap steps can also use post-quantum authentication.

For requirements, firewall changes, and activation details, refer to [Post-quantum authentication in Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/configuration/#post-quantum-authentication-beta).
