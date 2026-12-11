---
url: https://developers.cloudflare.com/ohttp/gateway/reference/authentication/
title: Authentication \u00b7 Cloudflare Oblivious HTTP Suite docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.234640+00:00
---

# Authentication · Cloudflare Oblivious HTTP Suite docs

> Source: https://developers.cloudflare.com/ohttp/gateway/reference/authentication/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Oblivious HTTP Suite](https://developers.cloudflare.com/ohttp/)
  3. /…

[OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

  4. /[Reference](https://developers.cloudflare.com/ohttp/gateway/reference/)
  5. /Authentication



# Authentication

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

To protect your OHTTP deployment from abusive traffic, you may want to consider requiring clients to authenticate to your (non-Cloudflare-managed) relay, and/or your relay to authenticate to your gateway.

**Client-to-Relay Authentication**

Client-to-relay authentication protects against unauthorized clients sending spam through your relay to your gateway. To preserve client unlinkability, you should avoid using stable client identifiers to authenticate clients.

We recommend [Privacy Pass](https://developers.cloudflare.com/privacy-pass/) for client-to-relay authentication. Privacy Pass enables rate-limiting and access revocation without revealing client identity. Refer to [Authentication](https://developers.cloudflare.com/privacy-proxy/concepts/authentication/) for more details.

**Relay-to-Gateway Authentication**

Relay-to-gateway authentication ensures that your Gateway only accepts requests forwarded by trusted relays.

You can use Cloudflare Access to protect your Gateway from abuse. We recommend using [Cloudflare Access selectors](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#selectors) suitable for programmatic access, such as [service tokens](https://developers.cloudflare.com/cloudflare-one/access-controls/service-credentials/service-tokens/#authorize-service-tokens-by-tag), [mTLS](https://developers.cloudflare.com/learning-paths/mtls/mtls-cloudflare-access/), or other [Service Auth](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#service-auth) methods.

[PreviousCloudflare OHTTP Gateway Metrics](https://developers.cloudflare.com/ohttp/gateway/reference/metrics/)[NextOverview](https://developers.cloudflare.com/ohttp/relay/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ohttp/gateway/reference/authentication.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
