---
url: https://developers.cloudflare.com/changelog/post/2026-12-16-sip-dial-in/
title: You can now call into Cloudflare's network with native SIP support \u00b7 Changelog
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.479263+00:00
---

# You can now call into Cloudflare's network with native SIP support · Changelog

> Source: https://developers.cloudflare.com/changelog/post/2026-12-16-sip-dial-in/

# Changelog

New updates and improvements at Cloudflare.

[ View RSS feeds ](https://developers.cloudflare.com/fundamentals/new-features/available-rss-feeds/)[ Subscribe to RSS ](https://developers.cloudflare.com/changelog/rss/index.xml)

[Back to all posts](https://developers.cloudflare.com/changelog)December 17, 2026

## You can now call into Cloudflare's network with native SIP support

[Realtime](https://developers.cloudflare.com/realtime/)

Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

You can connect phone calls directly to Cloudflare's global network over Session Initiation Protocol (SIP), now in beta. This means you can point a phone number from a SIP provider (such as [Twilio](https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/) or Telnyx) at Cloudflare, and Cloudflare handles SIP signaling over [Anycast ↗︎](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/), audio mixing, and WebRTC delivery without a separate SIP gateway.

You can route incoming phone calls into WebRTC apps with:

  * [Realtime SFU](https://developers.cloudflare.com/realtime/sfu/), a low-level WebRTC relay primitive for routing live audio, video, and DataChannels across Cloudflare's global network. Your backend creates dial-in addresses, receives signed call webhooks, decides when to answer, subscribes clients to the caller's audio track, and chooses which SFU audio tracks the caller hears.
  * [RealtimeKit](https://developers.cloudflare.com/realtime/realtimekit/), high-level SDKs and prebuilt UI components for embedding audio and video into web and mobile apps. Turn on SIP dial-in on a meeting with the [Cloudflare CLI](https://developers.cloudflare.com/cf/get-started/) (`--enable-sip`) or REST API (`"enable_sip": true`), and RealtimeKit answers calls to a live meeting and mixes meeting audio automatically.



#### Get started

  * [Add phone dial-in to a RealtimeKit meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/): turn on `enable_sip` with the Cloudflare CLI or REST API and connect your voice provider.
  * [Receive a call with Realtime SFU](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/): create a dial-in address, answer calls from your backend, subscribe browsers to the caller's track, and update the audio mix. Or deploy the [Phone dial-in Durable Object example](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/).
  * [SIP provider requirements](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/) and [Twilio setup](https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/): check signaling, codec, and Anycast routing requirements for providers such as Telnyx, or configure a Twilio TwiML Bin.
  * [SIP API reference](https://developers.cloudflare.com/realtime/sfu/features/sip/api/), [SIP webhooks](https://developers.cloudflare.com/realtime/sfu/features/sip/webhooks/), and [SIP dial-in limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/#sip-dial-in): endpoints, webhook verification, beta quotas, and constraints.


