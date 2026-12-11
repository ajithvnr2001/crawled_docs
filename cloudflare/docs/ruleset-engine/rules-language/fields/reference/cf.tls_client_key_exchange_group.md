---
url: https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.tls_client_key_exchange_group/
title: cf.tls_client_key_exchange_group \u00b7 Cloudflare Ruleset Engine docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.654515+00:00
---

# cf.tls_client_key_exchange_group · Cloudflare Ruleset Engine docs

> Source: https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.tls_client_key_exchange_group/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Ruleset Engine](https://developers.cloudflare.com/ruleset-engine/)
  3. /…

[Rules language](https://developers.cloudflare.com/ruleset-engine/rules-language/)[Fields](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/)

  4. /[Fields reference](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/)
  5. /Cf.Tls_client_key_exchange_group



# cf.tls_client_key_exchange_group

`cf.tls_client_key_exchange_group``String`

The TLS key exchange group negotiated between the browser or client and Cloudflare.

Examples include `X25519`, `P-256`, and the [hybrid post-quantum group `X25519MLKEM768`](https://developers.cloudflare.com/ssl/post-quantum-cryptography/#hybrid-key-agreement). The field describes the client connection to Cloudflare. It does not describe the connection from Cloudflare to your origin.

The field returns `UNK` if TLS metadata is present but the group is unknown, `NONE` if no named group was negotiated, or an empty string (`""`) if client TLS metadata is unavailable.

In a [WAF custom rule](https://developers.cloudflare.com/waf/custom-rules/), you can match the group alongside the request path. The rule acts on the HTTP request after the TLS handshake. A [minimum TLS version setting](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/minimum-tls/) applies to the entire hostname because the request path is unavailable during the handshake.

To forward the group to your origin, use a [Request Header Transform Rule](https://developers.cloudflare.com/rules/transform/request-header-modification/) to set an HTTP request header, such as `X-TLS-Key-Exchange-Group`, with `cf.tls_client_key_exchange_group` as its dynamic value.

Example value:
    
    
    "X25519MLKEM768"

Categories: 

  * Request
  * SSL/TLS



Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/fields/index.yaml)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
