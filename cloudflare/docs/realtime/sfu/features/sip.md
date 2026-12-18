---
url: https://developers.cloudflare.com/realtime/sfu/features/sip/
title: SIP dial-in \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:56.946232+00:00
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

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewTwo directions of audioBefore you connect a numberLearn with an example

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

Choose a [compatible provider](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/) that supports SIP digest authentication and TLS signaling. Audio between the provider and Cloudflare uses **unencrypted RTP**. The SFU receives calls only. It does not provide phone numbers or dial out.

Check [provider issues](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#known-issues) and [dial-in limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/#sip-dial-in) before routing calls. For a failed call or one-way audio, [troubleshoot SIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/).

## Learn with an example

  * [Share a phone line in a browser](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/). Publish a microphone, talk to a caller, and answer a second call.
  * [Connect an audio service](https://developers.cloudflare.com/realtime/sfu/features/media-transport-adapters/). Send the caller's track to a transcription service and mix a separate generated speech track back to the phone.



[PreviousWebSocket](https://developers.cloudflare.com/realtime/sfu/features/media-transport-adapters/websocket-adapter/)[NextReceive a call](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/features/sip/index.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
