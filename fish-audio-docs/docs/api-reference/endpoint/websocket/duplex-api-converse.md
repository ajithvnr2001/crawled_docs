---
url: https://docs.fish.audio/api-reference/endpoint/websocket/duplex-api-converse/
title: Duplex API Converse - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:56:41.133022+00:00
---

# Duplex API Converse - Fish Audio

> Source: https://docs.fish.audio/api-reference/endpoint/websocket/duplex-api-converse/

Messages

session.start
    
    
    {
      "type": "session.start",
      "voice": {
        "reference_id": "1c8ce946e6c847e6a3b32a88cce2a1e4"
      },
      "audio": {
        "encoding": "pcm_s16le",
        "sample_rate": 24000,
        "noise_cancellation": true
      },
      "turns": {
        "eager": true,
        "backchannel": true,
        "interim": true
      },
      "playback": {
        "delay_ms": 260
      },
      "session_ending": true
    }

audio
    
    
    {
      "type": "audio",
      "data": "<960 bytes raw pcm_s16le (20 ms @ 24 kHz)>"
    }

reply.text
    
    
    {
      "type": "reply.text",
      "reply_id": "r-1-9f3a",
      "for": "e_01",
      "text": "Got it, adding a burger meal. ",
      "flush": true,
      "last": false
    }

reply.cancel
    
    
    {
      "type": "reply.cancel",
      "reply_id": "r-1-9f3a"
    }

listen.pause
    
    
    {
      "type": "listen.pause"
    }

listen.resume
    
    
    {
      "type": "listen.resume"
    }

session.started
    
    
    {
      "seq": 0,
      "type": "session.started",
      "session_id": "20261116-090715-6462dd",
      "limits": {
        "max_session_s": 1800,
        "idle_s": 30,
        "max_text_bytes": 4096,
        "max_held_bytes": 8192,
        "max_held_s": 15,
        "max_message_bytes": 131072
      },
      "text_rules": {
        "numbers": "written",
        "ack_in_t": false,
        "avoid": [
          "colon",
          "semicolon",
          "spaced_dash"
        ]
      },
      "audio": {
        "encoding": "pcm_s16le",
        "sample_rate": 24000,
        "output_sample_rate": 24000
      },
      "noise_cancellation": {
        "on": true,
        "delay_ms": 28
      }
    }

audio
    
    
    {
      "seq": 1,
      "type": "audio",
      "data": "<raw pcm_s16le mono bytes>"
    }

turn.eager
    
    
    {
      "seq": 42,
      "type": "turn.eager",
      "eager_id": "e_01",
      "turn_id": "t_01",
      "text": "Can I get a burger meal",
      "language": "en",
      "agent": {
        "reply_id": null,
        "state": "idle",
        "heard_text": "",
        "basis": "aligned"
      }
    }

turn.resumed
    
    
    {
      "seq": 45,
      "type": "turn.resumed",
      "eager_id": "e_01"
    }

turn.committed
    
    
    {
      "seq": 49,
      "type": "turn.committed",
      "turn_id": "t_01",
      "text": "Can I get a burger meal",
      "language": "en",
      "kind": "turn",
      "approved_eager_id": "e_01",
      "lead_ms": 280,
      "agent": {
        "reply_id": "r-1-9f3a",
        "state": "pending",
        "heard_text": "",
        "basis": "aligned"
      }
    }

turn.dropped
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "reason": "<string>",
      "agent": {
        "state": "<string>",
        "heard_text": "<string>",
        "basis": "<string>"
      }
    }

turn.backchannel
    
    
    {
      "seq": 123,
      "type": "<string>",
      "text": "<string>",
      "at_ms": 123
    }

turn.interim
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "text": "<string>"
    }

turn.speech_started
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "at_ms": 123
    }

turn.speech_ended
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>"
    }

reply.started
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "at_ms": 123
    }

reply.progress
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "spoken_chars": 123,
      "basis": "<string>"
    }

reply.interrupted
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "by": "<string>",
      "heard_text": "<string>",
      "basis": "<string>",
      "final": true
    }

reply.done
    
    
    {
      "seq": 88,
      "type": "reply.done",
      "reply_id": "r-1-9f3a",
      "status": "interrupted",
      "reason": null,
      "by": "caller",
      "heard_text": "Got it, adding a burger meal.",
      "unheard_text": " What drink would you like with that?",
      "heard_chars": 30,
      "basis": "aligned",
      "audio_end_ms": 4120
    }

agent.speech
    
    
    {
      "seq": 123,
      "type": "<string>",
      "kind": "<string>",
      "start_ms": 123,
      "end_ms": 123
    }

session.ending
    
    
    {
      "seq": 123,
      "type": "<string>",
      "in_s": 123
    }

error
    
    
    {
      "seq": 123,
      "type": "<string>",
      "code": "<string>",
      "message": "<string>",
      "recoverable": true
    }

Duplex (v1)

# Duplex API Converse

Copy pageCopy page

Voice conversation WebSocket with server-side turn detection, streamed speech, and interruption handling.

Copy pageCopy page

WSS

/

v1

/

duplex

/

converse

Use this endpoint when you want Fish to provide turn detection. Read the [Duplex API guide](https://docs.fish.audio/features/duplex-api) for the architecture, starter application, and conversation flow. Select a voice with `session.start.voice.reference_id`. See [Voice presets](https://docs.fish.audio/features/duplex-api#choose-a-voice) for Clara and the other ready-to-use reference IDs, or supply a custom Fish Voice Library ID. Use the ID, not the voice’s display name. Every message is a binary WebSocket frame containing a MessagePack map. Audio payloads use MessagePack binary data, not base64 strings.

Messages

session.start
    
    
    {
      "type": "session.start",
      "voice": {
        "reference_id": "1c8ce946e6c847e6a3b32a88cce2a1e4"
      },
      "audio": {
        "encoding": "pcm_s16le",
        "sample_rate": 24000,
        "noise_cancellation": true
      },
      "turns": {
        "eager": true,
        "backchannel": true,
        "interim": true
      },
      "playback": {
        "delay_ms": 260
      },
      "session_ending": true
    }

audio
    
    
    {
      "type": "audio",
      "data": "<960 bytes raw pcm_s16le (20 ms @ 24 kHz)>"
    }

reply.text
    
    
    {
      "type": "reply.text",
      "reply_id": "r-1-9f3a",
      "for": "e_01",
      "text": "Got it, adding a burger meal. ",
      "flush": true,
      "last": false
    }

reply.cancel
    
    
    {
      "type": "reply.cancel",
      "reply_id": "r-1-9f3a"
    }

listen.pause
    
    
    {
      "type": "listen.pause"
    }

listen.resume
    
    
    {
      "type": "listen.resume"
    }

session.started
    
    
    {
      "seq": 0,
      "type": "session.started",
      "session_id": "20261116-090715-6462dd",
      "limits": {
        "max_session_s": 1800,
        "idle_s": 30,
        "max_text_bytes": 4096,
        "max_held_bytes": 8192,
        "max_held_s": 15,
        "max_message_bytes": 131072
      },
      "text_rules": {
        "numbers": "written",
        "ack_in_t": false,
        "avoid": [
          "colon",
          "semicolon",
          "spaced_dash"
        ]
      },
      "audio": {
        "encoding": "pcm_s16le",
        "sample_rate": 24000,
        "output_sample_rate": 24000
      },
      "noise_cancellation": {
        "on": true,
        "delay_ms": 28
      }
    }

audio
    
    
    {
      "seq": 1,
      "type": "audio",
      "data": "<raw pcm_s16le mono bytes>"
    }

turn.eager
    
    
    {
      "seq": 42,
      "type": "turn.eager",
      "eager_id": "e_01",
      "turn_id": "t_01",
      "text": "Can I get a burger meal",
      "language": "en",
      "agent": {
        "reply_id": null,
        "state": "idle",
        "heard_text": "",
        "basis": "aligned"
      }
    }

turn.resumed
    
    
    {
      "seq": 45,
      "type": "turn.resumed",
      "eager_id": "e_01"
    }

turn.committed
    
    
    {
      "seq": 49,
      "type": "turn.committed",
      "turn_id": "t_01",
      "text": "Can I get a burger meal",
      "language": "en",
      "kind": "turn",
      "approved_eager_id": "e_01",
      "lead_ms": 280,
      "agent": {
        "reply_id": "r-1-9f3a",
        "state": "pending",
        "heard_text": "",
        "basis": "aligned"
      }
    }

turn.dropped
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "reason": "<string>",
      "agent": {
        "state": "<string>",
        "heard_text": "<string>",
        "basis": "<string>"
      }
    }

turn.backchannel
    
    
    {
      "seq": 123,
      "type": "<string>",
      "text": "<string>",
      "at_ms": 123
    }

turn.interim
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "text": "<string>"
    }

turn.speech_started
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>",
      "at_ms": 123
    }

turn.speech_ended
    
    
    {
      "seq": 123,
      "type": "<string>",
      "turn_id": "<string>"
    }

reply.started
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "at_ms": 123
    }

reply.progress
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "spoken_chars": 123,
      "basis": "<string>"
    }

reply.interrupted
    
    
    {
      "seq": 123,
      "type": "<string>",
      "reply_id": "<string>",
      "by": "<string>",
      "heard_text": "<string>",
      "basis": "<string>",
      "final": true
    }

reply.done
    
    
    {
      "seq": 88,
      "type": "reply.done",
      "reply_id": "r-1-9f3a",
      "status": "interrupted",
      "reason": null,
      "by": "caller",
      "heard_text": "Got it, adding a burger meal.",
      "unheard_text": " What drink would you like with that?",
      "heard_chars": 30,
      "basis": "aligned",
      "audio_end_ms": 4120
    }

agent.speech
    
    
    {
      "seq": 123,
      "type": "<string>",
      "kind": "<string>",
      "start_ms": 123,
      "end_ms": 123
    }

session.ending
    
    
    {
      "seq": 123,
      "type": "<string>",
      "in_s": 123
    }

error
    
    
    {
      "seq": 123,
      "type": "<string>",
      "code": "<string>",
      "message": "<string>",
      "recoverable": true
    }

Security Schemes

bearerAuth

type:http

Pass your Fish Audio API key on the server-to-server WebSocket upgrade request: `Authorization: Bearer YOUR_API_KEY`

Send

session.start

type:object

show 9 properties

Sent once as the very first frame within 5 s of connecting (or within 1 s when server capacity is full). Configures voice, audio format, and eager turn options for the entire call.

audio

type:object

show 2 properties

Continuous real-time caller audio stream (`20 ms` to `100 ms` per frame), silence included. Acts as the session clock; stopping for over 30 s closes the call (`4408 idle_timeout`) unless `listen.pause` is active.

reply.text

type:object

show 6 properties

Streams text chunks from your LLM for the agent to speak. Starting a new `reply_id` preempts any currently speaking reply.

reply.cancel

type:object

show 2 properties

Cancels an in-progress or held speculative reply (for example, when `turn.resumed` arrives).

listen.pause

type:object

show 1 property

Mutes caller input processing (during IVR keypad entry, call transfer, or hold) and extends idle timeout from 30 s to 300 s.

listen.resume

type:object

show 1 property

Resumes caller audio listening and restores the 30 s idle timeout.

Receive

session.started

type:object

show 7 properties

Confirms the session is live, returning active limits, audio rates, and LLM prompt `text_rules`. Begin streaming real-time caller audio upon receipt.

audio

type:object

show 3 properties

Continuous `pcm_s16le` mono agent audio stream at `output_sample_rate` (silence included). Buffer ~240–300 ms on playback.

turn.eager

type:object

show 7 properties

Speculative end-of-turn signal emitted as soon as the caller pauses. Start your LLM stream immediately and send `reply.text` with `"for": eager_id` (gate mutating database/order writes until `turn.committed`).

turn.resumed

type:object

show 3 properties

Caller continued speaking after `turn.eager`. Cancel your in-flight speculative LLM stream and send `reply.cancel`.

turn.committed

type:object

show 9 properties

Authoritative finalized caller turn. If `approved_eager_id` matches your active speculative run, Fish Audio immediately releases the pre-synthesized audio buffer (`lead_ms` reports latency saved) and your server can commit any gated write tools.

turn.dropped

type:object

show 5 properties

Sound stopped agent speech or triggered VAD without becoming a valid caller turn.

turn.backchannel

type:object

show 4 properties

Short caller acknowledgement (_"mm-hmm"_ , _"okay"_) while the agent holds the floor.

turn.interim

type:object

show 5 properties

Live streaming ASR partial transcript for UI captions (`turns.interim: true`).

turn.speech_started

type:object

show 4 properties

Emitted when the service begins tracking a sound on the caller audio stream (`turns.speech_started: true`). Any sound — speech, background noise, a cough, or echo — can trigger this event; it does not decide a turn, so do not send `reply.cancel` on `turn.speech_started` alone.

turn.speech_ended

type:object

show 3 properties

Emitted when the service finishes tracking the sound opened by `turn.speech_started` (`turns.speech_started: true`). Marks the end of tracking for that `turn_id` and does not necessarily mean the caller is silent.

reply.started

type:object

show 4 properties

Emitted when the first audible speech sample of `reply_id` enters the output audio stream.

reply.progress

type:object

show 5 properties

Periodic spoken character progress along `reply_id`.

reply.interrupted

type:object

show 7 properties

Emitted up to twice when a reply is cut short (`final: false` at cut onset for immediate client speaker fade-out; `final: true` once agent audio settles).

reply.done

type:object

show 11 properties

Single authoritative receipt concluding every reply. Always append `heard_text` (never unplayed `unheard_text`) to your LLM conversation history.

agent.speech

type:object

show 5 properties

Autonomous conversational backchannel or natural vocalization produced by the voice model outside explicit replies.

session.ending

type:object

show 3 properties

Warning emitted 120 s and 30 s before `limits.max_session_s`.

error

type:object

show 6 properties

Recoverable or fatal protocol/subsystem error notification.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/endpoint/websocket/duplex-api-converse.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/endpoint/websocket/duplex-api-converse)

[Audio Infill](https://docs.fish.audio/api-reference/endpoint/openapi-v1/audio-infill)[Speech to Text](https://docs.fish.audio/api-reference/endpoint/openapi-v1/speech-to-text)
