---
url: https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/
title: Route a Twilio number to Cloudflare \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-18T07:53:57.321571+00:00
---

# Route a Twilio number to Cloudflare · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[Realtime SFU](https://developers.cloudflare.com/realtime/sfu/)[Features](https://developers.cloudflare.com/realtime/sfu/features/)

  4. /[SIP dial-in](https://developers.cloudflare.com/realtime/sfu/features/sip/)
  5. /Twilio setup



# Route a Twilio number to Cloudflare

Last updated Dec 17, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesCreate a TwiML BinConnect the numberTest the route

If you use Twilio as your voice provider, a [TwiML Bin ↗︎](https://www.twilio.com/docs/serverless/twiml-bins/getting-started) tells Twilio which Cloudflare SIP address to dial when someone calls your number.

## Prerequisites

You need:

  * A paid Twilio account. [Trial accounts ↗︎](https://www.twilio.com/docs/usage/trials/try-out-voice#blocked-verbs) block `<Dial><Sip>`.
  * A Twilio number with the **Voice** capability.
  * The [SIP address, username, and password](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/) for your Realtime SFU app or RealtimeKit meeting.



## Create a TwiML Bin

Restrict access to the bin. Anyone who can view its XML can read the SIP password.

  1. In the Twilio Console, go to **TwiML Bins** and create a bin. For **Friendly Name** , enter `Cloudflare dial-in`.

  2. In the **TwiML** editor, enter this XML. `answerOnBridge="true"` keeps the phone ringing until Cloudflare answers.
         
         <?xml version="1.0" encoding="UTF-8"?>
         <Response>
           <Dial answerOnBridge="true">
             <Sip username="SIP_USERNAME" password="SIP_PASSWORD">sip:SIP_USERNAME@sip.rtc.live.cloudflare.com;transport=tls</Sip>
           </Dial>
         </Response>

  3. In the `<Sip>` attributes, replace `SIP_USERNAME` and `SIP_PASSWORD` with the SIP credentials from Cloudflare.

  4. Between the `<Sip>` tags, paste the full `sipUri` (Realtime SFU) or `data.sip.sip_uri` (RealtimeKit). For [Twilio's TLS syntax ↗︎](https://www.twilio.com/docs/voice/api/sip-interface), change the leading `sips:` to `sip:` and append `;transport=tls`. This encrypts signaling only. Keep any existing address parameters.

  5. Confirm Twilio validates the TwiML and save the bin.




## Connect the number

  1. In the Twilio Console, go to **Phone Numbers** > **Manage** > **Active numbers** and select your number.
  2. On the **Configure** tab, under **Voice Configuration** , set **A call comes in** to _TwiML Bin_.
  3. Select **Cloudflare dial-in** and save the number configuration.



For Realtime SFU, keep your [webhook URL](https://developers.cloudflare.com/realtime/sfu/features/sip/webhooks/) on the Cloudflare SIP configuration. Twilio dials the SIP address. Cloudflare notifies your backend.

## Test the route

  1. For Realtime SFU, prepare your backend to [answer the call](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/) or run the [shared phone line example](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/). For RealtimeKit, [join the meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/#test-a-call) before dialing.
  2. Call the Twilio number. Confirm your SFU backend receives `sip.incoming_call` or the phone appears as a RealtimeKit participant.
  3. Speak into the phone, then into the unmuted browser microphone. Confirm each side hears the other.



If you hear an old greeting, check which bin **A call comes in** selects. If Twilio dials Cloudflare but the call fails, check the SIP response on the dialed leg in Twilio's call logs and [troubleshoot SIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/).

[PreviousProviders](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/)[NextWebhooks](https://developers.cloudflare.com/realtime/sfu/features/sip/webhooks/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/features/sip/twilio.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
