---
url: https://developers.cloudflare.com/realtime/sfu/features/sip/
title: SIP dial-in \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:22.147377+00:00
---

# SIP dial-in · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/sfu/features/sip/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[Realtime SFU](https://developers.cloudflare.com/realtime/sfu/)

  4. /[Features](https://developers.cloudflare.com/realtime/sfu/features/)
  5. /SIP dial-in



# SIP dial-in

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewTwo directions of audioBefore you connect a numberKnown issues in betaLearn with an example

Connect a phone number to your WebRTC application through a Session Initiation Protocol (SIP) provider. Your backend decides when to answer. Realtime SFU publishes the caller's voice as an audio track and mixes the tracks you choose back to the phone.

For an existing RealtimeKit meeting, [add phone dial-in to the meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/) instead. RealtimeKit handles the call and mixes meeting audio for you.

[Receive a call](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/) [Try the browser example](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/)

## Two directions of audio

An answered call gives you one audio track to subscribe to and one mix to control. Setting up one direction does not automatically set up the other.

**Your backend** Answer calls and select tracks

↑ WebhooksCall control ↓

**Phone caller** Via SIP provider

Caller audio

**Realtime SFU** Publish the caller  
Mix the return audio

Caller track

**WebRTC client** Browser or app

Audio mix

Microphone

Your backend← Webhooks  
Control →Realtime SFU

Phone callerTrack →  
via SFUWebRTC client

Phone caller← Mix  
via SFUMicrophone

Direction | What your application does  
---|---  
Phone to browser | Subscribe to the caller's [published track](https://developers.cloudflare.com/realtime/sfu/concepts/sessions-tracks/) using the `sessionId` and `trackName` in `callsIngress`.  
Browser to phone | Include the published microphone in `initialMixConfig`. [Replace the mix](https://developers.cloudflare.com/realtime/sfu/features/sip/api/#change-what-the-caller-hears) as speakers join or leave.  
  
Your backend exchanges [signed webhooks](https://developers.cloudflare.com/realtime/sfu/features/sip/webhooks/) and [HTTPS requests](https://developers.cloudflare.com/realtime/sfu/features/sip/api/) with Cloudflare. Audio travels between the provider, the SFU, and the endpoints, not through your webhook handler. Use Workers or your existing backend.

## Before you connect a number

Choose a [compatible provider](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/) that supports SIP digest authentication and Transport Layer Security (TLS) for signaling. The SFU receives calls only. It does not provide phone numbers or dial out.

Check [provider routes](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#choose-a-route), [known provider issues](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#known-issues), and [dial-in limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/#sip-dial-in). For a failed call or one-way audio, [troubleshoot SIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/).

## Known issues in beta

  * **SIP dial-in does not support Secure RTP (SRTP).** TLS encrypts signaling only. Audio between your provider and Cloudflare uses [plain RTP](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#audio-requirements) without encryption.
  * **The phone can stay connected after your backend ends a call.** A successful [termination request](https://developers.cloudflare.com/realtime/sfu/features/sip/api/#end-a-call) and `sip.call_ended` confirm that the SFU ended the call. Check the provider's call status separately. If the phone is still connected, end the call through your provider or ask the caller to hang up.
  * **The WebSocket adapter cannot convert a SIP caller's audio to PCM.** [PCM output requires an Opus track](https://developers.cloudflare.com/realtime/sfu/features/media-transport-adapters/websocket-adapter/#send-audio-or-video-to-your-service), but SIP callers publish G.711 audio. [Subscribe over WebRTC](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/#play-the-caller-in-the-browser) and decode PCMA or PCMU in your application.
  * **Service updates can interrupt active calls.** Affected callers must dial again to reconnect.



## Learn with an example

  * [Share a phone line in a browser](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/). Publish a microphone, talk to a caller, and answer a second call.
  * [Send generated speech into the SFU](https://developers.cloudflare.com/realtime/sfu/features/media-transport-adapters/websocket-adapter/#send-audio-into-the-sfu). Add the resulting audio track to the caller's mix.



[PreviousWebSocket](https://developers.cloudflare.com/realtime/sfu/features/media-transport-adapters/websocket-adapter/)[NextReceive a call](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/features/sip/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
