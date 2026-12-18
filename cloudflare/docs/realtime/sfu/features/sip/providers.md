---
url: https://developers.cloudflare.com/realtime/sfu/features/sip/providers/
title: SIP provider requirements \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:57.087207+00:00
---

# SIP provider requirements · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/sfu/features/sip/providers/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[Realtime SFU](https://developers.cloudflare.com/realtime/sfu/)[Features](https://developers.cloudflare.com/realtime/sfu/features/)

  4. /[SIP dial-in](https://developers.cloudflare.com/realtime/sfu/features/sip/)
  5. /Providers



# SIP provider requirements

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewRoute a phone numberAudio requirementsHow SIP routing works with AnycastKnown issues Plivo outbound TLS connections One-way audio after a port change

Use a voice provider or private branch exchange (PBX) that can send an authenticated Session Initiation Protocol (SIP) `INVITE` to Cloudflare. A phone that only supports SIP registration cannot connect directly.

Audio is not encrypted on the SIP leg

Cloudflare requires Transport Layer Security (TLS) over TCP for SIP signaling. TLS does not protect the audio between your provider and Cloudflare. Audio uses plain Real-time Transport Protocol (RTP) over UDP. A provider that requires Secure RTP (SRTP) cannot connect.

## Route a phone number

Point a voice-capable phone number at the full SIP address for your app or meeting. Use the credentials from the same response for SIP digest authentication:

Product | Address | Username and password  
---|---|---  
[Realtime SFU app](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/) | `sipUri` | `username` and `password`  
[RealtimeKit meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/) | `data.sip.sip_uri` | `data.sip.username` and `data.sip.password`  
  
Keep the generated username in the address. For Realtime SFU, save the password when you create the configuration or [rotate credentials](https://developers.cloudflare.com/realtime/sfu/features/sip/api/#rotate-credentials). Cloudflare does not return it on later reads.

If you use Twilio, follow the optional [Twilio setup guide](https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/).

## Audio requirements

The provider's Session Description Protocol (SDP) offer must describe a single audio stream:

Setting | Required value  
---|---  
Media | Bidirectional audio (`sendrecv`) over plain RTP (`RTP/AVP`), without video  
Codec | G.711 A-law (PCMA, payload type `8`) or μ-law (PCMU, payload type `0`) at 8 kHz. Cloudflare selects PCMA if the provider offers both.  
Media endpoint | A publicly routable IPv4 address and UDP port. Cloudflare accepts RTP only from the advertised IPv4 address.  
  
## How SIP routing works with Anycast

Use the global hostname `sip.rtc.live.cloudflare.com`. [Anycast ↗︎](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/) routes signaling to a Cloudflare data center near the provider's signaling server, not necessarily near the caller. If your provider offers regional routing, choose a region near your callers for signaling and audio.

The provider responds to the initial SIP `401` challenge by retrying `INVITE` with digest authentication. The retry can reach a different data center. The server that accepts the authenticated `INVITE` handles audio for the call.

Signaling and audio use different destinations:

  * **While the call rings** , `CANCEL` follows the pending `INVITE`. Use the same destination address, port, and transport. Cloudflare replies `200 OK` to a matching `CANCEL` and `487 Request Terminated` to the pending `INVITE`.
  * **After Cloudflare answers** , use the `Contact` in the `200 OK` response to acknowledge the answer with `ACK` and end the call with `BYE`. Cloudflare routes these messages to the server handling the call even if they arrive at another data center.
  * **For audio** , send RTP to the unicast IPv4 address and UDP port in Cloudflare's SDP answer, not to the Anycast signaling address. The server allocates this media endpoint for the call.



For timeouts and unsupported features, refer to [SIP dial-in limits](https://developers.cloudflare.com/realtime/sfu/platform/limits/#sip-dial-in).

## Known issues

### Plivo outbound TLS connections

In tests with Plivo, some outbound SIP connections failed during the TLS handshake, before Cloudflare received the `INVITE`. The provider sent its own hostname in the TLS Server Name Indication (SNI) extension instead of `sip.rtc.live.cloudflare.com`.

If your provider reports a TLS error and your application receives no incoming call, ask the provider to confirm the SNI hostname on the outbound connection. If the provider cannot send the destination hostname, use another SIP route that supports it. Changing your SIP password or webhook will not resolve a TLS handshake failure.

### One-way audio after a port change

Cloudflare sends return audio to the source port of the first valid RTP packet. If the provider changes ports, the phone can stop receiving audio. Keep the same UDP source port throughout the call. For other symptoms, [troubleshoot SIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/).

[PreviousReceive a call](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/)[NextTwilio setup](https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/features/sip/providers.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
