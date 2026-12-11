---
url: https://developers.cloudflare.com/ohttp/gateway/reference/privacy-model/
title: Privacy Model \u00b7 Cloudflare Oblivious HTTP Suite docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.406002+00:00
---

# Privacy Model · Cloudflare Oblivious HTTP Suite docs

> Source: https://developers.cloudflare.com/ohttp/gateway/reference/privacy-model/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Oblivious HTTP Suite](https://developers.cloudflare.com/ohttp/)
  3. /…

[OHTTP Gateway](https://developers.cloudflare.com/ohttp/gateway/)

  4. /[Reference](https://developers.cloudflare.com/ohttp/gateway/reference/)
  5. /Privacy Model



# Privacy Model

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

The OHTTP Gateway implements the gateway piece of the Oblivious HTTP specification ([RFC 9458 ↗︎](https://www.rfc-editor.org/rfc/rfc9458.html)). On its own, an RFC-compliant Gateway does _not_ guarantee an RFC-compliant Oblivious HTTP application. We help prevent accidental collusion between relay and gateway by rejecting any requests from a Cloudflare relay.

The application developer is responsible for:

  * **Forwarding requests to the gateway through an RFC-compliant OHTTP relay** such that Cloudflare does not receive requests directly from clients or see client-identifying headers. Sending traffic directly to the OHTTP Gateway breaks the privacy model of OHTTP. Traffic inspection can reveal whether clients are sending OHTTP requests directly to the OHTTP Gateway, identified with a /.well-known/ohttp-gateway path.
  * **Ensuring that no user-identifying information is sent in the contents of requests.** This includes information such as names, email addresses, and phone numbers.



Cloudflare OHTTP Gateway follows [Cloudflare’s privacy policy ↗︎](https://www.cloudflare.com/privacypolicy/).

[PreviousOverview](https://developers.cloudflare.com/ohttp/gateway/reference/)[NextCloudflare OHTTP Gateway Metrics](https://developers.cloudflare.com/ohttp/gateway/reference/metrics/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ohttp/gateway/reference/privacy-model.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
