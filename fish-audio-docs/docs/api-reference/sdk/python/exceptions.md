---
url: https://docs.fish.audio/api-reference/sdk/python/exceptions/
title: Exceptions - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-28T17:59:52.220342+00:00
---

# Exceptions - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/python/exceptions/

## On this page

Back to top

  * fishaudio.exceptions
  * FishAudioError Objects
  * FieldError Objects
  * APIError Objects
  * BadRequestError Objects
  * AuthenticationError Objects
  * PaymentRequiredError Objects
  * PermissionError Objects
  * NotFoundError Objects
  * ConflictError Objects
  * UnprocessableEntityError Objects
  * RateLimitError Objects
  * ServerError Objects
  * APIConnectionError Objects
  * APITimeoutError Objects
  * BatchTimeoutError Objects
  * WebSocketError Objects
  * WebSocketConnectionError Objects
  * ASRRealtimeError Objects
  * DuplexError Objects
  * TTSStreamError Objects
  * ValidationError Objects
  * DependencyError Objects



Reference

# Exceptions

Copy pageCopy page

Copy pageCopy page

# fishaudio.exceptions

Custom exceptions for the Fish Audio SDK.

## FishAudioError Objects
    
    
    class FishAudioError(Exception)
    

Base exception for all Fish Audio SDK errors. **Attributes** :

  * `trace_id` \- The `x-fish-trace-id` of the response the error belongs to, which is the error response or the handshake of the WebSocket session it happened in. Quote it when you contact support. None when there was no response (the connection failed) or it has no trace id of at most 128 printable ASCII characters without a space.
  * `error_code` \- A machine-readable code from the server: the `x-fish-error-code` header of an error response, else its body’s `reason` or `code`; or the `error_type` of a realtime speech-to-text error. None if the server sent no short plain token. `DuplexError` has its code as `code` instead.



## FieldError Objects
    
    
    @dataclass(frozen=True)
    class FieldError()
    

One invalid field of a request, from `APIError.errors`. **Attributes** :

  * `field` \- Path of the field, such as `prompt.first_message`
  * `message` \- What is wrong with it
  * `code` \- A machine-readable code
  * `in_` \- The part of the request it is in: `body`, `query` or `header`



## APIError Objects
    
    
    class APIError(FishAudioError)
    

Raised when the API returns an error response. `str(error)` is the status and `message`. For an invalid API key, a scope named in `x-fish-required-scope`, and a WebSocket handshake refused for credit, a spend limit or an ephemeral token, it also says what to do. **Attributes** :

  * `status` \- HTTP status code
  * `message` \- Error message from the response, or the HTTP reason phrase for a refused WebSocket handshake
  * `body` \- Response body, if it was read
  * `headers` \- Headers of the error response (empty if there are none)
  * `trace_id` \- `headers["x-fish-trace-id"]`, or None when it is not sent or not a trace id (see `FishAudioError`)
  * `error_code` \- `headers["x-fish-error-code"]`, else the `reason` or `code` of a body that was read, such as `invalid_api_key` or `invalid_audio`, or None. Only a short plain token (at most 64 letters, digits and `_.:-`) counts; `reason` and `headers` have the value as sent
  * `data` \- The body parsed as JSON, or None if it is not JSON
  * `reason` \- Machine-readable reason from the body’s `reason` or `code`, such as `draft_changed` or `concurrency_limit_exceeded`, or None
  * `errors` \- The invalid fields the body names (usually a 422), or an empty list
  * `retry_after` \- Seconds to wait before calling again, if the API said so
  * `request_id` \- `headers["x-request-id"]` or the body’s `request_id`, or None



## BadRequestError Objects
    
    
    class BadRequestError(APIError)
    

Raised when the API rejects the request as invalid (400).

## AuthenticationError Objects
    
    
    class AuthenticationError(APIError)
    

Raised when authentication fails (401).

## PaymentRequiredError Objects
    
    
    class PaymentRequiredError(APIError)
    

Raised when the account has no credit or plan for the request (402).

## PermissionError Objects
    
    
    class PermissionError(APIError)
    

Raised when permission is denied (403).

## NotFoundError Objects
    
    
    class NotFoundError(APIError)
    

Raised when a resource is not found (404).

## ConflictError Objects
    
    
    class ConflictError(APIError)
    

Raised when the request conflicts with the current state (409). `reason` says with what, such as `draft_changed`.

## UnprocessableEntityError Objects
    
    
    class UnprocessableEntityError(APIError)
    

Raised when the API cannot process the request’s values (422).

## RateLimitError Objects
    
    
    class RateLimitError(APIError)
    

Raised when rate limit is exceeded (429).

## ServerError Objects
    
    
    class ServerError(APIError)
    

Raised when the server encounters an error (5xx).

## APIConnectionError Objects
    
    
    class APIConnectionError(FishAudioError, httpx.TransportError)
    

Raised when the connection to the API fails or breaks: refused, DNS, TLS, or lost in the middle of a response or a WebSocket session. The httpx (or httpx-ws) error is the `__cause__`. The error raised is also an instance of that error’s class (`httpx.ConnectError`, `httpx.ReadError`, …), so code that caught httpx’s errors keeps working.

## APITimeoutError Objects
    
    
    class APITimeoutError(APIConnectionError, httpx.TimeoutException)
    

Raised when a request or a WebSocket handshake times out. Also an `httpx.TimeoutException`.

## BatchTimeoutError Objects
    
    
    class BatchTimeoutError(FishAudioError, TimeoutError)
    

Raised when a test batch is still running after the time that `client.agents.tests.batches.wait` was given. The batch goes on running. Also a `TimeoutError`. **Attributes** :

  * `batch` \- The batch as it was last read, with its counts



## WebSocketError Objects
    
    
    class WebSocketError(FishAudioError)
    

Raised when WebSocket connection or streaming fails.

## WebSocketConnectionError Objects
    
    
    class WebSocketConnectionError(WebSocketError, APIConnectionError)
    

Raised when a WebSocket session’s connection is lost. Both a `WebSocketError` and an `APIConnectionError`.

## ASRRealtimeError Objects
    
    
    class ASRRealtimeError(WebSocketError)
    

Raised when a realtime speech-to-text session ends with an error. **Attributes** :

  * `message` \- A short English description, for humans
  * `error_type` \- Machine-readable error type from the server’s error event (e.g., “invalid_config”, “idle_timeout”). None if the connection closed without one. Also available as `error_code`, which is None when it is not a short plain token, as on `APIError`
  * `code` \- HTTP-style status from the server’s error event. None if not sent
  * `request_id` \- Identifier of the request; quote it when reporting a problem
  * `close_code` \- WebSocket close code (e.g., 4400, 4408, 1012). None if the error was raised before the connection closed



## DuplexError Objects
    
    
    class DuplexError(WebSocketError)
    

Raised when a Duplex session ends with an error, or a sender cannot send. **Attributes** :

  * `message` \- A short English description, for humans
  * `code` \- The server’s error code (e.g., “invalid_session_start”). None if the server sent no error event
  * `recoverable` \- The error event’s `recoverable`. None without one
  * `close_code` \- WebSocket close code (e.g., 4400, 4408). None if the session ended before a close arrived
  * `session_id` \- From `session.started`. None before it



## TTSStreamError Objects
    
    
    class TTSStreamError(FishAudioError)
    

Raised when a text-to-speech stream with timestamps (`tts.stream_with_timestamps()`, `tts.convert_with_timestamps()`) fails after its response headers arrived. Check `kind`, not the message. **Attributes** :

  * `kind` \- Why the stream failed; stable, unlike the message. It is `"server_error"` when the API reported an error inside the stream (an `error` event), `"malformed_event"` when the API sent an event the SDK cannot read, `"incomplete"` when the stream ended in the middle of an event, so the audio is incomplete, and `"closed"` when `collect()` cannot return the whole result, because the stream was closed before its end.
  * `trace_id` \- The `x-fish-trace-id` of the stream’s response, or None, as on `APIError`



## ValidationError Objects
    
    
    class ValidationError(FishAudioError)
    

Raised when request validation fails.

## DependencyError Objects
    
    
    class DependencyError(FishAudioError)
    

Raised when a required dependency is missing.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/python/exceptions.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/python/exceptions)

[Utils](https://docs.fish.audio/api-reference/sdk/python/utils)[Legacy](https://docs.fish.audio/archive/python-sdk-legacy)
