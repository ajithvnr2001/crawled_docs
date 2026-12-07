---
url: https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/
title: Manage Access policies \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-07T11:11:04.352543+00:00
---

# Manage Access policies · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/access-controls/policies/policy-management/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Access controls](https://developers.cloudflare.com/cloudflare-one/access-controls/)

  4. /[Policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
  5. /Manage Access policies



# Manage Access policies

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCreate a policyEdit a policyDelete a policyTest your policies Test a single policy Test all policies in an applicationLegacy policies Migrate to reusable policies Convert a legacy policy

Access policies define the users who can log in to your Access applications. You can create, edit, or delete policies at any time and reuse policies across multiple applications.

## Create a policy

To create a reusable Access policy:

  1. In [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Policies**.
  2. Select **Add a policy**.
  3. Enter a **Policy name**.
  4. Choose an [**Action**](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#actions) for the policy.
  5. Choose a [**Session duration**](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/) for the policy.
  6. Configure as many [**Rules**](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#rule-types) as needed.
  7. (Optional) Configure additional settings for users who match this policy: 
     * [Isolate application](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/isolate-application/).
     * [Purpose justification](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/require-purpose-justification/)
     * [Temporary authentication](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/temporary-auth/)
     * [Independent MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/#independent-mfa)
  8. Select **Save**.



Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Access: Apps and Policies Write** permission.

  1. Create the policy with [`cf zero-trust access policies create`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-policies-create):
         
         cf zero-trust access policies create \
           --name "Allow employees" \
           --decision allow \
           --session-duration 24h \
           --include '[{"email_domain":{"domain":"example.com"}}]' \
           --require '[{"geo":{"country_code":"US"}}]'

     * `--decision`: The [action](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#actions) for the policy: `allow`, `deny` (**Block**), `bypass`, or `non_identity` (**Service Auth**).
     * `--include`, `--exclude`, `--require`: The policy [rules](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#rule-types), each as a JSON array of [selectors](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/#selectors). To read rules from a file, pass `@path/to/rules.json`. To find the JSON for a selector, build a rule in the dashboard and run `cf zero-trust access policies get <POLICY_ID>`.
     * `--session-duration`: The [policy session duration](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/#policy-session-duration), for example `30m` or `24h`.
     * (Optional) Additional settings: `--isolation-required` ([Isolate application](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/isolate-application/)), `--purpose-justification-required` and `--purpose-justification-prompt` ([Purpose justification](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/require-purpose-justification/)), `--approval-required` and `--approval-groups` ([Temporary authentication](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/temporary-auth/)), and the `--mfa-config-*` options ([Independent MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/mfa-requirements/#independent-mfa)).
  2. Note the `id` in the output. To add the policy to an application, include the ID in the application's `policies` array, for example `"policies": [{ "id": "<POLICY_ID>", "precedence": 1 }]`, and run `cf zero-trust access applications update`.




You can now add this policy to an [Access application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/).

## Edit a policy

To make changes to an existing Access policy:

  1. In [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Policies**.
  2. Locate the policy you want to update and select **Edit**.
  3. Once you have made the necessary changes, select **Save**.



[`cf zero-trust access policies update`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-policies-update) replaces the whole policy. Options that you omit, such as `--session-duration`, are cleared.

  1. Get the current settings of the policy:
         
         cf zero-trust access policies get <POLICY_ID>

  2. Update the policy with its current `name`, `decision`, rules, and other settings, along with your changes:
         
         cf zero-trust access policies update <POLICY_ID> \
           --name "Allow employees" \
           --decision allow \
           --session-duration 24h \
           --include '[{"email_domain":{"domain":"example.com"}}]'




The updated policy is now in effect for all associated Access applications.

## Delete a policy

To delete a reusable Access policy:

  1. In [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Policies** and locate the policy you want to delete.
  2. If the policy is used by an application, remove the policy from all associated applications.
  3. Select **Delete**.
  4. A pop-up message will ask you to confirm your decision to delete the policy. Select **Delete**.



  1. Check the `app_count` of the policy. If the value is greater than `0`, remove the policy from the `policies` array of each application that uses it:
         
         cf zero-trust access policies get <POLICY_ID>

  2. Delete the policy with [`cf zero-trust access policies delete`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-policies-delete):
         
         cf zero-trust access policies delete <POLICY_ID> --force




## Test your policies

You can test your Access policies against all existing user identities in your Zero Trust organization. For the policy tester to work, users must have logged into the [App Launcher](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/app-launcher/) or any other Access application at some point in time.

Cloudflare will use the most recent device that was authenticated with Access to test your policies.

### Test a single policy

The Access policy builder allows you to test your rules before saving any changes.

To test an individual Access policy:

  1. In [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Policies**.
  2. Locate the policy you want to test and select **Edit**.
  3. Go to **Policy tester** and select **Test policies**.



  1. Start a policy test with [`cf zero-trust access applications policy-tests create`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-applications-policy-tests-create):
         
         cf zero-trust access applications policy-tests create --body '{"policies":["<POLICY_ID>"]}'

To test changes before you save them, replace the policy ID with a full policy object, for example `{"policies":[{"decision":"allow","include":[{"email_domain":{"domain":"example.com"}}]}]}`.

  2. Note the `id` in the output and get the results:
         
         cf zero-trust access applications policy-tests get <POLICY_TEST_ID>

The output includes the number and percentage of users who are approved or blocked. When `status` is `complete`, all users have been processed.

  3. (Optional) List the users who were approved or blocked:
         
         cf zero-trust access applications policy-tests users list --policy-test-id <POLICY_TEST_ID> --status fail

Use `--status success` for approved users and `--status fail` for blocked users.




The policy tester reports the percentage of active users who are allowed or denied access to an application based on this policy. You can expand the test results to view a list of allowed or blocked users.

### Test all policies in an application

You can test your Access application policies against your user population before deploying changes to your users. After saving your changes, you can also perform a more detailed policy test for a specific user.

To test if users have access to an application:

  1. In [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/), go to **Zero Trust** > **Access controls** > **Applications**.

  2. Locate the application you want to test and select **Edit**.

  3. Go to **Policies** > **Policy tester**.

  4. To test all active users in your organization, select **Test policies**.

The policy tester reports the percentage of users who are allowed or denied access to this application based on all configured policies. You can expand the test results to view a list of allowed or blocked users.

  5. To perform a detailed test on a single user:

a. If you made any changes to your policies, first save the application.

b. Select **testing a single user**.

c. Enter their email address and select **Test policies**.

The single user test results will show:

     * Whether the user is allowed or denied access to this application based on all configured policies.
     * The user's identity from their most recent Access login attempt.
     * Whether the user matches individual Allow, Block, or Bypass policies.



  1. Get the IDs of the policies on the application:
         
         cf zero-trust access applications get <APP_ID>

  2. Start a policy test with all of the policy IDs from the `policies` array:
         
         cf zero-trust access applications policy-tests create --body '{"policies":["<POLICY_ID_1>","<POLICY_ID_2>"]}'

  3. Get the results with `cf zero-trust access applications policy-tests get <POLICY_TEST_ID>`, as described in Test a single policy.




`cf` does not yet support testing a single user against an application. Use the dashboard.

## Legacy policies

Legacy policies are scoped to a specific application and cannot be added to newly created Access applications.

### Migrate to reusable policies

To migrate legacy policies to reusable policies:

  1. Create a reusable policy that will replace the legacy policy.
  2. Go to the Access application associated with the legacy policy.
  3. Add the reusable policy to the application and remove the legacy policy. Removing the legacy policy from the application also deletes it.
  4. Repeat these steps for each legacy policy. If you have duplicate legacy policies, you can replace them with a single reusable policy.



### Convert a legacy policy

You can use `cf` or the API to convert a legacy policy into a reusable policy.

Run [`cf zero-trust access applications policies make-reusable`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#cf-zero-trust-access-applications-policies-make-reusable) with the ID of the legacy policy and its application:
    
    
    cf zero-trust access applications policies make-reusable <POLICY_ID> --app-id <APP_ID>

Infrastructure applications do not support reusable policies, so you cannot convert their policies.

To convert a legacy policy, make a `PUT` request with an empty request body:

Required API token permissions

At least one of the following [token permissions](https://developers.cloudflare.com/fundamentals/api/reference/permissions/) is required:

  * `Individual Access Policy Admin`
  * `Access: Policies Write`
  * `Zero Trust Write`
  * `Access: Apps and Policies Write`

Convert an Access application policy to a reusable policybash
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/apps/$APP_ID/policies/$POLICY_ID/make_reusable" \
    	--request PUT \
    	--header "Authorization: Bearer $CLOUDFLARE_API_TOKEN"

The policy is now removed from the applications endpoint (`/access/apps/$APP_ID/policies`) and managed using the [reusable policies endpoints](https://developers.cloudflare.com/api/resources/zero_trust/subresources/access/subresources/policies/)(`/access/policies/$POLICY_ID`).

[PreviousCommon policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/common-policies/)[NextRule groups](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/groups/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/access-controls/policies/policy-management.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
