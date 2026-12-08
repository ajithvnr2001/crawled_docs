---
url: https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/configure-link-actions/
title: Configure link actions \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:12.228571+00:00
---

# Configure link actions · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/configure-link-actions/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)Settings

  4. /Detection settings
  5. /Configure link actions



# Configure link actions

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewLink actions settingsAdd patterns for URLs

You can configure how Email security handles links in emails.

Note

You can only configure link actions if you deploy Email security via [MX/Inline](https://developers.cloudflare.com/cloudflare-one/email-security/setup/pre-delivery-deployment/mx-inline-deployment/).

To configure link actions:

  1. Log in to [Cloudflare One ↗︎](https://one.dash.cloudflare.com/).
  2. Select **Email security**.
  3. Select **Settings** > **Link actions** > **View**.



You can configure **Link actions settings** , or **URL rewrite ignore patterns**.

## Link actions settings

To configure link actions, select **Configure**.

The dashboard will display **Open links evaluated as suspicious in a remote browser (Recommended)**. This option is turned on by default. Email security will also allow you to select message dispositions to open all the links for dispositioned emails in a remote browser.

Select one or more disposition, then select **Save**.

If **Open links evaluated as suspicious in a remote browser (Recommended)** is turned off, you can select **URL defang** or **No action** on each disposition. Select **Save** once you have completed the configuration.

When opening links, Email security will not allow you to:

  * [Copy (from remote to client)](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)
  * [Paste (from client to remote)](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)
  * Use [keyboard](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)
  * [Print](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)
  * [Download files](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)
  * [Uploads files](https://developers.cloudflare.com/cloudflare-one/remote-browser-isolation/isolation-policies/)



## Add patterns for URLs

You can add patterns for URLs that should be rewritten.

  1. Under **URL rewrite ignore patterns** , select **Add a pattern**.
  2. Enter a valid IP, URL, or regular expression. You can enter up to 512 characters.
  3. Select **Save**.



To edit a pattern, go to the pattern you want to edit, select the three dots, then **Edit**. Once you have finished modifying the URL pattern, select **Save**.

To delete a pattern, go to the pattern you want to delete, select the three dots, then **Delete**.

Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Email Security: Write** permission.

  1. Add the pattern with [`cf email-security url-ignore-patterns create`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-url-ignore-patterns-create):
         
         cf email-security url-ignore-patterns create \
           --pattern '.*\.example\.com' \
           --comments "Internal links"

     * `--pattern`: A valid IP, URL, or regular expression, up to 512 characters.
     * `--comments`: (Optional) A note that describes why the pattern is ignored.
  2. Note the `id` in the output. You need it to edit or delete the pattern.




To edit a pattern, run [`cf email-security url-ignore-patterns edit`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-url-ignore-patterns-edit) with the options you want to change:
    
    
    cf email-security url-ignore-patterns edit <PATTERN_ID> --pattern '.*\.example\.net'

To delete a pattern, run [`cf email-security url-ignore-patterns delete`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-url-ignore-patterns-delete):
    
    
    cf email-security url-ignore-patterns delete <PATTERN_ID>

To find a pattern ID, run `cf email-security url-ignore-patterns list`.

[PreviousAuto-move events](https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/auto-moves/)[NextConfigure text add-ons](https://developers.cloudflare.com/cloudflare-one/email-security/settings/detection-settings/configure-text-add-ons/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/settings/detection-settings/configure-link-actions.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
