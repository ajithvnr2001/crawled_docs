---
url: https://developers.cloudflare.com/changelog/post/2026-12-22-tls-origin-key-exchange-group/
title: Origin TLS key exchange group now available in Rulesets \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-23T08:30:47.338325+00:00
---

# Origin TLS key exchange group now available in Rulesets · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-22-tls-origin-key-exchange-group/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 22, 2026

## Origin TLS key exchange group now available in Rulesets

[Rules](https://developers.cloudflare.com/rules/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Cloudflare Rules can now report the TLS key exchange group that Cloudflare negotiated with your origin server. Use the new `cf.tls_origin_key_exchange_group` field to check whether your origin connections use a [hybrid post-quantum key exchange](https://developers.cloudflare.com/ssl/post-quantum-cryptography/#hybrid-key-agreement).

Negotiated group | What it tells you  
---|---  
`X25519MLKEM768` | The origin connection used a hybrid post-quantum key exchange that combines `X25519` with `ML-KEM-768`.  
`X25519` | The origin connection used a classical elliptic-curve key exchange.  
`P-256` | The origin connection used a classical elliptic-curve key exchange.  
Empty (`""`) | Cloudflare did not connect to your origin over TLS for this response, for example on a cache hit.  
  
This field complements [`cf.tls_client_key_exchange_group`](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.tls_client_key_exchange_group/), which describes the connection from the browser or client to Cloudflare. Together, they show whether both halves of a request were protected with post-quantum key agreement.

The field is available in response phases, including Response Header Transform Rules and custom error rules. No additional entitlement is required.

#### Example: Record the origin key exchange group

To see which groups your origins negotiate, create a [Response Header Transform Rule](https://developers.cloudflare.com/rules/transform/response-header-modification/) that sets a response header, such as `X-Origin-TLS-Key-Exchange-Group`, with this expression as its dynamic value:
    
    
    cf.tls_origin_key_exchange_group

Responses served from cache did not use an origin connection, so the header is empty on cache hits.

For field values and details, refer to the [`cf.tls_origin_key_exchange_group` field reference](https://developers.cloudflare.com/ruleset-engine/rules-language/fields/reference/cf.tls_origin_key_exchange_group/).
