---
url: https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/
title: Troubleshoot prefix validation \u00b7 Cloudflare BYOIP docs
method: scrapling+scrapegraph
fetched_at: 2026-12-01T18:53:47.932258+00:00
---

# Troubleshoot prefix validation · Cloudflare BYOIP docs

> Source: https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/

  1. [Home](https://developers.cloudflare.com/)
  2. /[BYOIP](https://developers.cloudflare.com/byoip/)
  3. /[Troubleshooting](https://developers.cloudflare.com/byoip/troubleshooting/)
  4. /Prefix validation checks



# Troubleshoot prefix validation

Last updated Nov 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewIRR validationRPKI validationPrefix ownership validationASN ownership validationASPA validation

  1. Use the [Prefix Details endpoint](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/methods/get/) to check if any issues were found during validation.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Magic Transit Read`
     * `Magic Transit Write`
     * `IP Prefixes: Write`
     * `IP Prefixes: Read`
     * `IP Prefixes: BGP On Demand Write`
     * `IP Prefixes: BGP On Demand Read`
Prefix Detailsbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

This customer-ASN response excerpt shows a failed ASN ownership check:

Customer ASN response excerptjson
    
    {
      "result": {
        "ownership_validation_token": "<OWNERSHIP_VALIDATION_TOKEN>",
        "irr_validation_state": "valid",
        "rpki_validation_state": "valid",
        "ownership_validation_state": "valid",
        "asn_ownership_validation_state": "invalid"
      }
    }

  2. Consider the states returned in the API response (for example, `missing`, `invalid`, `mismatch_asn`) and review the corresponding records: your IRR `route` or `route6` object, ROA, prefix ownership validation records, ASN `aut-num` object, and any published ASPA.

     * Information in the IRR and ROA records should meet the [onboarding prerequisites](https://developers.cloudflare.com/byoip/get-started/#before-you-begin).

     * Token-based [prefix ownership validation](https://developers.cloudflare.com/byoip/get-started/#validate-prefix-ownership) requires a valid ROA. Publish the validation token either in the matching `route` or `route6` object, or in each required reverse DNS zone.

     * [ASN ownership validation](https://developers.cloudflare.com/byoip/get-started/#validate-asn-ownership) requires the same token in the `aut-num` object when `asn_ownership_validation_state` applies.

     * [Autonomous System Provider Authorization (ASPA)](https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/#aspa-authorization) validation checks whether ASPA data for your ASN authorizes AS13335 as a provider.

## IRR validation

Use the following guidance for `irr_validation_state`:

State | Meaning | Resolution  
---|---|---  
`pending` | IRR validation has not completed. | Monitor the results using Prefix Details. You do not need to queue validation again while checks are pending.  
`valid` | An IRR `route` or `route6` object exactly matches the prefix and selected ASN. | No action is required.  
`missing` | Cloudflare could not find a matching IRR route object. | Publish a `route` or `route6` object for the prefix with the selected ASN as its `origin`.  
`mismatch_asn` | The IRR route object has a different origin ASN. | Update the `origin` to match the ASN selected when you added the prefix.  
`mismatch_more_specific` | The IRR route object covers a smaller address range than the prefix you added. | Publish a route object that exactly matches the prefix you want to onboard.  
`mismatch_less_specific` | The IRR route object covers a larger address range and has the selected origin ASN. | This passes IRR validation. Confirm that the other validation checks also pass.  
`invalid` | The IRR records do not satisfy validation requirements. | Check the route object, prefix, and origin ASN against the onboarding prerequisites, then queue validation again.  
  
## RPKI validation

Use the following guidance for `rpki_validation_state`:

State | Meaning | Resolution  
---|---|---  
`pending` | RPKI validation has not completed. | Monitor the results using Prefix Details. You do not need to queue validation again while checks are pending.  
`valid` | A ROA authorizes the selected ASN to originate the prefix at its prefix length. | No action is required.  
`missing` | No ROA covers the prefix. | Publish a ROA authorizing the selected ASN and prefix length. Token-based prefix ownership validation also requires a valid ROA.  
`invalid` | The ROAs do not authorize the selected ASN or prefix length. | Correct the authorized ASN or maximum prefix length in your ROA. Verify the result with the [RPKI Portal ↗︎](https://rpki.cloudflare.com/?view=validator), then queue validation again.  
  
## Prefix ownership validation

Use the following guidance for `ownership_validation_state`:

State | Meaning | Resolution  
---|---|---  
`pending` | Prefix ownership validation has not completed. | Monitor the results using Prefix Details. You do not need to queue validation again while checks are pending.  
`valid` | Prefix ownership is verified. | No action is required. Remove the token only after any required ASN ownership check also returns `valid`.  
`missing` | RPKI validation is `missing`, or neither the IRR nor reverse DNS method provides the required ownership records. | Check `rpki_validation_state`, publish a valid ROA, and confirm that your IRR record or each required reverse DNS zone contains the token.  
`invalid` | Prefix ownership proof did not pass validation. | Confirm that RPKI validation is `valid` and that the token matches `ownership_validation_token` in the IRR record or each required reverse DNS zone.  
  
If you use a manually uploaded Letter of Agency (LOA), ownership validation remains `invalid` until Cloudflare verifies the document. Contact your account team to confirm its verification status.

## ASN ownership validation

Use the following guidance for `asn_ownership_validation_state`:

State | Meaning | Resolution  
---|---|---  
`pending` | ASN ownership validation has not completed. | Monitor the results using Prefix Details. You do not need to queue validation again while checks are pending.  
`valid` | The account has verified ownership of the ASN. | No action is required. Future prefixes in the same account reuse this verification.  
`missing` | Cloudflare could not find an `aut-num` object for the ASN at a supported RIR. | Verify the object exists at AFRINIC, APNIC, ARIN, or RIPE. For a LACNIC-registered ASN, contact your account team.  
`invalid` | The `aut-num` object does not contain the expected token. | Add `cf-validation: <OWNERSHIP_VALIDATION_TOKEN>` to an editable field in the `aut-num` object.  
  
This field is omitted when ASN ownership validation does not apply, such as when you use AS13335. Omission does not confirm ownership of a customer ASN.

## ASPA validation

Use the following guidance for `aspa_validation_state`:

State | Meaning | Resolution  
---|---|---  
`pending` | ASPA validation has not completed. | Monitor the results using Prefix Details. You do not need to queue validation again while checks are pending.  
`valid` | ASPA data for your ASN authorizes AS13335 as a provider. | No action is required.  
`invalid` | ASPA data for your ASN does not authorize AS13335 as a provider. | Use your RIR's RPKI tooling to add AS13335 to the ASPA provider list. You can keep other authorized providers.  
  
If `aspa_validation_state` is omitted, no ASPA validation result is available. Omission does not indicate successful validation or confirm that no ASPA exists.

Publishing an ASPA is optional. An `invalid` result blocks approval until your ASPA authorizes AS13335.

  3. After applying the necessary changes, use the Validate Prefix endpoint to queue validation. Checks run asynchronously. Use the [Prefix Details endpoint](https://developers.cloudflare.com/api/resources/addressing/subresources/prefixes/methods/get/) to monitor the results. You do not need to submit repeated validation requests while checks are pending.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Magic Transit Write`
     * `IP Prefixes: Write`
Validate Prefixbash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/validate" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"




[PreviousGeneral](https://developers.cloudflare.com/byoip/troubleshooting/)[NextGlossary](https://developers.cloudflare.com/byoip/glossary/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/byoip/troubleshooting/prefix-validation.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
