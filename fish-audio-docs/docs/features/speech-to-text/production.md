---
url: https://docs.fish.audio/features/speech-to-text/production/
title: Streaming Speech to Text in Production - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:13.904801+00:00
---

# Streaming Speech to Text in Production - Fish Audio

> Source: https://docs.fish.audio/features/speech-to-text/production/

## On this page

Back to top

  * Session length and timeouts
  * Tracing and cost
  * One connection per call



Speech to Text

# Streaming Speech to Text in Production

Copy pageCopy page

Realtime speech to text at production volume: billing, concurrency, refused connections, session length, tokens, request IDs and usage

Copy pageCopy page

This page covers realtime speech to text (`wss://api.fish.audio/v1/asr/realtime`): what one session costs, holds and needs in production.

Name the model exactly. If the name is missing or misspelled, the session usually isn’t refused: it runs on `transcribe-stream-1`, which has a [higher price](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#automatic-speech-recognition-asr-models) than `transcribe-stream-2`. Check `session_started.config.model` in every session.

Question| Answer  
---|---  
How is a session billed, and what does it hold?| Per second open (or per second of audio sent, if longer), rounded up per connection. Each open connection holds one concurrency slot, even while silent. [Sessions and billing](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#sessions-and-billing)  
What happens at my limit, or when traffic jumps?| Size your team’s limit for peak simultaneous calls plus in-flight `/v1/asr` requests, not calls per month. An over-limit upgrade returns `429` with `x-fish-error-code: concurrency_exceeded`. [Concurrent request limits](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#concurrent-request-limits)  
What does a refusal during an incident look like?| An HTTP status on the upgrade, before a session starts. Retry `429`, `502`, `503` and `504` with backoff, and a fresh token if you use one. Honor `Retry-After` when present. Browsers see only `1006`. [Refused connections](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#refused-connections)  
How long does a connection take to open, and how long does it stay open?| Allow about 1 second to open. It stays open for up to 3 hours. Timeouts and the token limit are below.  
How do clients connect without my key, and how do I rotate keys?| Your server mints a single-use `ek-fish-` token for each connection. [One-Time Ephemeral Tokens](https://docs.fish.audio/developer-guide/getting-started/ephemeral-tokens), [rotating keys](https://docs.fish.audio/developer-guide/getting-started/api-keys-and-scopes#admin-only-scopes-and-editing-scopes)  
Is there a regional endpoint?| Connect to `api.fish.audio`; no regional host is documented. A dropped session cannot be resumed: open a new one. [Sessions and billing](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#sessions-and-billing)  
How do I trace a session and see what it cost?| Log its request and trace IDs for support. The usage report has team totals per day, not per session; how to estimate one session is below.  
  
## Session length and timeouts

Limit| Value| Close code  
---|---|---  
First `config`| Within 10 seconds of connecting| `4408`  
No client message| 30 seconds. Stream audio continuously; if you pause sending audio, send `keepalive` or a WebSocket ping before 30 seconds| `4408`  
Session| 3 hours| `4413`, after the open turn is committed  
Session on an `ek-fish-` token| The token’s `max_session_duration_seconds`: 1 hour by default. Mint with `14400` so the 3-hour limit closes the session with `4413`| `4008` if the token limit fires first; the open turn is lost  
  
For longer calls, finish the session before its limit and open another. Buffer incoming audio during the switch and send it when the next session starts. See [Limits](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#limits) and [close codes](https://docs.fish.audio/api-reference/endpoint/websocket/asr-realtime#errors-and-close-codes).

## Tracing and cost

  * **IDs for support:** `request_id` from `session_started` (the same as the `101`’s `x-request-id`), and `x-fish-trace-id` where your client can read the `101` headers.
  * **Usage report:** [`GET /v1/billing/usage`](https://docs.fish.audio/api-reference/endpoint/billing/get-billing-usage) gives your team’s totals per UTC day by product (for example `realtime-asr`) and SKU. A session appears in the totals shortly after it closes, not at once.
  * **One session’s billed seconds:** for a normally completed session, billed seconds ≈ `ceil(max(open_ms, session_done.stats.audio_ms) / 1000)`, where `open_ms` is the time from WebSocket open to close, measured by your client. Without `session_done`, estimate from your own record of open time and audio sent.
  * **One session’s cost:** at published rates, billed seconds ÷ 3,600 × the model’s [price per session hour](https://docs.fish.audio/developer-guide/models-pricing/pricing-and-rate-limits#automatic-speech-recognition-asr-models), plus any Pro diarization charge.



## One connection per call

For calls shorter than the session limit, open one connection when the call starts and keep it until the call ends. Buffer audio from the start of the call until `session_started`, then send it in order. A connection per utterance pays the opening time before every utterance, rounds each one up to a whole second, and takes a concurrency slot each time it opens.
    
    
    start  connect, config → session_started
    call   audio, continuously; keepalive if you pause
    end    audio_done → remaining events → session_done
           → close 1000
    

Process every `committed` until `session_done`. Closing earlier can lose transcripts.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/features/speech-to-text/production.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/features/speech-to-text/production)

[Streaming](https://docs.fish.audio/features/speech-to-text/realtime)[Overview](https://docs.fish.audio/features/text-to-speech)
