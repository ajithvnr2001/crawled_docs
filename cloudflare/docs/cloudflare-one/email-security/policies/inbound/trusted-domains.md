---
url: https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/trusted-domains/
title: Trusted domains \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:29.908119+00:00
---

# Trusted domains · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/trusted-domains/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)Policies

  4. /Inbound
  5. /Trusted domains



# Trusted domains

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow trusted domains workConfigure trusted domains CSV uploadsExport trusted domainsEdit trusted domainsDelete trusted domains

Email security allows you to exempt known partner and internal domains from typical detection scanning. Adding trusted domains helps to reduce false positives on malicious, suspicious, and spoof [dispositions](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/). Email security only checks the date when the domain is created.

## How trusted domains work

Trusted domains are not for the email message itself, but for entire domains.

By default, Email security automatically detects lookalike domains. Lookalike domains can be something like this: `thisisdomain.com` and `thisisadomain.com`. Both domains almost look identical.

If an email is received from a domain that looks like a configured domain, this will trigger a detection. Trusted domain is configured to ignore this detection.

In [Additional detections](https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/additional-detections/), you can configure malicious domain and suspicious [domain age](https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/additional-detections/#configure-domain-age).

Malicious domain age means that someone may create a domain today, similar to a target, and start sending emails with that domain. This is usually how many phish campaigns start. In this case, the domain is usually marked as Malicious. Malicious domain age is usually set to 7 days.

Suspicious domain age means that after 7 days (this number corresponds to the Malicious domain age), a domain may not be malicious, but it can still be suspicious. Email security will mark these domains as Suspicious. It is recommended to configure the **Suspicious domain age** between 30 and 45 days.

To view whether a domain is malicious or suspicious:

  1. In [Cloudflare One ↗︎](https://one.dash.cloudflare.com/), go to **Investigation**.
  2. Run a screen. For example, select **Run screen** for **Malicious emails** , then select **Run screen**.
  3. Under **Your matching messages** , if any message displays **Domain Age** under **Threat types** , that means that the domain age is too low, and therefore the disposition assigned is Malicious. If the domain is legitimate, you can add it as a trusted domain:


  * Go to **Policies & rules** > **Inbound** > **Trusted domains**.
  * Under **Domain Info** , add the domain, and select **New Domain**. This will mark the domain whose age is low as a trusted domain.



## Configure trusted domains

To configure a trusted domain:

  1. Log in to [Cloudflare One ↗︎](https://one.dash.cloudflare.com/).
  2. Select **Email security**.
  3. Select **Policies & rules**, then go to **Inbound** > **Trusted domains**.
  4. On the **Trusted domains** page, select **Add a domain**.
  5. Select the **Input method** : Choose between **Manual input** , and **Upload trusted domain list** : 
     * **Manual input** : 
       * **Domain info** : Enter a valid domain name.
       * **Domain type** : Select one or both options: 
         * **Proximity domain** : Domains with similar spelling to your existing domain.
         * **Recent domain** : Domains created recently.
       * **Notes** : Provide additional information about the trusted domain list.
     * **Upload trusted domain list** : You can upload a file no larger than 150 KB of multiple trusted domains. The file can only contain `Domain`, `Proximity`, `New`, `Is Regex`, and `Notes` fields. The first row must be a header row. Refer to CSV uploads for an example file.
  6. Select **Save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Email Security: Write** permission.

  1. Add the trusted domain with [`cf email-security trusted-domains create`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-trusted-domains-create):
         
         cf email-security trusted-domains create \
           --pattern "partner.example.com" \
           --is-similarity true \
           --is-recent false \
           --is-regex false \
           --comments "Partner domain"

     * `--is-similarity`: **Proximity domain**. Set to `true` to exempt a domain with similar spelling to your domains from Spoof dispositions. Required.
     * `--is-recent`: **Recent domain**. Set to `true` to exempt a recently registered domain from Suspicious or Malicious dispositions. Required.
     * `--is-regex`: Set to `true` if `--pattern` is a regular expression. Required.
     * `--comments`: (Optional) **Notes**.
  2. Note the `id` in the output. You need it to edit or delete the trusted domain.




To add many trusted domains at once, as you would with a CSV upload, use [`cf email-security trusted-domains bulk-apply`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-trusted-domains-bulk-apply). `--posts` takes a JSON array of trusted domains with the same fields as `create`, in `snake_case`. `bulk-apply` also requires `--patches`, `--puts`, and `--deletes`, so pass an empty array for each one you do not use:
    
    
    cf email-security trusted-domains bulk-apply \
      --posts "$(cat trusted-domains.json)" \
      --patches '[]' \
      --puts '[]' \
      --deletes '[]'

### CSV uploads

You can upload a file no larger than 150 KB of multiple trusted domains. The file can only contain `Domain`, `Proximity`, `New`, `Is Regex`, and `Notes` fields. The first row must be a header row.

An example file would look like this:
    
    
    Domain, Proximity, New, Is Regex, Notes
    mydomain.com, true, true, false, First Person
    testdomain.com, false, true, false, New Hire

## Export trusted domains

To export all trusted domains:

  1. On the **Trusted domains** page, select **Domain**. Selecting **Domain** will select all trusted domains.
  2. Select **Export to CSV**.



To export specific trusted domains:

  1. On the **Trusted domains** page, select the trusted domains you want to export.
  2. Select **Export to CSV**.



To list your trusted domains, run [`cf email-security trusted-domains list`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-trusted-domains-list):
    
    
    cf email-security trusted-domains list --per-page 1000

To filter the list, add options such as `--search "<TERM>"`. `cf` returns trusted domains as JSON. It does not export them to CSV.

## Edit trusted domains

To edit a trusted domain:

  1. On the **Trusted domains** page, select the trusted domains you want to edit.
  2. Select the three dots > Edit.
  3. Edit the trusted domain.
  4. Select **Save**.



  1. Find the ID of the trusted domain:
         
         cf email-security trusted-domains list --search "<PATTERN>"

  2. Update the trusted domain with [`cf email-security trusted-domains edit`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-trusted-domains-edit). Pass only the options you want to change:
         
         cf email-security trusted-domains edit <TRUSTED_DOMAIN_ID> \
           --is-recent true \
           --comments "Updated notes"




## Delete trusted domains

To delete trusted domains:

  1. On the **Trusted domains** page, select the trusted domain you want to delete.
  2. Select the three dots > **Delete**.
  3. On the pop up message, select **Delete**.



To delete multiple trusted domains at once:

  1. On the **Trusted domains** page, select the trusted domains you want to delete.
  2. Select **Action**.
  3. Select **Delete**.



To delete a trusted domain, run [`cf email-security trusted-domains delete`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-trusted-domains-delete):
    
    
    cf email-security trusted-domains delete <TRUSTED_DOMAIN_ID>

To delete multiple trusted domains at once, list their IDs in `--deletes`:
    
    
    cf email-security trusted-domains bulk-apply \
      --deletes '[{"id":"<TRUSTED_DOMAIN_ID_1>"},{"id":"<TRUSTED_DOMAIN_ID_2>"}]' \
      --posts '[]' \
      --patches '[]' \
      --puts '[]'

[PreviousAllow policies](https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/allow-policies/)[NextBlocked senders](https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/blocked-senders/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/policies/inbound/trusted-domains.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
