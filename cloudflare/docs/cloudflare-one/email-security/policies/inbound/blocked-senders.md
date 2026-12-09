---
url: https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/blocked-senders/
title: Blocked senders \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-09T14:29:30.363329+00:00
---

# Blocked senders · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/blocked-senders/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)Policies

  4. /Inbound
  5. /Blocked senders



# Blocked senders

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewHow blocked senders workConfigure blocked senders CSV uploadsExport blocked sendersEdit a blocked senderDelete a blocked sender

Email security marks all messages from these senders with a malicious [disposition](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/).

## How blocked senders work

Blocked senders ensures messages from any sender is automatically marked as malicious, preventing them from reaching users' inbox.

Sometimes, the same email, IP address or domain always sends malicious emails to the company. In this case, you can add an email address, IP address or domain as a blocked sender. You can choose to enter a regular expression by turning **Regular expression** on.

## Configure blocked senders

To configure blocked senders:

  1. Log in to [Cloudflare One ↗︎](https://one.dash.cloudflare.com/).
  2. Select **Email security**.
  3. Select **Policies & rules**, then go to **Inbound** > **Blocked senders**.
  4. On the **Blocked senders** page, select **Add a sender**.
  5. Select the **Input method** : Choose between **Manual input** , and **Upload blocked sender list** : 
     * **Manual input** : 
       * **Sender type** : 
         * **Email addresses** : Must be a valid email.
         * **IP addresses** : Can only be IPv4. IPv6 and CIDR are invalid entries.
         * **Domains** : Must be a valid domain.
       * **Regular expressions** : Must be valid Java expressions. Regular expressions are matched with fields related to the sender email address (envelope from, header from, reply-to), the originating IP address, and the server name for the email. For example, you can enter `.*@domain\.com` to exempt any email address that ends with `domain.com`.
       * **Expires at** : This selection is optional. After the selected date, Email Security no longer applies the policy. Email Security deletes expired policies after 90 days.
       * **Notes** : Provide additional information about the blocked sender policy.
     * **Upload blocked sender list** : Upload a file that follows the CSV upload format.
  6. (Optional) Set an expiration date for the policy. 
     * After the selected date passes, the policy expires and no longer applies.
     * The expiration option is available to all Email security customers, regardless of plan.
  7. Select **Save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Email Security: Write** permission.

  1. Add the blocked sender with [`cf email-security block-senders create`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-block-senders-create):
         
         cf email-security block-senders create \
           --pattern "attacker@example.com" \
           --pattern-type EMAIL \
           --is-regex false \
           --expires-at 2027-12-31T23:59:59Z \
           --comments "Repeated phishing sender"

     * `--pattern-type`: The **Sender type**. Use `EMAIL`, `DOMAIN`, or `IP`.
     * `--is-regex`: Set to `true` if `--pattern` is a regular expression. Required.
     * `--expires-at`: (Optional) **Expires at** , as an RFC 3339 timestamp in the future.
     * `--comments`: (Optional) **Notes**.
  2. Note the `id` in the output. You need it to edit or delete the blocked sender.




To add many blocked senders at once, as you would with a CSV upload, use [`cf email-security block-senders bulk-apply`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-block-senders-bulk-apply). `--posts` takes a JSON array of blocked senders with the same fields as `create`, in `snake_case`. `bulk-apply` also requires `--patches`, `--puts`, and `--deletes`, so pass an empty array for each one you do not use:
    
    
    cf email-security block-senders bulk-apply \
      --posts "$(cat blocked-senders.json)" \
      --patches '[]' \
      --puts '[]' \
      --deletes '[]'

### CSV uploads

You can upload a file no larger than 150 KB. The file can only contain `Blocked Sender`, `Blocked Sender Type`, `Is Regex`, `Expires at` and `Notes` fields. The first row must be a header row.

`Expires at` is optional. Leave it blank or enter a future date in `YYYY-MM-DD` format. You cannot use today's date. Email Security sets expiration to 23:59:59.999 on the selected date.

An example file would look like this:
    
    
    Blocked Sender, Blocked Sender Type, Is Regex, Expires at, Notes
    john.smith@gmail.com, EMAIL, false, 2036-12-31, John Smith
    example.com, DOMAIN, false, 2036-12-31, Melanie Turner

## Export blocked senders

To export all blocked senders:

  1. On the **Blocked senders** page, select **Sender**. Selecting **Sender** will select all blocked senders.
  2. Select **Export to CSV**.



To export specific blocked senders:

  1. On the **Blocked senders** page, select **Value(s)**. Select the blocked senders you want to export.
  2. Select **Export to CSV**.



To list your blocked senders, run [`cf email-security block-senders list`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-block-senders-list):
    
    
    cf email-security block-senders list --per-page 1000

To filter the list, add options such as `--pattern-type DOMAIN` or `--search "<TERM>"`. `cf` returns blocked senders as JSON. It does not export them to CSV.

## Edit a blocked sender

To edit a blocked sender:

  1. On the **Blocked senders** page, select the blocked sender you want to edit.
  2. Select the three dots > **Edit**.
  3. Edit the blocked sender.
  4. Select **Save**.



  1. Find the ID of the blocked sender:
         
         cf email-security block-senders list --search "<PATTERN>"

  2. Update the blocked sender with [`cf email-security block-senders edit`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-block-senders-edit). Pass only the options you want to change:
         
         cf email-security block-senders edit <PATTERN_ID> \
           --expires-at 2028-06-30T23:59:59Z \
           --comments "Updated notes"




## Delete a blocked sender

To delete a blocked sender:

  1. On the **Blocked senders** page, select the blocked sender you want to delete.
  2. Select the three dots > **Delete**.
  3. On the pop up message, select **Delete**.



To delete multiple blocked senders at once:

  1. On the **Blocked senders** page, select the senders you want to delete.
  2. Select **Action**
  3. Select **Delete**.



To delete a blocked sender, run [`cf email-security block-senders delete`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-block-senders-delete):
    
    
    cf email-security block-senders delete <PATTERN_ID>

To delete multiple blocked senders at once, list their IDs in `--deletes`:
    
    
    cf email-security block-senders bulk-apply \
      --deletes '[{"id":"<PATTERN_ID_1>"},{"id":"<PATTERN_ID_2>"}]' \
      --posts '[]' \
      --patches '[]' \
      --puts '[]'

[PreviousTrusted domains](https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/trusted-domains/)[NextBlocked content](https://developers.cloudflare.com/cloudflare-one/email-security/policies/inbound/blocked-content/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/policies/inbound/blocked-senders.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
