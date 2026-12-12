---
url: https://developers.cloudflare.com/byoip/concepts/loa/
title: Letter of Agency (LOA) \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-12T16:41:41.432278+00:00
---

# Letter of Agency (LOA) · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/concepts/loa/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /Concepts
  4. /Letter of Agency



# Letter of Agency

Last updated Dec 11, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRequirementsAuto-generated LOATemplate

A Letter of Agency (LOA), sometimes referred to as a Letter of Authorization, is a document that authorizes Cloudflare to announce your IP prefixes on your behalf. Cloudflare's transit providers — the upstream networks that Cloudflare peers with to exchange routing information — require an LOA before they will accept the routes Cloudflare advertises for you.

The LOA must specify the prefixes you are authorizing Cloudflare to announce and the autonomous system number (ASN) they will be announced under. You can use your own ASN or Cloudflare's ASN (AS13335).

## Requirements

  * For all future onboardings, if using the Cloudflare ASN, you must use AS13335. Current customers who are already using Cloudflare's AS209242 do not need to make any changes and can continue using that ASN.

  * Cloudflare accepts digital signatures on an LOA, as long as it is clear who is signing the LOA.

  * An LOA is a formal document which should be on company letterhead and contain a wet signature. The Letter of Agency must be a PDF. Transit providers may reject the LOA if it is in a JPG or PNG format.




## Auto-generated LOA

If you onboard your prefix with the [self-serve flow](https://developers.cloudflare.com/byoip/get-started/), set `delegate_loa_creation` to `true` in the [Add Prefix](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/methods/create/) request. This setting authorizes Cloudflare to generate the LOA on your behalf. Cloudflare generates the LOA after your prefix passes validation.

Auto-generated LOAs rely on [RPKI-signed ROAs](https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/) and [ownership validation](https://developers.cloudflare.com/byoip/get-started/#validate-prefix-ownership) checks.

If you cannot authorize Cloudflare to generate the LOA, use the manual onboarding process. Contact your account team, and send your LOA with the onboarding request.

## Template

If you onboard your prefix manually, use the following template to create the LOA. Send the LOA to your account team with your onboarding request.

Letter of Agency templatetxt
    
    
    [COMPANY LETTERHEAD]
    
    LETTER OF AGENCY ("LOA")
    
    [DATE]
    
    
    To whom it may concern:
    
    [COMPANY NAME] (the "Company") authorizes Cloudflare, Inc. with AS13335 to advertise the following IP address blocks / originating ASNs:
    
    - - - - - - - - - - - - - - - - - - -
    [Subnet & Originating ASN]
    [Subnet & Originating ASN]
    [Subnet & Originating ASN]
    - - - - - - - - - - - - - - - - - - -
    
    As a representative of the Company that is the owner of the aforementioned IP address blocks / originating ASNs, I hereby declare that I am authorized to sign this LOA on the Company’s behalf.
    
    Should you have any questions please email me at [E-MAIL ADDRESS], or call: [TELEPHONE NUMBER]
    
    Regards,
    
    
    [SIGNATURE]
    
    
    [NAME TYPED]
    [TITLE]
    [COMPANY NAME]
    [COMPANY ADDRESS]
    [COMPANY STAMP]

[PreviousRoute filtering and RPKI](https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/)[NextPrefix delegations](https://developers.cloudflare.com/byoip/concepts/prefix-delegations/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/concepts/loa.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
