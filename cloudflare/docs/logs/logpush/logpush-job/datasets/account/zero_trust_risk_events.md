---
url: https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/zero_trust_risk_events/
title: Zero Trust Risk Events \u00b7 Cloudflare Logs docs
method: scrapling+scrapegraph
fetched_at: 2026-12-11T17:50:12.135554+00:00
---

# Zero Trust Risk Events · Cloudflare Logs docs

> Source: https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/zero_trust_risk_events/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Logs](https://developers.cloudflare.com/logs/)
  3. /…

[Logpush](https://developers.cloudflare.com/logs/logpush/)Logpush job setup[Datasets](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/)

  4. /Account-scoped datasets
  5. /Zero Trust Risk Events



# Zero Trust Risk Events

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewBehaviorIDEventDetailsRiskLevelTimestampUserEmailUserID

The descriptions below detail the fields available for `zero_trust_risk_events`.

## BehaviorID

Type: `string`

The ID of the risk behavior that produced the event.

## EventDetails

Type: `string`

Additional information about the risk event (JSON string).

## RiskLevel

Type: `int`

The risk level that Cloudflare recorded for the user at the time of the event.

## Timestamp

Type: `int or string`

The date and time the event was logged.

## UserEmail

Type: `string`

The email address of the user.

## UserID

Type: `string`

The ID of the user, in UUID format.

[PreviousZero Trust Network Session Logs](https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/account/zero_trust_network_sessions/)[NextCMB support by dataset ↗︎](https://developers.cloudflare.com/data-localization/metadata-boundary/logpush-datasets/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/logs/logpush/logpush-job/datasets/account/zero_trust_risk_events.md)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
