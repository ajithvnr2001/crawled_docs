---
url: https://developers.cloudflare.com/d1/reference/data-security/
title: Data security \u00b7 Cloudflare D1 docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:58.335913+00:00
---

# Data security · Cloudflare D1 docs

> Source: https://developers.cloudflare.com/d1/reference/data-security/

  1. [Home](https://developers.cloudflare.com/)
  2. /[D1](https://developers.cloudflare.com/d1/)
  3. /Reference
  4. /Data security



# Data security

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewEncryption at RestEncryption in TransitCompliance

This page details the data security properties of D1, including:

  * Encryption-at-rest (EAR).
  * Encryption-in-transit (EIT).
  * Cloudflare's compliance certifications.



## Encryption at Rest

All objects stored in D1, including metadata, live databases, and inactive databases are encrypted at rest. Encryption and decryption are automatic, do not require user configuration to enable, and do not impact the effective performance of D1.

Encryption keys are managed by Cloudflare and securely stored in the same key management systems we use for managing encrypted data across Cloudflare internally.

Objects are encrypted using [AES-256 ↗︎](https://www.cloudflare.com/learning/ssl/what-is-encryption/), a widely tested, highly performant and industry-standard encryption algorithm. D1 uses GCM (Galois/Counter Mode) as its preferred mode.

## Encryption in Transit

Data transfer between a Cloudflare Worker, and/or between nodes within the Cloudflare network and D1 is secured using the same [Transport Layer Security ↗︎](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/) (TLS/SSL).

API access via the HTTP API, the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), or the [Wrangler](https://developers.cloudflare.com/workers/wrangler/install-and-update/) command-line interface is also over TLS/SSL (HTTPS).

## Compliance

To learn more about Cloudflare's adherence to industry-standard security compliance certifications, visit the Cloudflare [Trust Hub ↗︎](https://www.cloudflare.com/trust-hub/compliance-resources/).

[PreviousGenerated columns](https://developers.cloudflare.com/d1/reference/generated-columns/)[NextBackups (Legacy)](https://developers.cloudflare.com/d1/reference/backups/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/d1/reference/data-security.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
