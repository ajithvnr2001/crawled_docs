---
url: https://developers.cloudflare.com/realtime/sfu/features/sip/telnyx/
title: Route a Telnyx number to Cloudflare \u00b7 Cloudflare Realtime docs
method: scrapling+scrapegraph
fetched_at: 2026-12-22T08:38:16.404646+00:00
---

# Route a Telnyx number to Cloudflare · Cloudflare Realtime docs

> Source: https://developers.cloudflare.com/realtime/sfu/features/sip/telnyx/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Realtime](https://developers.cloudflare.com/realtime/)
  3. /…

[Realtime SFU](https://developers.cloudflare.com/realtime/sfu/)[Features](https://developers.cloudflare.com/realtime/sfu/features/)

  4. /[SIP dial-in](https://developers.cloudflare.com/realtime/sfu/features/sip/)
  5. /Telnyx setup



# Route a Telnyx number to Cloudflare

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewPrerequisitesStore the SIP passwordCreate a TeXML BinConnect the numberTest the route

Route incoming calls to a Realtime SFU app or RealtimeKit meeting. When someone calls your number, a Telnyx application reads a [TeXML Bin ↗︎](https://developers.telnyx.com/docs/voice/programmable-voice/texml-bin-quickstart) and dials your Cloudflare Session Initiation Protocol (SIP) address.

## Prerequisites

You need:

  * A voice-capable Telnyx number and an [outbound voice profile ↗︎](https://support.telnyx.com/en/articles/4320411-more-about-outbound-voice-profiles).
  * A [Telnyx API key ↗︎](https://developers.telnyx.com/docs/development/api-fundamentals/authentication), `curl`, and `jq` to store the SIP password.
  * The [SIP address, username, and password](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#route-a-phone-number) for your Realtime SFU app or RealtimeKit meeting.



## Store the SIP password

Use a [TeXML secret ↗︎](https://developers.telnyx.com/api-reference/texml-rest-commands/create-a-texml-secret) to keep the password out of the XML. Choose an unused name. Reusing a name replaces the secret for every bin that references it.

  1. In a private terminal, export your Telnyx API key as `TELNYX_API_KEY` and your Cloudflare SIP password as `SIP_PASSWORD`. Do not use your SFU App Secret or webhook signing secret.

  2. Create the secret in the Telnyx account that owns the number:
         
         jq -n '{
           name: "cloudflare_sip_password",
           value: env.SIP_PASSWORD
         }' | curl -fsS https://api.telnyx.com/v2/texml/secrets \
             --header "Authorization: Bearer $TELNYX_API_KEY" \
             --header "Content-Type: application/json" \
             --data-binary @-

  3. Confirm the response contains the secret name and `REDACTED` as its value.




## Create a TeXML Bin

  1. In the Telnyx Mission Control Portal, go to **Voice** > **Programmable Voice** > **TeXML Bin** and create a bin.

  2. Enter the following XML. [`answerOnBridge="true"` ↗︎](https://developers.telnyx.com/docs/voice/programmable-voice/texml-verbs/dial) keeps the phone ringing until Cloudflare answers.
         
         <?xml version="1.0" encoding="UTF-8"?>
         <Response>
           <Dial answerOnBridge="true">
             <Sip
               username="SIP_USER"
               password="{{#secret}}cloudflare_sip_password{{/secret}}"
             >sip:SIP_USER@sip.rtc.live.cloudflare.com;transport=tls</Sip>
           </Dial>
           <Hangup/>
         </Response>

  3. Replace `SIP_USER` in both places with your Cloudflare SIP username. Keep the template markers around the secret name in `password`. Telnyx substitutes the password when it runs the bin.

  4. Compare the address between the `<Sip>` tags with `sipUri` (Realtime SFU) or `data.sip.sip_uri` (RealtimeKit). Use `sip:` instead of `sips:` and append `;transport=tls`. Preserve any other address parameters.

  5. Save the bin as `cloudflare-dial-in.xml`.




Transport Layer Security (TLS) encrypts signaling only. Audio between Telnyx and Cloudflare uses [unencrypted RTP](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/#audio-requirements).

## Connect the number

Each incoming call to your number starts an outbound SIP call from Telnyx to Cloudflare. This is why the application needs an outbound voice profile.

  1. In **Programmable Voice** , [create a TeXML application ↗︎](https://support.telnyx.com/en/articles/4374050-configuring-call-control-texml-applications-voice-api) named `Cloudflare dial-in`.
  2. For the [webhook URL ↗︎](https://developers.telnyx.com/docs/voice/programmable-voice/texml-fundamentals), select _TeXML bin URL_ and choose `cloudflare-dial-in.xml`. Set **Voice Method** to _POST_.
  3. In **Outbound settings** , select your **Outbound Voice Profile**. Save the application.
  4. In **Numbers** > **My Numbers** , assign your phone number to the `Cloudflare dial-in` application.



For Realtime SFU, keep your [webhook URL](https://developers.cloudflare.com/realtime/sfu/features/sip/webhooks/) on the Cloudflare SIP configuration. Telnyx reads the bin for dialing instructions. Cloudflare sends call events to your backend.

## Test the route

  1. For Realtime SFU, [prepare your backend to answer](https://developers.cloudflare.com/realtime/sfu/features/sip/receive-a-call/#prepare-to-answer) or [join the shared phone line](https://developers.cloudflare.com/realtime/sfu/examples/phone-dial-in/#deploy-the-example). For RealtimeKit, [join the meeting](https://developers.cloudflare.com/realtime/realtimekit/sip-dial-in/#test-a-call) before dialing.
  2. Call the number you configured. Confirm your SFU backend receives `sip.incoming_call` and accepts the call, or the caller appears as a RealtimeKit participant.
  3. Speak into the phone. Confirm you hear the caller in the browser.
  4. Unmute the browser microphone and speak. Confirm you hear the speaker on the phone.
  5. Hang up. Confirm your SFU backend receives `sip.call_ended` or the caller leaves the meeting. Dial again to verify the line accepts another call.



If Telnyx reports [error `10016` ↗︎](https://developers.telnyx.com/docs/development/api-fundamentals/api-errors) for the SIP destination, check the address in the bin. TeXML can reject `sips:` before contacting Cloudflare. Use `sip:` with `;transport=tls` instead.

If SIP `401` repeats, check the username and secret name. After rotating the SIP password, update the TeXML secret with the new value. For other symptoms, [troubleshoot SIP dial-in](https://developers.cloudflare.com/realtime/sfu/observability/sip/).

[PreviousProvider requirements](https://developers.cloudflare.com/realtime/sfu/features/sip/providers/)[NextTwilio setup](https://developers.cloudflare.com/realtime/sfu/features/sip/twilio/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/realtime/sfu/features/sip/telnyx.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
