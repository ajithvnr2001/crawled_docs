---
url: https://developers.cloudflare.com/security/security-insights/how-it-works/
title: How it works \u00b7 Security dashboard docs
method: scrapling+scrapegraph
fetched_at: 2026-12-31T09:04:43.829763+00:00
---

# How it works · Security dashboard docs

> Source: https://developers.cloudflare.com/security/security-insights/how-it-works/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Security dashboard](https://developers.cloudflare.com/security/)
  3. /[Security Insights](https://developers.cloudflare.com/security/security-insights/)
  4. /How it works



# How it works

Last updated Dec 30, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewScan propertiesScan frequencySecurity probesEnable or disable scansStart a new scan

Cloudflare runs regular security scans on your account. These scans check your Cloudflare account settings, DNS record configurations, and product configurations — such as SSL/TLS, WAF, and Access — across all domains in your account.

Each scan compares your current configuration against a set of ideal product configurations that indicate a strong security posture. When your configuration does not match an ideal configuration for one or more checks, the scan produces a **Security Insight** — a finding that represents a potential risk.

The [list of insights](https://developers.cloudflare.com/security/security-insights/) may include potential security threats, vulnerabilities, compliance risks, insecure configurations, or any other identified risks.

Note

Security Insights also checks [non-proxied (DNS-only) hostnames](https://developers.cloudflare.com/dns/proxy-status/#dns-only-records). Because these records are not routed through Cloudflare, they do not benefit from Cloudflare's application security features.

## Scan properties

Each insight has the following properties:

  * **Severity** : The security risk of the insight. The severity values are: _Low_ , _Moderate_ , and _Critical_. The higher the severity level, the higher the risk of threat to your environment.
  * **Insight** : The insight description detailing the current configuration that is causing the risk or vulnerability.
  * **Risk** : A description of the risk associated with not addressing the issue.
  * **Type** : The insight category.



For a full list of insight types and their descriptions, refer to [Security Insights](https://developers.cloudflare.com/security/security-insights/).

## Scan frequency

Cloudflare performs scans automatically for all accounts and zones by default. On-demand scans are available on all plans:

Plan | Scan Frequency | On-Demand  
---|---|---  
Free | Every 7 days | Yes  
Pro and Business | Every 3 days | Yes  
Enterprise | Daily | Yes  
  
Caution

Automated scans for Free accounts may be paused due to account inactivity. To ensure scans continue to run, regularly review Security Insights in the Cloudflare dashboard or through the [API](https://developers.cloudflare.com/api/resources/security_center/).

## Security probes

Security Insights performs a small number of probes for certain checks. These probes send requests to your hostnames to identify potential security issues.

To identify this traffic, refer to the [probe source IP addresses (JSON)](https://developers.cloudflare.com/security/security-insights/static/bot-ips.json) and the [Security Insights user agent](https://developers.cloudflare.com/fundamentals/reference/cloudflare-site-crawling/#specific-products).

## Enable or disable scans

Automatic Security Insights scans are enabled by default. This setting applies to the entire account, including all its zones. Turning scans on resumes automatic scanning. It does not start an on-demand scan.

To change this setting, you need permission to manage scan settings. Refer to [Roles and permissions](https://developers.cloudflare.com/security/security-insights/roles-and-permissions/).

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com), go to the **Security Insights** page.

[ Go to **Security insights** ↗ ](https://dash.cloudflare.com/?to=/:account/security-center)
  2. Change the scan setting:

     * To turn off automatic scans, under **Disable Security Center scans** , select **Disable scans**.
     * To turn on automatic scans, under **Enable Security Center scans** , select **Enable scans**.
  3. Confirm the setting changed. When scans are enabled, the page offers **Disable scans**. When scans are disabled, it offers **Enable scans**.




Use an [API token](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/) with **Account Security Center Insights Edit** permission scoped to your account. A zone-scoped token cannot change this account-level setting.

  1. To check the current setting, send a `GET` request:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Account Security Center Insights Write`
     * `Account Security Center Insights Read`
Retrieves Account Statebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/state" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

  2. To turn on automatic scans, send a `PUT` request with `scans_enabled` set to `true`:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Account Security Center Insights Write`
Updates Account Statebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/state" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"scans_enabled": true
    	}'

To turn off automatic scans, use the same endpoint with `scans_enabled` set to `false`:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:
     * `Account Security Center Insights Write`
Updates Account Statebash
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/state" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '{
    		"scans_enabled": false
    	}'

  3. Confirm that the response returns the intended value in `result.scans_enabled`. Both `GET` and `PUT` return the account's scan state. The `scans_enabled` boolean is required in every `PUT` request.




[Install and sign in to the Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/). If you use an API token, it must have **Account Security Center Insights Edit** permission scoped to your account. A zone-scoped token cannot change this account-level setting.

  1. Select the account to manage:
         
         export CLOUDFLARE_ACCOUNT_ID=<ACCOUNT_ID>

  2. Check the current setting:
         
         cf security-insights state get

  3. To turn on automatic scans, set `--scans-enabled` to `true`:
         
         cf security-insights state update --scans-enabled true

To turn off automatic scans, set `--scans-enabled` to `false`:
         
         cf security-insights state update --scans-enabled false

  4. Confirm that `scans_enabled` in the returned JSON matches the intended setting. You can also run `cf security-insights state get` again to check.




  1. [Set up the Cloudflare Terraform provider](https://developers.cloudflare.com/terraform/get-started/set-up-the-provider/). Authenticate with an API token that has **Account Security Center Insights Edit** permission scoped to your account.

  2. Add the following account-level resource to your Terraform configuration:
         
         resource "cloudflare_security_insights_configuration" "account" {
           account_id    = "<ACCOUNT_ID>"
           scans_enabled = true
         }

To turn off automatic scans, set `scans_enabled = false`. To turn them on, set `scans_enabled = true`.

  3. Review and apply the change:
         
         terraform plan
         terraform apply

  4. In the dashboard, confirm that the available action changes to **Disable scans** when enabled, or **Enable scans** when disabled. You can also check `result.scans_enabled` with the `GET` request in the API tab.




Removing this resource or running `terraform destroy` only removes it from Terraform state. It does not turn off scans. To turn off scans, apply `scans_enabled = false` before removing the resource.

## Start a new scan

Accounts on all plans can start on-demand scans, subject to [Roles and permissions](https://developers.cloudflare.com/security/security-insights/roles-and-permissions/). Each account can start up to five on-demand scans in a rolling 24-hour window. Account-wide and zone-scoped scans share this quota.

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com), go to the **Security Insights** page.

[ Go to **Security insights** ↗ ](https://dash.cloudflare.com/?to=/:account/security-center)
  2. Select **Scan now** > **Full scan** to scan the account. To narrow the scan, select **By insight** or **By insight type** , then select an option.

  3. [Review Security Insights](https://developers.cloudflare.com/security/security-insights/review-insights/) for the account.




To start a full account scan through the API, send a `POST` request with an empty JSON object. Use an API token with **Account Security Center Insights Edit** permission scoped to the account:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Account Security Center Insights Write`

Start On-Demand Account Scanbash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/insights/scans" \
    	--request POST \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    	--json '	{}'

The response returns the new scan ID in `result.scan_id`.

[PreviousOverview](https://developers.cloudflare.com/security/security-insights/)[NextReview Security Insights](https://developers.cloudflare.com/security/security-insights/review-insights/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/security/security-insights/how-it-works.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
