---
url: https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/cli-commands/
title: User CLI commands \u00b7 Cloudflare One docs
method: scrapling+scrapegraph
fetched_at: 2026-12-07T11:11:02.744059+00:00
---

# User CLI commands · Cloudflare One docs

> Source: https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/cli-commands/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare One](https://developers.cloudflare.com/cloudflare-one/)
  3. /…

Team and resources

  4. /[Users](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/)
  5. /User CLI commands



# User CLI commands

Last updated Dec 7, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

Overviewzero-trust risk-scoringzero-trust risk-scoring summaryzero-trust risk-scoring event-clusterszero-trust risk-scoring behaviourszero-trust risk-scoring integrationszero-trust users

Use the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/) to manage user [risk scores](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/) and user authenticators. To get started, install `cf` and sign in with `cf auth login`, or set `CLOUDFLARE_API_TOKEN` to an API token with **Zero Trust Read** permission (or **Zero Trust Write** to make changes). Commands that return user risk scores, such as `risk-scoring get` and `risk-scoring summary get`, require **Zero Trust: PII Read**.

To list users, review their sessions and last seen identity, or revoke their sessions, use [`cf zero-trust access users`](https://developers.cloudflare.com/cloudflare-one/access-controls/cli-commands/#zero-trust-access-users).

Note

`cf zero-trust risk-scoring` and `cf zero-trust users` commands operate on remote Cloudflare resources only (`--local` is not supported).

  * Risk behaviors are account-wide settings. `behaviours update` and `behaviours single update` change how Cloudflare One scores every user in your account.
  * To change only a behavior's risk level with `behaviours single update`, pass its current `enabled` value.
  * `cf` does not yet support removing users from seats. Use the dashboard or the API.
  * Pass `-f` (`--force`) to `reset` and `delete` commands to skip the confirmation prompt in scripts, CI, or coding agents.



## `zero-trust risk-scoring`

Get a user's [risk score](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/#user-risk-scoring) and the risk events behind it, or [reset a user's risk score](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/#clear-a-users-risk-score).

### `zero-trust risk-scoring get`

Gets the risk level, the last reset time, and the risk events of one user. The server reads risk events from at most 180 days before the current time, and after the last reset of the user. Returns 404 when the request reaches a server outside of the configured region of the account.
    
    
    cf zero-trust risk-scoring get <user-id> [options]

  * `<USER-ID>``string` required

User ID (UUID v4).

  * `--timestamp-between``string`

Time range as <start_seconds>:<end_seconds> in Unix epoch seconds. The start must be before the end.

  * `--time-zone``string`

IANA time zone name. The server validates the value. The value does not change the response.

  * `--page``number`

Page number, starting at 1.

  * `--per-page``number`

Number of results per page. The server uses 100 for a larger value.

  * `--order-by``"timestamp" | "risk_level"`

Field to sort the events by.

  * `--direction``"asc" | "desc"`

Sort direction.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring reset`

Resets the risk score of one user. Risk events before the reset do not count toward the score of the user.
    
    
    cf zero-trust risk-scoring reset <user-id>

  * `<USER-ID>``string` required

User ID (UUID v4).

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




## `zero-trust risk-scoring summary`

List the users with a risk score, with their highest risk level and number of risk events.

### `zero-trust risk-scoring summary get`

Gets the users in an account that have risk events, with the highest risk level, the event count, and the time of the last event for each user. The server reads risk events from at most 180 days before the current time, and after the last reset of each user. Returns 404 when the request reaches a server outside of the configured region of the account.
    
    
    cf zero-trust risk-scoring summary get [options]

  * `--page``number`

Page number, starting at 1.

  * `--per-page``number`

Number of results per page. The server uses 100 for a larger value.

  * `--order-by``"last_event" | "event_count" | "max_risk_level"`

Field to sort the users by.

  * `--direction``"asc" | "desc"`

Sort direction.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `zero-trust risk-scoring event-clusters`

List a user's risk events grouped by day and behavior.

### `zero-trust risk-scoring event-clusters list`

Lists the risk events of one user, grouped by calendar day in the requested time zone. Each cluster contains at most 25 events, oldest first. The time range is at most 30 days. The server reads risk events from at most 180 days before the current time. Returns 404 when the request reaches a server outside of the configured region of the account.
    
    
    cf zero-trust risk-scoring event-clusters list [options]

  * `--user-id``string` required

User ID (UUID v4).

  * `--timestamp-between``string`

Time range as <start_seconds>:<end_seconds> in Unix epoch seconds. The default is the last 7 days. The server returns 400 when the range is longer than 30 days.

  * `--time-zone``string`

IANA time zone name that sets the calendar day of each cluster.

  * `--page``number`

Page number, starting at 1.

  * `--per-page``number`

Number of clusters per page. The server uses 10 for a larger value.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




## `zero-trust risk-scoring behaviours`

Turn [risk behaviors](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/#manage-risk-behaviors) on or off and change their risk levels. Behavior IDs, such as `imp_travel` or `high_dlp`, are the keys of the `behaviors` object in the output of `behaviours get`.

### `zero-trust risk-scoring behaviours get`

Gets all risk behaviors for an account and their configuration. The response omits a disabled behavior when the account does not have the gates or entitlements for that behavior.
    
    
    cf zero-trust risk-scoring behaviours get

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring behaviours high-dlp get`

Gets the high_dlp risk behavior and its DLP configuration. Returns 404 when the behavior is disabled and the account does not have the gates or entitlements for it.
    
    
    cf zero-trust risk-scoring behaviours high-dlp get

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring behaviours high-dlp update`

Updates the high_dlp risk behavior and its DLP configuration. Returns 404 when the account does not have the gates or entitlements for the behavior.
    
    
    cf zero-trust risk-scoring behaviours high-dlp update [options]

  * `--dlp-config-duration-secs``number`

Rolling window in seconds, from 60 to 172800.

  * `--dlp-config-hits``number`

Number of DLP policy matches that triggers the behavior.

  * `--enabled``boolean` required

Whether the behavior counts toward the risk score.

  * `--points``number`

Risk score points of the behavior. A null value is the same as an omitted value.

  * `--risk-level``"info" | "low" | "medium" | "high"`

Risk level of a behavior or an event.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust risk-scoring behaviours single get`

Gets one risk behavior that has no additional configuration. Returns 404 when the behavior is disabled and the account does not have the gates or entitlements for it.
    
    
    cf zero-trust risk-scoring behaviours single get <behavior-id>

  * `<BEHAVIOR-ID>``string` required

ID of a risk behavior that has no additional configuration.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring behaviours single update`

Updates one risk behavior that has no additional configuration. Returns 404 when the account does not have the gates or entitlements for the behavior.
    
    
    cf zero-trust risk-scoring behaviours single update <behavior-id> [options]

  * `<BEHAVIOR-ID>``string` required

ID of a risk behavior that has no additional configuration.

  * `--enabled``boolean` required

Whether the behavior counts toward the risk score.

  * `--points``number`

Risk score points of the behavior. A null value is the same as an omitted value.

  * `--risk-level``"info" | "low" | "medium" | "high"`

Risk level of a behavior or an event.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust risk-scoring behaviours update`

Updates the configuration of one or more risk behaviors for an account. The server skips an unknown behavior, and a behavior that the account does not have the gates or entitlements for. The response contains all behaviors for the account.
    
    
    cf zero-trust risk-scoring behaviours update [options]

  * `--behaviors``string` required

Settings for each behavior to update, keyed by behavior ID. Provide as a JSON object or @path/to/file.json. Shape: {"<key>": {...}}.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `zero-trust risk-scoring integrations`

Create and manage integrations that [send risk scores to Okta](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/#send-risk-score-to-okta).

### `zero-trust risk-scoring integrations create`

Creates a new Zero Trust risk score integration, connecting external risk signals to Cloudflare's risk scoring system.
    
    
    cf zero-trust risk-scoring integrations create [options]

  * `--integration-type``"Okta"` required

The integration_type field

  * `--reference-id``string`

A reference id that can be supplied by the client. Currently this should be set to the Access-Okta IDP ID (a UUIDv4). <https://developers.cloudflare.com/api/operations/access-identity-providers-get-an-access-identity-provider>

  * `--tenant-url``string` required

The base url of the tenant, e.g. "<https://tenant.okta.com>".

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




### `zero-trust risk-scoring integrations delete`

Removes a Zero Trust risk score integration, disconnecting the external risk signal source.
    
    
    cf zero-trust risk-scoring integrations delete <integration-id>

  * `<INTEGRATION-ID>``string` required

Integration ID

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `zero-trust risk-scoring integrations get`

Gets a Zero Trust risk score integration by ID.
    
    
    cf zero-trust risk-scoring integrations get <integration-id>

  * `<INTEGRATION-ID>``string` required

Integration ID

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring integrations list`

Lists all configured Zero Trust risk score integrations for the account.
    
    
    cf zero-trust risk-scoring integrations list

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring integrations references get`

Retrieves a Zero Trust risk score integration using its external reference ID.
    
    
    cf zero-trust risk-scoring integrations references get <reference-id>

  * `<REFERENCE-ID>``string` required

Reference ID

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing




### `zero-trust risk-scoring integrations update`

Overwrite the reference_id, tenant_url, and active values with the ones provided.
    
    
    cf zero-trust risk-scoring integrations update <integration-id> [options]

  * `<INTEGRATION-ID>``string` required

Integration ID

  * `--active``boolean` required

Whether this integration is enabled. If disabled, no risk changes will be exported to the third-party.

  * `--reference-id``string`

A reference id that can be supplied by the client. Currently this should be set to the Access-Okta IDP ID (a UUIDv4). <https://developers.cloudflare.com/api/operations/access-identity-providers-get-an-access-identity-provider>

  * `--tenant-url``string` required

The base url of the tenant, e.g. "<https://tenant.okta.com>".

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--body``string`

Raw JSON request body (bypasses individual flags)




## `zero-trust users`

Remove a user's registered [passkeys](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/passkeys/#remove-a-users-passkey) and [independent MFA](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/independent-mfa/) authenticators. These commands require **Access: Users Write**. To find authenticator IDs, run `cf zero-trust access users last-seen-identity get <USER_ID>` and review the `passkeys` and `mfa_authenticators` arrays.

### `zero-trust users mfa authenticators delete`

Deletes a specific MFA device or passkey, including a PIV key or FIDO2 key enrollment, for a user. Admin deletion remains available when MFA is disabled. Successful deletion revokes the enrollment and returns a null result.
    
    
    cf zero-trust users mfa authenticators delete <authenticator-id> [options]

  * `<AUTHENTICATOR-ID>``string` required

The unique identifier for the MFA device.

  * `--user-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




### `zero-trust users passkeys delete`

Alias of the authenticator deletion endpoint for passkey management. The identifier is the passkey's authenticator ID from the last-seen identity response. Successful deletion revokes the enrollment and returns a null result.
    
    
    cf zero-trust users passkeys delete <authenticator-id> [options]

  * `<AUTHENTICATOR-ID>``string` required

The unique identifier for the MFA device.

  * `--user-id``string` required

UUID.

  * `--dry-run``boolean` default: false

Validate and show what would happen without executing

  * `--force``boolean` default: false

Skip confirmation (useful in scripts and CI)




[PreviousRisk score](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/risk-score/)[NextConnectivity options](https://developers.cloudflare.com/cloudflare-one/networks/connectivity-options/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/cloudflare-one/team-and-resources/users/cli-commands.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
