---
url: https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/
title: Route filtering and RPKI \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:48.271799+00:00
---

# Route filtering and RPKI · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /Concepts
  4. /Route filtering and RPKI



# Route filtering and RPKI

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewASPA authorization

Network operators rely on [IRR records](https://developers.cloudflare.com/byoip/concepts/irr-entries/) to determine which autonomous systems (ASNs) are authorized to announce specific IP prefixes. Based on these records, operators configure filtering policies on their routers to block unauthorized announcements — a practice known as route filtering.

However, IRR records alone are not cryptographically verified, which means they can be inaccurate or outdated. Resource Public Key Infrastructure (RPKI) addresses this gap by adding cryptographic validation. With RPKI, the association between an IP prefix and its authorized ASN is signed and verifiable, allowing network operators to confirm that a route announcement is legitimate before accepting it.

When you register your prefix with one of the five Regional Internet Registries (RIRs)1, you can create a Route Origin Authorization (ROA) — a cryptographically signed object that declares which ASN is authorized to originate your prefix. ROAs are publicly verifiable, and you can check your prefixes using [Cloudflare's RPKI Portal ↗︎](https://rpki.cloudflare.com/?view=validator) or other sources such as [Routinator ↗︎](https://rpki-validator.ripe.net/ui/).

## ASPA authorization

An [Autonomous System Provider Authorization (ASPA) ↗︎](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/) is another RPKI object. It declares which ASNs can act as upstream providers for an ASN.

When you use your own ASN, Cloudflare checks ASPA data during onboarding and revalidation. Publishing an ASPA is optional. If you publish one for your ASN, include AS13335 in its provider list. Other authorized providers can remain.

Refer to [Prefix validation checks](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/) for response states and troubleshooting.

## Footnotes

  1. AFRINIC, APNIC, ARIN, LACNIC, and RIPE. ↩




[PreviousManage IRR entries](https://developers.cloudflare.com/byoip/concepts/irr-entries/best-practices/)[NextLetter of Agency](https://developers.cloudflare.com/byoip/concepts/loa/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/concepts/route-filtering-rpki.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
