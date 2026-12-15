---
url: https://developers.cloudflare.com/ssl/origin-configuration/cipher-suites/
title: Cipher suites \u2014 Origin \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:51.151634+00:00
---

# Cipher suites — Origin · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/origin-configuration/cipher-suites/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /Origin server
  4. /Cipher suites



# Cipher suites

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSupported cipher suites by protocol TLS 1.3 cipher suitesMatch on origin

Refer to the following list to know what cipher suites Cloudflare presents to origin servers during an SSL/TLS handshake.

Note

Refer to [cipher suites supported at Cloudflare's global network](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/cipher-suites/supported-cipher-suites/) to know what cipher suites Cloudflare presents to browsers and other user agents.

This table lists the default cipher suites. The order can vary. [Origin key exchange requirements](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/#compliance-requirements) can change which suites Cloudflare offers.

## Supported cipher suites by protocol

Cipher name | TLS 1.0 | TLS 1.1 | TLS 1.2 | TLS 1.3  
---|---|---|---|---  
TLS_AES_128_GCM_SHA256 1 | ❌ | ❌ | ❌ | ✅  
TLS_AES_256_GCM_SHA384 1 | ❌ | ❌ | ❌ | ✅  
TLS_CHACHA20_POLY1305_SHA256 1 | ❌ | ❌ | ❌ | ✅  
ECDHE-ECDSA-AES128-GCM-SHA256 | ❌ | ❌ | ✅ | ❌  
ECDHE-ECDSA-AES256-GCM-SHA384 | ❌ | ❌ | ✅ | ❌  
ECDHE-RSA-AES128-GCM-SHA256 | ❌ | ❌ | ✅ | ❌  
ECDHE-RSA-AES256-GCM-SHA384 | ❌ | ❌ | ✅ | ❌  
ECDHE-RSA-AES128-SHA | ✅ | ✅ | ✅ | ❌  
AES128-GCM-SHA256 | ❌ | ❌ | ✅ | ❌  
AES256-GCM-SHA384 | ❌ | ❌ | ✅ | ❌  
AES128-SHA | ✅ | ✅ | ✅ | ❌  
AES256-SHA | ✅ | ✅ | ✅ | ❌  
DES-CBC3-SHA | ✅ | ✅ | ✅ | ❌  
  
### TLS 1.3 cipher suites

In [TLS 1.3 ↗︎](https://www.rfc-editor.org/rfc/rfc8446.html), cipher suites specify the record protection algorithm and hash. Key agreement and authentication are negotiated separately. A TLS 1.3 cipher suite name alone cannot tell you whether a connection used hybrid key exchange.

The same TLS 1.3 cipher suite can appear under different names. Use this table to compare the standard names with the names you see in logs.

Standard name | Alias  
---|---  
`TLS_AES_128_GCM_SHA256` | `AEAD-AES128-GCM-SHA256`  
`TLS_AES_256_GCM_SHA384` | `AEAD-AES256-GCM-SHA384`  
`TLS_CHACHA20_POLY1305_SHA256` | `AEAD-CHACHA20-POLY1305-SHA256`  
  
## Match on origin

Your origin chooses a mutually supported cipher suite. Configure it to support suites and TLS versions that meet your security requirements. For TLS 1.3, also check the [key agreement groups your origin supports](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/#origin-server).

## Footnotes

  1. Refer to TLS 1.3 cipher suites for details. ↩ ↩2 ↩3




[PreviousCustom Origin Trust Store](https://developers.cloudflare.com/ssl/origin-configuration/custom-origin-trust-store/)[NextOverview](https://developers.cloudflare.com/ssl/client-certificates/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/origin-configuration/cipher-suites.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
