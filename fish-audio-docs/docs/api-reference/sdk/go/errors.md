---
url: https://docs.fish.audio/api-reference/sdk/go/errors/
title: Errors - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:16.574195+00:00
---

# Errors - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/go/errors/

## On this page

Back to top

  * fishaudio
  * type APIError
    * func (*APIError) Error
    * func (*APIError) IsFishAudioError
  * type ASRRealtimeError
    * func (*ASRRealtimeError) Error
    * func (*ASRRealtimeError) IsFishAudioError
  * type AuthenticationError
    * func (*AuthenticationError) Unwrap
  * type BadRequestError
    * func (*BadRequestError) Unwrap
  * type ConflictError
    * func (*ConflictError) Unwrap
  * type FieldError
  * type FishAudioError
  * type NotFoundError
    * func (*NotFoundError) Unwrap
  * type PaymentRequiredError
    * func (*PaymentRequiredError) Unwrap
  * type PermissionError
    * func (*PermissionError) Unwrap
  * type RateLimitError
    * func (*RateLimitError) Unwrap
  * type ServerError
    * func (*ServerError) Unwrap
  * type ValidationError
    * func (*ValidationError) Unwrap
  * type WebSocketError
    * func (*WebSocketError) Error
    * func (*WebSocketError) IsFishAudioError
    * func (*WebSocketError) Unwrap



Go SDK

# Errors

Copy pageCopy page

The errors the Go SDK returns

Copy pageCopy page

# fishaudio
    
    
    import "github.com/fishaudio/fish-audio-go"
    

## type APIError

APIError is raised when the API returns an error response.
    
    
    type APIError struct {
        StatusCode int
        Message    string
        Body       string
        // Header holds the headers of the error response.
        Header http.Header `json:"-"`
        // Reason is the machine-readable cause the API gives, such as
        // "agent_not_published" or "idempotency_key_conflict": the body's
        // "reason", else its "code". Empty when the body has neither.
        Reason string `json:"-"`
        // Errors lists the fields that failed validation, from a 422 body: the
        // entries that are objects with a field or a message.
        Errors []FieldError `json:"-"`
        // RetryAfter is how long the API asks the caller to wait before sending
        // again, from the Retry-After header or the body's "retry_after";
        // absent when it asks for nothing.
        RetryAfter Opt[time.Duration] `json:"-"`
        // RequestID identifies the request to Fish Audio support: the
        // x-request-id header, else the body's "request_id".
        RequestID string `json:"-"`
        // TraceID is the x-fish-trace-id header, which speech and transcription
        // requests have. Include it when you contact support. Empty when the
        // response has none of at most 128 printable ASCII characters without a
        // space; Header has what was sent. For an error status or a redirect of
        // client.Agents, Auth.Tokens.Create and Client.Request it is also empty
        // when it contains the API key.
        TraceID string `json:"-"`
        // ErrorCode is the API's machine-readable code, such as
        // "invalid_api_key" or "invalid_audio": the x-fish-error-code header,
        // else the body's "reason", else its "code". Empty when the response has
        // none of them. Only a short plain token (at most 64 letters, digits and
        // "_.:-") counts; Reason and Header have what was sent. The body is
        // searched up to 64 KiB, and in a refused WebSocket handshake only when it
        // is under 1,024 bytes and its Content-Length shows that it was received
        // whole. An error without a Body has the header's code only. For an error
        // status or a redirect of client.Agents, Auth.Tokens.Create and
        // Client.Request it is also empty when it contains the API key.
        ErrorCode string `json:"-"`
    }
    

### func (*APIError) Error
    
    
    func (e *APIError) Error() string
    

### func (*APIError) IsFishAudioError
    
    
    func (e *APIError) IsFishAudioError()
    

## type ASRRealtimeError

ASRRealtimeError is returned when the server ends a realtime speech-to-text session abnormally: with an error it could not recover from, after server_restarting, or by closing the WebSocket before session_done, with any close code, 1000 included.
    
    
    type ASRRealtimeError struct {
        // Message is a short English description, for humans.
        Message string
        // ErrorType is the server's error type, such as "invalid_config",
        // "idle_timeout" or "server_restarting". Empty when the connection closed
        // without an error message.
        ErrorType string
        // Code is the HTTP-style status of the server's error message, or 0.
        Code int
        // RequestID identifies the session to Fish Audio support.
        RequestID string
        // CloseCode is the WebSocket close code, such as 4400 or 1012, or 0 when
        // the connection did not close with one.
        CloseCode int
    }
    

### func (*ASRRealtimeError) Error
    
    
    func (e *ASRRealtimeError) Error() string
    

### func (*ASRRealtimeError) IsFishAudioError
    
    
    func (e *ASRRealtimeError) IsFishAudioError()
    

## type AuthenticationError

AuthenticationError is raised when authentication fails (401).
    
    
    type AuthenticationError struct {
        *APIError
    }
    

### func (*AuthenticationError) Unwrap
    
    
    func (e *AuthenticationError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type BadRequestError

BadRequestError is raised when the API refuses the request as invalid (400), such as a parameter value it does not accept.
    
    
    type BadRequestError struct {
        *APIError
    }
    

### func (*BadRequestError) Unwrap
    
    
    func (e *BadRequestError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type ConflictError

ConflictError is raised when the request conflicts with the state of a resource (409), such as a session for an agent that is not published, or a call whose idempotency key belongs to a request still in progress. Reason says which, when the API sends one: agent_not_published for a call. For a session it sends none: Reason is empty, and Message is “Agent has no published version”.
    
    
    type ConflictError struct {
        *APIError
    }
    

### func (*ConflictError) Unwrap
    
    
    func (e *ConflictError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type FieldError

FieldError is one field that failed validation, in the API’s 422 body.
    
    
    type FieldError struct {
        Field string `json:"field"`
        // In is where the field was sent, such as "query" or "body".
        In      string `json:"in"`
        Code    string `json:"code"`
        Message string `json:"message"`
    }
    

## type FishAudioError

FishAudioError marks the error types of the SDK: *APIError and the typed errors that wrap it, *APIConnectionError, *WebSocketError, *ASRRealtimeError, *BatchTimeoutError, the errors of client.Agents’s own checks of a call, and input errors for invalid header names or values on any service. Match it with errors.As. Not every error a call returns is one: an ended context of the caller’s, some checks of a call’s arguments, and some failures while a response that has arrived is read come without it, so check err != nil to catch every failure.
    
    
    type FishAudioError interface {
        IsFishAudioError()
        // contains filtered or unexported methods
    }
    

## type NotFoundError

NotFoundError is raised when a resource is not found (404).
    
    
    type NotFoundError struct {
        *APIError
    }
    

### func (*NotFoundError) Unwrap
    
    
    func (e *NotFoundError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type PaymentRequiredError

PaymentRequiredError is raised when the account has not enough API credit for the request, or the API key reached its spend limit (402).
    
    
    type PaymentRequiredError struct {
        *APIError
    }
    

### func (*PaymentRequiredError) Unwrap
    
    
    func (e *PaymentRequiredError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type PermissionError

PermissionError is raised when permission is denied (403).
    
    
    type PermissionError struct {
        *APIError
    }
    

### func (*PermissionError) Unwrap
    
    
    func (e *PermissionError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type RateLimitError

RateLimitError is raised when rate limit is exceeded (429).
    
    
    type RateLimitError struct {
        *APIError
    }
    

### func (*RateLimitError) Unwrap
    
    
    func (e *RateLimitError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type ServerError

ServerError is raised when the server encounters an error (5xx).
    
    
    type ServerError struct {
        *APIError
    }
    

### func (*ServerError) Unwrap
    
    
    func (e *ServerError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type ValidationError

ValidationError is raised when request validation fails (422).
    
    
    type ValidationError struct {
        *APIError
    }
    

### func (*ValidationError) Unwrap
    
    
    func (e *ValidationError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type WebSocketError

WebSocketError is a WebSocket failure. A header name or value that is invalid, such as a value with a line break inside it, is not one: every stream returns it before the handshake as an input error, which matches FishAudioError but not *WebSocketError. On a TTS WebSocket stream it is the error of a stream that the server ended with an error. For a server “error” message, Message is the message’s text, or a text of the SDK’s own when it has none; for a “finish” message with the reason “error” it is always the SDK’s own text. A TTS stream can also fail with the error of the connection or of a send, which are not WebSocketErrors, so check for any non-nil error. On a realtime speech-to-text session it is a failure on the SDK’s side of the connection: the dial, a send, a ping or pong, a lost connection, a message that cannot be decoded, or a send after the session ended. Err is the underlying error, if any; for a dial that failed on its own, not by the end of the context, Err is an *APIConnectionError around the dial’s error. An error the server reports, or a close by the server before session_done, is an ASRRealtimeError.
    
    
    type WebSocketError struct {
        Message string
        // Err is the underlying error, if any.
        Err error
    }
    

### func (*WebSocketError) Error
    
    
    func (e *WebSocketError) Error() string
    

### func (*WebSocketError) IsFishAudioError
    
    
    func (e *WebSocketError) IsFishAudioError()
    

### func (*WebSocketError) Unwrap
    
    
    func (e *WebSocketError) Unwrap() error
    

Unwrap returns the underlying error, if any.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/go/errors.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/go/errors)

[Webhooks](https://docs.fish.audio/api-reference/sdk/go/webhooks)
