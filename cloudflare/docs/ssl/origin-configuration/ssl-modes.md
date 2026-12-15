---
url: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/
title: Encryption modes \u00b7 Cloudflare SSL/TLS docs
method: scrapling+scrapegraph
fetched_at: 2026-12-15T21:23:51.373373+00:00
---

# Encryption modes · Cloudflare SSL/TLS docs

> Source: https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/

  1. [Home](https://developers.cloudflare.com/)
  2. /[SSL/TLS](https://developers.cloudflare.com/ssl/)
  3. /Origin server
  4. /Encryption modes



# Encryption modes

Last updated Dec 15, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAvailable encryption modes Automatic SSL/TLS (default) Custom SSL/TLSUpdate your encryption mode

Your zone's **SSL/TLS Encryption Mode** controls how Cloudflare manages two connections: one between your visitors and Cloudflare, and the other between Cloudflare and your origin server.
    
    
    flowchart LR
        accTitle: SSL/TLS Encryption mode
        A[Visitor] <--Connection 1--> B((Cloudflare))<--Connection 2--> C[(Origin server)]
    

  


Use [**Full (strict)**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/) when possible to validate your origin certificate for HTTPS requests. [**Full**](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/) encrypts HTTPS requests to the origin without verifying the certificate.

For more details on how encryption modes fit into the bigger picture of Cloudflare SSL/TLS protection, refer to [Concepts](https://developers.cloudflare.com/ssl/concepts/#ssltls-certificate).

## Available encryption modes

Automatic SSL/TLS checks whether Cloudflare can upgrade the encryption mode for your zone. With Custom SSL/TLS, you choose the mode yourself. Both settings are separate from [automatic key exchange](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/), which selects a preferred TLS 1.3 key share.

If Automatic SSL/TLS is unavailable for your zone, use Custom SSL/TLS.

To understand how the various encryption modes affect your cache, refer to the section on [Impact of SSL setting on cache behavior](https://developers.cloudflare.com/cache/how-to/cache-keys/#impact-of-ssl-settings-on-cache-behavior).

### Automatic SSL/TLS (default)

Cloudflare checks proxied `A`, `AAAA`, and `CNAME` hostnames using the `Cloudflare-SSLDetector` user agent. When comparing web pages, the crawler follows `robots.txt` rules that explicitly target this user agent. When evaluating a change from HTTP to HTTPS at the origin, Cloudflare compares content served over both protocols. For an upgrade from **Full** to **Full (strict)** , Cloudflare checks whether the origin works with certificate validation.

Cloudflare also checks for HTTP `5xx` responses when it tests a stronger mode. For example, if an origin returns `5xx` with **Full (strict)** , that test fails.

Cloudflare chooses one mode for the zone. It uses the lowest recommendation across eligible hostnames. If one hostname supports **Full (strict)** and another supports only **Full** , Cloudflare can select **Full**.

Cloudflare skips some hostnames. An inconclusive result can stop the upgrade for the whole zone. For example, this can happen if Cloudflare cannot resolve a hostname in DNS.

To require HTTPS to the origin even for HTTP visits, Enterprise customers can manually select [Strict (SSL-Only Origin Pull)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/ssl-only-origin-pull/).

Note

Automatic SSL/TLS will not change your setting to a less secure encryption mode. For example, if your origin certificate expires, the encryption mode will not change from **Full (strict)** to **Full**. You must ensure the validity of your origin SSL/TLS configuration at all times.

Cloudflare tests a recommended upgrade on a small share of traffic and expands it in stages. A change from **Full** to **Full (strict)** normally progresses through 1%, 10%, 50%, and 100%. A switch from HTTP to HTTPS at the origin changes cache keys. Cloudflare starts at 1% and uses smaller steps and longer observation periods for this change.

Cloudflare checks for invalid certificates and compares TLS handshake and connection failure rates with their levels before the trial. An invalid certificate, excessive failures, or insufficient data at the final stage can cause Cloudflare to roll back the trial. Cloudflare updates your zone's mode after the final checks pass.

#### Additional details

  * **Schedule**. Cloudflare normally schedules scans about once a month. If the scheduled day does not occur in a month, the next scan can be more than a month away. The dashboard shows an estimated date for encryption mode checks. Automatic key exchange runs on a separate schedule.
  * **Eligibility**. Active [Page Rules](https://developers.cloudflare.com/rules/page-rules/) that set the SSL mode prevent a scan. Cloudflare can also skip zones with Cache Reserve.
  * **When scans stop**. Switching to **Custom SSL/TLS** stops automatic upgrades. Cloudflare can also stop scans when the zone is already at its maximum mode. This is **Full (strict)** on non-Enterprise plans and **Strict (SSL-Only Origin Pull)** on Enterprise plans.
  * **Notifications**. Cloudflare groups successful upgrades into weekly email digests. Cloudflare uses the zone owner’s email address when available. Otherwise, it looks for a user with permission to edit SSL settings.



#### Opt out single zone

To stop automatic upgrades and keep the current mode, [update the Automatic SSL/TLS setting](https://developers.cloudflare.com/api/resources/ssl/subresources/automatic_upgrader/methods/patch/). To resume automatic upgrades, set `value` to `auto`.

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Zone Settings Write`
  * `Workers Routes Write`

Edit zone settingbash
    
    
    curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ssl_automatic_mode" \
    	--request PATCH \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"value": "custom"
    	}'

#### Opt out multiple zones

To stop automatic upgrades for several zones, collect their zone IDs and update each zone separately.

  1. Create an API token with the following permissions:

     * `Zone - Zone - Read`
     * `Zone - Zone Settings - Read`
     * `Zone - Zone Settings - Edit`
  2. Make a [`GET` request](https://developers.cloudflare.com/api/resources/zones/methods/list/) to get a list of zones (you can filter this list by `account.id`).
         
         curl 'https://api.cloudflare.com/client/v4/zones?account.id=<ACCOUNT_ID>' \
         --header 'Authorization: Bearer <CF_API_TOKEN>' \
         --header 'Content-Type: application/json'

  3. Save the zone IDs in `zones.txt`, one per line.

  4. Save this Bash script as `opt-out-multiple-zones.sh` in the same directory as `zones.txt`.

opt-out-multiple-zones.shbash
         
         while IFS= read -r zoneID || [ -n "$zoneID" ]; do
           [ -n "$zoneID" ] || continue
           printf "Opting out %s\n" "$zoneID"
         
           curl --fail-with-body --request PATCH \
             --url "https://api.cloudflare.com/client/v4/zones/$zoneID/settings/ssl_automatic_mode" \
             --header 'Authorization: Bearer <CF_API_TOKEN>' \
             --header 'Content-Type: application/json' \
             --data '{"value":"custom"}' || exit 1
         
           printf "\n\n"
         done < zones.txt

  5. Open your command line and run:
         
         bash opt-out-multiple-zones.sh




### Custom SSL/TLS

Choose an individual mode to manage encryption yourself. Saving that selection turns off automatic encryption mode upgrades.

  * [Off (no encryption)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/off/): No encryption is used for traffic between visitors and Cloudflare or between Cloudflare and origins. Everything is cleartext HTTP.
  * [Flexible](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/): Learn how Flexible mode handles HTTPS on port 443 and when Cloudflare uses HTTP to connect to the origin.
  * [Full](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/): Cloudflare matches the visitor request protocol when connecting to the origin. If the visitor uses HTTP, Cloudflare connects to the origin via HTTP; if HTTPS, Cloudflare uses HTTPS without validating the origin’s certificate. This mode is common for origins that use self-signed or otherwise invalid certificates.
  * [Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/): Full (strict) follows the visitor's request scheme and validates the origin certificate when connecting over HTTPS.
  * [Strict (SSL-Only Origin Pull)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/ssl-only-origin-pull/): Regardless of whether the visitor-to-Cloudflare connection uses HTTP or HTTPS, Cloudflare always connects to the origin over HTTPS with certificate validation.



## Update your encryption mode

To change your encryption mode in the dashboard:

  1. In the Cloudflare dashboard, go to the **SSL/TLS Overview** page.

[ Go to **Overview** ↗ ](https://dash.cloudflare.com/?to=/:account/:zone/ssl-tls)
  2. Select **Configure**.

  3. Under **Encryption mode** , select the individual mode that you want to use.

  4. Select **Save** in the **Encryption mode** section.




To let Cloudflare manage upgrades, use [Automatic SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/#automatic-ssltls-default). This schedules a scan. It does not switch your zone to a specific mode when you select **Save**.

To manage the mode yourself, first set [Automatic SSL/TLS](https://developers.cloudflare.com/api/resources/ssl/subresources/automatic_upgrader/methods/patch/) to `custom`. This stops automatic upgrades. Changing the zone to a less secure mode also disables automatic upgrades.

Then send a [`PATCH`](https://developers.cloudflare.com/api/resources/zones/subresources/settings/methods/edit/) request to `/zones/{zone_id}/settings/ssl`. Set `value` to `off`, `flexible`, `full`, `strict`, or `origin_pull`. Use `strict` for **Full (strict)**. Only Enterprise zones can use `origin_pull` for **Strict (SSL-Only Origin Pull)**.

Note

To use this feature on specific hostnames - instead of across your entire zone - use a [configuration rule](https://developers.cloudflare.com/rules/configuration-rules/).

[PreviousOpportunistic Encryption](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/opportunistic-encryption/)[NextOff (no encryption)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/off/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/ssl/origin-configuration/ssl-modes/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
