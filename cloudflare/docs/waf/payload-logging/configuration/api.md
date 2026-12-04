---
url: https://developers.cloudflare.com/waf/payload-logging/configuration/api/
title: Configure payload logging via API \u00b7 Cloudflare Web Application Firewall (WAF) docs
method: scrapling+scrapegraph
fetched_at: 2026-12-04T02:58:42.944673+00:00
---

# Configure payload logging via API · Cloudflare Web Application Firewall (WAF) docs

> Source: https://developers.cloudflare.com/waf/payload-logging/configuration/api/

  1. [Home](https://developers.cloudflare.com/)
  2. /[WAF](https://developers.cloudflare.com/waf/)
  3. /…

[Payload logging](https://developers.cloudflare.com/waf/payload-logging/)

  4. /[Configuration](https://developers.cloudflare.com/waf/payload-logging/configuration/)
  5. /API



# Configure payload logging via API

Last updated Dec 3, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewConfigure the account defaultConfigure a zone overrideDelete an account default or zone override

Configure an account default to capture supported payloads across your account. Add a zone override only when a zone needs a different key.

Before you begin, [generate a key pair](https://developers.cloudflare.com/waf/payload-logging/command-line/generate-key-pair/). The API requires a base64-encoded X25519 public key that decodes to 32 bytes.

## Configure the account default

The account key applies to supported rule matches for every zone without an override.

Set the payload logging keybash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/firewall/payload_logging/key" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"public_key": "Ycig/Zr/pZmklmFUN99nr+taURlYItL91g+NcHGYpB8="
    	}'

## Configure a zone override

The zone key applies to supported rule matches in that zone. It takes precedence over the account default.

Set the payload logging keybash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/payload_logging/key" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"public_key": "Ycig/Zr/pZmklmFUN99nr+taURlYItL91g+NcHGYpB8="
    	}'

## Delete an account default or zone override

Use the corresponding `DELETE` operation to remove a key. When you delete a zone override, the zone uses the account default, if configured.

Delete the payload logging keybash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/payload_logging/key" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Delete the payload logging keybash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/firewall/payload_logging/key" \
    	--request DELETE \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

Deleting an account or zone key does not delete [legacy managed ruleset keys](https://developers.cloudflare.com/waf/payload-logging/configuration/managed-rules/).

[PreviousDashboard](https://developers.cloudflare.com/waf/payload-logging/configuration/dashboard/)[NextManaged Rules (legacy)](https://developers.cloudflare.com/waf/payload-logging/configuration/managed-rules/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/waf/payload-logging/configuration/api.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
