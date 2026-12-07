---
url: https://developers.cloudflare.com/cloudflare-one/access-controls/policies/temporary-auth/
title: Temporary authentication \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-07T11:11:03.927073+00:00
---

# Temporary authentication · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/access-controls/policies/temporary-auth/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Access controls](https://developers.cloudflare.com/cloudflare-one/access-controls/)

  4. /[Policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
  5. /Temporary authentication



# Temporary authentication

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewSet up temporary authenticationTemporary authentication requestsReview temporary authentication logs

With Cloudflare Access, you can require that users obtain approval before they can access a specific self-hosted application or SaaS application. The administrator will receive an email notification to approve or deny the request. Unlike a typical Allow policy, the user will have to request access at the end of each session. This allows you to define the users who should have persistent access and those who must request temporary access.

## Set up temporary authentication

  1. In the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Applications**.
  2. Choose a **Self-hosted** or **SaaS** application and select **Edit**.
  3. Choose an **Allow** policy and select **Edit**.
  4. Under **Additional settings** , turn on [**Purpose justification**](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/require-purpose-justification/).
  5. Turn on **Temporary authentication**.
  6. Enter the **Email addresses of the approvers**. 

Note

Your approvers must be authenticated by Access. If they do not have an active session, Access will verify their identity against your [App Launcher Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/).

  7. Save the policy.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Apps and Policies Write** permission.

  1. Get the current settings of the Allow policy:
         
         cf zero-trust access policies get <POLICY_ID>

  2. Update the policy with [`cf zero-trust access policies update`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-policies-update). Pass the policy's current name, decision, rules, and other settings, because the update replaces the whole policy:
         
         cf zero-trust access policies update <POLICY_ID> \
           --name "Temporary access" \
           --decision allow \
           --include '[{"email_domain":{"domain":"example.com"}}]' \
           --purpose-justification-required true \
           --approval-required true \
           --approval-groups '[{"approvals_needed":1,"email_addresses":["approver@example.com"]}]'

     * `--approval-required`: Corresponds to **Temporary authentication**. Requires `--purpose-justification-required true`.
     * `--approval-groups`: The **Email addresses of the approvers** , and how many approvals are needed.

The policy cannot be attached to a bookmark application.




Temporary authentication is now enabled for users who match this policy. You can optionally add a second **Allow** policy for users who should have persistent access. Be sure the policy order is set to allow persistent users through.

## Temporary authentication requests

When a user accesses the application, they will be prompted to enter a purpose justification and submit an access request. The request is automatically emailed to approvers. Alternatively, the user can manually present the approval link to approvers. ![Temporary authentication request page shown to users](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1207,height=1055,format=webp/_astro/temp-auth-request.WnwXx8ul.png)

Approvers will receive a request similar to the example below. The approver can then grant access for a set amount of time, up to a maximum of 24 hours.

![Temporary authentication approval page shown to administrators](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1233,height=1252,format=webp/_astro/temp-auth-approval.D0-hjStz.png)

## Review temporary authentication logs

Temporary authentication requests have separate logs from Access authentication events. The just-in-time (JIT) request logs include the requester, application, purpose justification, request status, expiration time, approval count, and approver email addresses.

To list requests across your account, send a `GET` request to the JIT request logs endpoint. You can filter the results by `status`, `search`, `since`, and `until`, and use `page` and `per_page` for pagination. Valid status values are `PENDING`, `APPROVED`, `DENIED`, and `CANCELED`.
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/%7Baccount_id%7D/access/logs/jit_requests?status=APPROVED&page=1&per_page=25" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

To review one request's lifecycle, use its `knock_request_id`. The response lists events in chronological order, including request creation, approver decisions, cancellation, approval completion, and successful login.
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/%7Baccount_id%7D/access/logs/jit_requests/%7Bknock_request_id%7D" \
    	--request GET \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

[PreviousEnforce MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/)[NextMCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/access-controls/policies/temporary-auth.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
