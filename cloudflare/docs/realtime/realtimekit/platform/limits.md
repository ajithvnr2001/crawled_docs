---
url: https://developers.cloudflare.com/realtime/realtimekit/platform/limits/
title: Limits \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:22.729684+00:00
---

# Limits · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/realtimekit/platform/limits/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/)

  4. /[Platform](https://developers.cloudflare.com/realtime/realtimekit/platform/)
  5. /Limits



# Limits

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewAPI rate limitsSDK rate limitsSIP dial-inData retention

RealtimeKit applies limits to API requests, SDK operations, and SIP dial-in. Use these values when designing your application.

## API rate limits

RealtimeKit API requests count toward the global Cloudflare API limit, which applies across all `api.cloudflare.com` API requests. Recording APIs are subject to a separate limit.

API | Limit  
---|---  
All RealtimeKit APIs | 3,500 requests per five minutes  
Recording APIs | 1,000 requests per 50 seconds  
  
## SDK rate limits

Each participant has a separate limit for SDK operations during an active session. Limits are not shared across participants or applied to your app as a whole. For example, in a two-participant meeting, each participant can send up to 180 text messages per minute.

Operation | Limit  
---|---  
Write to a [meeting key-value store](https://developers.cloudflare.com/realtime/realtimekit/collaboration/meeting-key-value-store/) (`set()`, `update()`, `delete()`, `bulkSet()`, `bulkDelete()`) | 5 invocations per second  
Broadcast a message (`broadcastMessage()`) | 5 invocations per second  
Send a text message (`sendTextMessage()`) | 180 invocations per minute  
Send a message (`sendMessage()`) | 180 invocations per minute  
Send an image (`sendImageMessage()`) | 20 invocations per minute  
Send a file (`sendFileMessage()`) | 20 invocations per minute  
Fetch connected meetings (`getConnectedMeetings()`) | 60 invocations per minute  
Fetch meeting participants (`getAllJoinedPeers()`) | 10 invocations per minute  
Update participant permissions (`updatePermissions()`) | 1,000 invocations per minute  
  
## SIP dial-in

These limits apply to [phone callers in a RealtimeKit meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/):

Condition | Limit  
---|---  
Audio mix for each phone caller | Up to 32 tracks. RealtimeKit gives unmuted tracks priority.  
Time without another participant in the meeting | RealtimeKit disconnects the caller after 60 seconds. Other phone callers, recorders, livestreamers, and people in the waiting room do not count.  
  
Check [SIP dial-in limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/#sip-dial-in) for supported codecs, signaling requirements, and possible call interruptions.

## Data retention

For the retention periods for recordings, chat, transcripts, analytics, and webhook logs, refer to [Data retention](https://developers.cloudflare.com/realtime/realtimekit/platform/data-retention/).

[PreviousPricing](https://developers.cloudflare.com/realtime/realtimekit/platform/pricing/)[NextData retention](https://developers.cloudflare.com/realtime/realtimekit/platform/data-retention/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/realtimekit/platform/limits.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
