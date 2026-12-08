---
url: https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/scim-logs/
title: SCIM provisioning logs \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:58:23.149493+00:00
---

# SCIM provisioning logs · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/scim-logs/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

[Insights](https://developers.cloudflare.com/cloudflare-one/insights/)[Logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/)

  4. /[Dashboard logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/)
  5. /SCIM provisioning logs



# SCIM provisioning logs

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewView SCIM logsLog fields

SCIM (System for Cross-domain Identity Management) activity logs allow administrators to audit how [SCIM provisioning](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/scim/) events in an identity provider (such as create, update, and delete) affect a user's identity and group membership in Zero Trust. You can compare your Zero Trust SCIM logs with your identity provider's SCIM logs to track how identity data is shared between the two services and pinpoint the source of any provisioning errors.

## View SCIM logs

For an overview of SCIM events across all users, log in to the [Cloudflare dashboard ↗︎](https://dash.cloudflare.com/) and go to **Zero Trust** > **Insights** > **Logs** > **SCIM provisioning logs**. This page lists the inbound SCIM requests that your identity providers have sent to Cloudflare. You can select an individual request to view more details about the SCIM operation.

To list SCIM requests with the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/), run `cf zero-trust access logs scim updates list` with the ID of the SCIM-enabled identity provider:
    
    
    cf zero-trust access logs scim updates list \
      --idp-id <IDP_ID> \
      --since 2026-01-01T00:00:00Z \
      --limit 25

To filter the requests, add options such as `--status FAILURE`, `--resource-type USER`, `--request-method PATCH`, or `--resource-user-email user@example.com`. To find the identity provider ID, run `cf zero-trust identity-providers list`.

To investigate how SCIM events impacted a specific user, go to their [User Registry identity](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/users/). View their last seen identity and group memberships, and track how their identity has changed over time.

Note

New users must first [register the Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/deployment/manual-deployment/) or authenticate to an Access application before SCIM provisioning can begin.

## Log fields

SCIM provisioning logs show the following information for each inbound SCIM request:

  * **IdP name** : Name of the identity provider that sent the request
  * **Timestamp** : Date and time of the request
  * **Action** : HTTP request method (`POST`, `PUT`, `PATCH`, `DELETE`). `POST` indicates a resource was created, `PUT` indicates a full resource replacement, `PATCH` indicates a partial update, and `DELETE` indicates a resource was removed.
  * **User email** : User who received the SCIM identity update
  * **Group name** : Group that received the SCIM identity update
  * **Resource type** : Whether the request modified a group or a user (`GROUP` or `USER`)
  * **CF resource ID** : Persistent identifier for the user or group created by Cloudflare SCIM. Use this ID to look up the resource in Zero Trust.
  * **IDP resource ID** : Identifier for the user or group provided by the identity provider. Use this ID to match the log entry with the corresponding record in your identity provider.
  * **Outcome** : Whether the SCIM request was applied successfully (`SUCCESS` or `ERROR`)
  * **Request body** : HTTP request body containing the data that was added, modified, or removed
  * **JSON log** : SCIM request log in JSON format



[PreviousSSH command logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/ssh-command-logs/)[NextPosture logs](https://developers.cloudflare.com/cloudflare-one/insights/logs/dashboard-logs/posture-logs/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/insights/logs/dashboard-logs/scim-logs.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
