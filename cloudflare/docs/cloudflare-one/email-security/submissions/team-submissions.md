---
url: https://developers.cloudflare.com/cloudflare-one/email-security/submissions/team-submissions/
title: Team submissions \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:11.763320+00:00
---

# Team submissions · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/email-security/submissions/team-submissions/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Email security](https://developers.cloudflare.com/cloudflare-one/email-security/)

  4. /[Submissions](https://developers.cloudflare.com/cloudflare-one/email-security/submissions/)
  5. /Team submissions



# Team submissions

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewView team submissionsFilter team submissionsView submission details

Team submissions are the emails your security team submitted for submission. All team submissions receive a human review by Cloudflare.

## View team submissions

To view team submissions:

  1. Log in to [Cloudflare One ↗︎](https://one.dash.cloudflare.com/).
  2. Select **Email security** > **Submissions**.
  3. Select **Team submissions**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Email Security: Read** permission.

To list team submissions, run [`cf email-security submissions list`](https://developers.cloudflare.com/cloudflare-one/email-security/cli-commands/#cf-email-security-submissions-list) with `--type TEAM`:
    
    
    cf email-security submissions list --type TEAM --start 2026-01-01T00:00:00Z

To filter the list, add any of the following options:

  * `--start` and `--end`: **Date Range** , as ISO 8601 timestamps in UTC. Defaults to the last 30 days.
  * `--original-disposition`: **Original disposition**.
  * `--requested-disposition`: **Submitted as**.
  * `--outcome-disposition`: **Final disposition**.
  * `--status escalated`: Submissions that have been escalated.



Dispositions use the values `MALICIOUS`, `SUSPICIOUS`, `SPOOF`, `SPAM`, `BULK`, and `NONE` (clean).

## Filter team submissions

Select among the following filters:

  * **Date Range** : You can select a date range from the last 7, last 30, and last 90 days.
  * **Original disposition** : Select among the [available values](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/#available-values).
  * **Submitted as** : Select among the [available values](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/#available-values).
  * **Final disposition** : Select among the [available values](https://developers.cloudflare.com/cloudflare-one/email-security/reference/dispositions-and-attributes/#available-values).
  * **Escalation** : Filter by team submissions that have been escalated or not. Select among `Yes`, `No`, or `All`.



Once you have selected all the filters, select **Apply filters**.

The dashboard will populate the table with the list of emails your security team submitted for submission, including a **Submission ID** , and the **Email subject**.

## View submission details

To gain more details on a specific submission:

  1. Go to the submission you want to have more details for.
  2. Select the three dots > select among **View more** , **View email message** and **View similar details**.



[PreviousOverview](https://developers.cloudflare.com/cloudflare-one/email-security/submissions/)[NextUser submissions](https://developers.cloudflare.com/cloudflare-one/email-security/submissions/user-submissions/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/email-security/submissions/team-submissions.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
