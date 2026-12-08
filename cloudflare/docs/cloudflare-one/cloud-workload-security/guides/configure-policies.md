---
url: https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/guides/configure-policies/
title: Configure policies \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:25.782047+00:00
---

# Configure policies · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/guides/configure-policies/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Cloud Workload Security](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/)

  4. /[Guides](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/guides/)
  5. /Configure policies



# Configure policies

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCreate a workloadCreate a policyCreate a policy setAttach the set to a deployment Default mode and enforcement

Use workloads to select requests and policies to check them. Group policies in a policy set, then attach that set to a deployment.

You need access to manage Cloud Workload Security in your account. Before attaching a policy set, [create a deployment](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/get-started/#create-a-deployment). To connect a proxy, follow [Get started](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/get-started/).

## Create a workload

A workload is a reusable request filter. For example, you can group requests to the Cloudflare API.

Use separate workloads to [target security profiles for production and non-production environments](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/#target-security-profiles-with-workloads). Include each workload in the policy set for that environment.

  1. In the Cloudflare dashboard, select your account and go to **Cloud Workload Security** > **Workloads**.

[ Go to **Workloads** ↗ ](https://dash.cloudflare.com/?to=/:account/one/cloud-workload-security/workloads)
  2. Select **Add workload** and enter a **Workload name**.

  3. In **Filters** , select **Wirefilter** and enter a filter. This example matches Cloudflare API requests:
         
         application.name == "Cloudflare"

You can also use **Visual Builder** to select fields, operators, and values. Select an application before selecting its service or operation.

  4. Select **Add workload** to save the workload.




Install the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/) and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Cloud Workload Security Write** permission.

  1. Create the workload with [`cf zero-trust cws workloads create`](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/cli-commands/#cf-zero-trust-cws-workloads-create):
         
         cf zero-trust cws workloads create \
           --name "cloudflare-api" \
           --filter 'application.name == "Cloudflare"'

     * `--filter`: The Wirefilter expression that selects requests.
     * `--description`: (Optional) A description of the workload.
  2. Note the `id` in the output. You need it to include or exclude the workload in a policy set.




## Create a policy

Both **Filters** and **Rego source** are required.

A policy filter selects the requests that run its Rego check. The Rego source must declare a package under `policy.` and a Boolean rule named `valid`.

  1. In the Cloudflare dashboard, go to **Cloud Workload Security** > **Policies**.

[ Go to **Policies** ↗ ](https://dash.cloudflare.com/?to=/:account/one/cloud-workload-security/policies)
  2. Select **Add policy** and enter a **Policy name**.

  3. In **Filters** , select **Wirefilter** and enter the request scope. This example selects R2 API requests:
         
         application.name == "Cloudflare" and application.service == "r2"

  4. In **Rego source** , enter the check. This example permits only `GET` requests within the selected scope:

Rego sourcetxt
         
         package policy.r2_read_only
         
         default valid := false
         
         valid if {
           input.http.request.method == "GET"
         }

Use `input.http.request.body` to inspect parsed request content. For a request-body example, refer to the [R2 public-access guardrail](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/get-started/#create-the-guardrail-policy).

  5. Select **Add policy** to save the policy. Correct any filter or Rego errors before continuing.




  1. Save the Rego source to a file:

r2-read-only.regotxt
         
         package policy.r2_read_only
         
         default valid := false
         
         valid if {
           input.http.request.method == "GET"
         }

  2. Create the policy with [`cf zero-trust cws policies create`](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/cli-commands/#cf-zero-trust-cws-policies-create):
         
         cf zero-trust cws policies create \
           --name "r2-read-only" \
           --filter 'application.name == "Cloudflare" and application.service == "r2"' \
           --rego-source @r2-read-only.rego \
           --entrypoint valid

     * `--filter`: The Wirefilter expression that selects the requests that run the Rego check.
     * `--rego-source`: The Rego source, or `@` followed by the path to a file.
     * `--entrypoint`: The rule that determines whether a request passes. Use `valid`. Required.
  3. Note the `id` in the output. You need it to add the policy to a policy set.




## Create a policy set

A policy set groups policies and their workload scope. A request must match an included workload and must not match an excluded workload. Without included workloads, the set has no inclusion restriction.

  1. In the Cloudflare dashboard, go to **Cloud Workload Security** > **Policy sets**.

[ Go to **Policy sets** ↗ ](https://dash.cloudflare.com/?to=/:account/one/cloud-workload-security/policy-sets)
  2. Select **Add policy set** and enter a **Policy set name**.

  3. In **Workloads** , select **Attach workload** , choose the workloads to include, and confirm the selection. To omit a group of requests, select **Exclude workload**.

  4. In **Policies** , select **Attach policy** , choose the policies, and select **Attach policies**.

  5. For each policy, turn on **Enforce** to block requests that fail its check. Turn it off to evaluate the policy without blocking on its result.

  6. Select **Add policy set** to save the set.




The policy filter still applies within the policy set's workload scope. A workload match does not bypass a policy filter.

  1. Create a JSON file that lists the policies and whether each one is enforced:

policies.jsonjson
         
         [
         	{ "policy_id": "<POLICY_ID_1>", "enforce": true },
         	{ "policy_id": "<POLICY_ID_2>", "enforce": false }
         ]

`enforce` corresponds to **Enforce**. Set it to `false` to evaluate the policy without blocking on its result.

  2. Create the policy set with [`cf zero-trust cws policy-sets create`](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/cli-commands/#cf-zero-trust-cws-policy-sets-create):
         
         cf zero-trust cws policy-sets create \
           --name "r2-guardrails" \
           --policies @policies.json \
           --include-workload-ids <WORKLOAD_ID>

     * `--include-workload-ids`: (Optional) The workloads to include. If you omit this option, the set has no inclusion restriction.
     * `--exclude-workload-ids`: (Optional) The workloads to exclude.
  3. Note the `id` in the output. You need it to attach the policy set to a deployment.




## Attach the set to a deployment

  1. In the Cloudflare dashboard, go to **Cloud Workload Security** > **Deployments** and open the deployment.

[ Go to **Deployments** ↗ ](https://dash.cloudflare.com/?to=/:account/one/cloud-workload-security/deployments)
  2. In **Policy sets** , select **Attach policy set** , choose the set, and select **Attach policy sets**.

  3. In **Deployment settings** , choose a **Default mode**. _Default allow_ permits requests outside every policy's request scope. _Default block_ blocks those requests.

  4. Select **Save**. Allow a configuration refresh interval before testing through the proxy.




[`cf zero-trust cws deployments update`](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/cli-commands/#cf-zero-trust-cws-deployments-update) replaces the whole deployment, so you must pass its current settings along with your changes.

  1. Get the current settings of the deployment:
         
         cf zero-trust cws deployments get <DEPLOYMENT_ID>

  2. Update the deployment with its current values from step 1, and list every policy set to attach in `--policy-set-ids`:
         
         cf zero-trust cws deployments update <DEPLOYMENT_ID> \
           --name "<NAME>" \
           --description "<DESCRIPTION>" \
           --policy-set-ids <EXISTING_POLICY_SET_ID> <POLICY_SET_ID> \
           --default-mode <DEFAULT_MODE> \
           --basic-auth-credential-ids <CREDENTIAL_ID> \
           --domain-acl-id <DOMAIN_ACL_ID> \
           --on-error-action <ON_ERROR_ACTION> \
           --rego-raise-error <REGO_RAISE_ERROR> \
           --tags '{"<KEY>":"<VALUE>"}'

     * `--default-mode`: **Default mode**. `ALLOW` permits requests outside every policy's request scope. `BLOCK` blocks them.
     * `--basic-auth-credential-ids`: Required. List the IDs of the Basic Auth credentials to keep, or pass the option without a value for none.
     * `--domain-acl-id`, `--description`, and `--tags`: Omit only if the deployment does not have them. Omitted values are cleared.
     * `--on-error-action` and `--rego-raise-error`: If you omit them, they reset to `BLOCK` and `true`.
  3. Allow a configuration refresh interval before testing through the proxy.




### Default mode and enforcement

A policy matches when its policy set's workload scope and its filter both match. The deployment default mode applies when no policy matches. A `false` Rego result is a failed check, not an unmatched request.

For example, a matching policy with **Enforce** off does not block a `false` result, even with _Default block_. Another enforcing policy can still block the request.

Send one request that passes your policy and one that fails it. Confirm the failing request returns a CWS block response when **Enforce** is on.

To change an existing resource, open it from its list and select **Save** after editing. Changes to a policy or policy set affect deployments that reference it.

[PreviousOverview](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/guides/)[NextManage traffic scope](https://developers.cloudflare.com/cloudflare-one/cloud-workload-security/guides/manage-traffic-scope/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/cloud-workload-security/guides/configure-policies.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
