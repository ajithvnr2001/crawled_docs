---
url: https://docs.fish.audio/api-reference/sdk/go/api-reference/
title: API Reference - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-03T09:16:17.595932+00:00
---

# API Reference - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/go/api-reference/

## On this page

Back to top

  * fishaudio
  * Constants
  * func Bool
  * type APIError
    * func (*APIError) Error
    * func (*APIError) IsFishAudioError
  * type ASRCommittedEvent
    * func (*ASRCommittedEvent) EventType
  * type ASRConfigureParams
  * type ASRConfiguredEvent
    * func (*ASRConfiguredEvent) EventType
  * type ASRContext
  * type ASRContextItem
  * type ASRContextRole
  * type ASRDraftEvent
    * func (*ASRDraftEvent) EventType
  * type ASREOTProbEvent
    * func (*ASREOTProbEvent) EventType
  * type ASREagerEndOfTurnEvent
    * func (*ASREagerEndOfTurnEvent) EventType
  * type ASRErrorEvent
    * func (*ASRErrorEvent) EventType
  * type ASREvent
  * type ASRLimits
  * type ASRModel
  * type ASRProgressEvent
    * func (*ASRProgressEvent) EventType
  * type ASRRealtimeError
    * func (*ASRRealtimeError) Error
    * func (*ASRRealtimeError) IsFishAudioError
  * type ASRRealtimeParams
  * type ASRRealtimeStream
    * func (*ASRRealtimeStream) AddContext
    * func (*ASRRealtimeStream) AgentSpeaking
    * func (*ASRRealtimeStream) Close
    * func (*ASRRealtimeStream) Configure
    * func (*ASRRealtimeStream) Done
    * func (*ASRRealtimeStream) Err
    * func (*ASRRealtimeStream) Event
    * func (*ASRRealtimeStream) Finalize
    * func (*ASRRealtimeStream) Keepalive
    * func (*ASRRealtimeStream) Next
    * func (*ASRRealtimeStream) ReplaceContext
  * type ASRResponse
  * type ASRResults
  * type ASRSegment
  * type ASRService
    * func (*ASRService) StreamWebSocket
    * func (*ASRService) Transcribe
  * type ASRSessionDoneEvent
    * func (*ASRSessionDoneEvent) EventType
  * type ASRSessionStartedEvent
    * func (*ASRSessionStartedEvent) EventType
  * type ASRSessionStats
  * type ASRSpeechStartEvent
    * func (*ASRSpeechStartEvent) EventType
  * type ASRTurnDetection
  * type ASRTurnDetectionMode
  * type ASRTurnResumedEvent
    * func (*ASRTurnResumedEvent) EventType
  * type ASRUserBackchannelEvent
    * func (*ASRUserBackchannelEvent) EventType
  * type ASRUserTurnTakenEvent
    * func (*ASRUserTurnTakenEvent) EventType
  * type ASRVADEvent
    * func (*ASRVADEvent) EventType
  * type ASRWord
  * type AccountService
    * func (*AccountService) GetCredits
    * func (*AccountService) GetPackage
  * type AudioFormat
  * type AudioStream
    * func (*AudioStream) Bytes
    * func (*AudioStream) Close
    * func (*AudioStream) Collect
    * func (*AudioStream) Err
    * func (*AudioStream) Next
    * func (*AudioStream) Read
  * type AuthenticationError
    * func (*AuthenticationError) Unwrap
  * type Author
  * type Client
    * func NewClient
    * func (*Client) Close
  * type ClientOption
    * func WithAPIKey
    * func WithBaseURL
    * func WithHTTPClient
    * func WithTimeout
  * type ConvertParams
  * type CreateVoiceParams
  * type Credits
  * type FishAudioError
  * type GetCreditsParams
  * type LatencyMode
  * type ListVoicesParams
  * type Model
  * type ModelState
  * type NotFoundError
    * func (*NotFoundError) Unwrap
  * type Package
  * type PaginatedResponse
  * type PermissionError
    * func (*PermissionError) Unwrap
  * type Prosody
  * type RateLimitError
    * func (*RateLimitError) Unwrap
  * type ReferenceAudio
  * type RequestOptions
  * type Sample
  * type ServerError
    * func (*ServerError) Unwrap
  * type StreamParams
  * type TTSConfig
  * type TTSService
    * func (*TTSService) Convert
    * func (*TTSService) Stream
    * func (*TTSService) StreamWebSocket
  * type TrainMode
  * type TranscribeParams
  * type UpdateVoiceParams
  * type ValidationError
    * func (*ValidationError) Unwrap
  * type Visibility
  * type Voice
  * type VoicesService
    * func (*VoicesService) Create
    * func (*VoicesService) Delete
    * func (*VoicesService) Get
    * func (*VoicesService) List
    * func (*VoicesService) Update
  * type WebSocketAudioStream
    * func (*WebSocketAudioStream) Bytes
    * func (*WebSocketAudioStream) Close
    * func (*WebSocketAudioStream) Collect
    * func (*WebSocketAudioStream) Err
    * func (*WebSocketAudioStream) Next
    * func (*WebSocketAudioStream) Read
  * type WebSocketError
    * func (*WebSocketError) Error
    * func (*WebSocketError) IsFishAudioError
    * func (*WebSocketError) Unwrap
  * type WebSocketOptions
    * func DefaultWebSocketOptions



Go SDK

# API Reference

Copy pageCopy page

Complete reference for Fish Audio Go SDK

Copy pageCopy page

# fishaudio
    
    
    import "github.com/fishaudio/fish-audio-go"
    

## Constants
    
    
    const (
        // DefaultBaseURL is the default Fish Audio API base URL.
        DefaultBaseURL = "https://api.fish.audio"
    
        // DefaultTimeout is the default request timeout.
        DefaultTimeout = 240 * time.Second
    
        // Version is the SDK version.
        Version = "1.3.1" // x-release-please-version
    )
    

## func Bool
    
    
    func Bool(v bool) *bool
    

Bool returns a pointer to v. Optional boolean settings are pointers so that “not set” (nil, the server default applies) differs from false.

## type APIError

APIError is raised when the API returns an error response.
    
    
    type APIError struct {
        StatusCode int
        Message    string
        Body       string
        // Header holds the headers of the error response.
        Header http.Header `json:"-"`
    }
    

### func (*APIError) Error
    
    
    func (e *APIError) Error() string
    

### func (*APIError) IsFishAudioError
    
    
    func (e *APIError) IsFishAudioError()
    

## type ASRCommittedEvent

ASRCommittedEvent is the final transcript of a turn. Every turn has exactly one.
    
    
    type ASRCommittedEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
        // Text is the final transcript. It can contain speaker tags such as
        // "<|speaker:0|>" (unless Results.Diarize is false) and sound tags such as
        // "[laughter]" (unless Results.TagAudioEvents is false). Can be empty.
        Text string `msgpack:"text"`
        // Words has word timings when Results.IgnoreTimestamps is false.
        Words        []ASRWord `msgpack:"words"`
        Language     string    `msgpack:"language"`
        LanguageCode string    `msgpack:"language_code"`
        AudioStartMS int       `msgpack:"audio_start_ms"`
        AudioEndMS   int       `msgpack:"audio_end_ms"`
        // Reason is why the turn ended: "eot", "finalize", "silence_timeout",
        // "max_turn_duration" or "audio_done". Treat an unknown value like "eot".
        Reason string `msgpack:"reason"`
        // Degraded is true when the final pass failed and the text comes from the
        // last draft.
        Degraded bool `msgpack:"degraded"`
        // UserTurn is true for the user's turn. Decide whether to answer by this
        // field. It is true when the server leaves it out.
        UserTurn bool `msgpack:"user_turn"`
        // TurnKind is "user", "backchannel" or "other".
        TurnKind         string `msgpack:"turn_kind"`
        AudioReceivedMS  int    `msgpack:"audio_received_ms"`
        AudioProcessedMS int    `msgpack:"audio_processed_ms"`
        AudioCommittedMS int    `msgpack:"audio_committed_ms"`
    }
    

### func (*ASRCommittedEvent) EventType
    
    
    func (*ASRCommittedEvent) EventType() string
    

## type ASRConfigureParams

ASRConfigureParams changes settings during a session. Everything left out keeps its current value.
    
    
    type ASRConfigureParams struct {
        // TurnDetection changes turn detection. Switching Mode without
        // SilenceTimeoutMS resets the timeout to the new mode's default.
        TurnDetection *ASRTurnDetection
        // Results changes what the server sends back.
        Results *ASRResults
        // Terms replaces the list of terms. nil keeps the current list; an empty,
        // non-nil slice clears it.
        Terms []string
    }
    

## type ASRConfiguredEvent

ASRConfiguredEvent is the reply to ASRRealtimeStream.Configure.
    
    
    type ASRConfiguredEvent struct {
        Seq int `msgpack:"seq"`
        // OK is false when nothing changed; Message says why.
        OK  bool `msgpack:"ok"`
        // Config is the configuration in effect.
        Config map[string]interface{} `msgpack:"config"`
        // Message says why the change was refused, in English, for humans.
        Message string `msgpack:"message"`
    }
    

### func (*ASRConfiguredEvent) EventType
    
    
    func (*ASRConfiguredEvent) EventType() string
    

## type ASRContext

ASRContext gives the model context when a session starts.
    
    
    type ASRContext struct {
        // History is earlier conversation, oldest first, up to 32 items.
        History []ASRContextItem `msgpack:"history,omitempty"`
        // Terms are names, products and jargon to recognize: up to 100 terms of
        // up to 32 characters.
        Terms []string `msgpack:"terms,omitempty"`
    }
    

## type ASRContextItem

ASRContextItem is one line of conversation, used as context for recognition.
    
    
    type ASRContextItem struct {
        // Role is who said it.
        Role ASRContextRole `msgpack:"role"`
        // Text is what was said, up to 2000 characters.
        Text string `msgpack:"text"`
    }
    

## type ASRContextRole

ASRContextRole is the speaker of an ASRContextItem.
    
    
    type ASRContextRole string
    
    
    
    const (
        ASRContextRoleUser      ASRContextRole = "user"
        ASRContextRoleAssistant ASRContextRole = "assistant"
    )
    

## type ASRDraftEvent

ASRDraftEvent is a live draft of the open turn, sent when Results.Drafts is on. It is not final: take the final text from ASRCommittedEvent.
    
    
    type ASRDraftEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
        // Text is the whole turn so far. It replaces the previous draft.
        Text string `msgpack:"text"`
        // SettledText is the beginning of Text that the server is confident will
        // not change. Often empty.
        SettledText string `msgpack:"settled_text"`
        // Language is the English name of the detected language, if identified.
        Language string `msgpack:"language"`
        // LanguageCode is the ISO 639-1 code of the detected language, if identified.
        LanguageCode string `msgpack:"language_code"`
        // AudioMS is the audio position the draft covers up to.
        AudioMS          int `msgpack:"audio_ms"`
        AudioReceivedMS  int `msgpack:"audio_received_ms"`
        AudioProcessedMS int `msgpack:"audio_processed_ms"`
        AudioCommittedMS int `msgpack:"audio_committed_ms"`
    }
    

### func (*ASRDraftEvent) EventType
    
    
    func (*ASRDraftEvent) EventType() string
    

## type ASREOTProbEvent

ASREOTProbEvent reports the end-of-turn likelihood, sent when Results.EOTEvents is on.
    
    
    type ASREOTProbEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
        AudioMS   int `msgpack:"audio_ms"`
        // Prob is the likelihood that the turn has ended, from 0 to 1.
        Prob float64 `msgpack:"prob"`
    }
    

### func (*ASREOTProbEvent) EventType
    
    
    func (*ASREOTProbEvent) EventType() string
    

## type ASREagerEndOfTurnEvent

ASREagerEndOfTurnEvent says the turn has probably ended, sent when TurnDetection.Eager is on. Start preparing a response; ASRTurnResumedEvent cancels it.
    
    
    type ASREagerEndOfTurnEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
        // Text is exactly what ASRCommittedEvent will say unless
        // ASRTurnResumedEvent follows. Can be empty.
        Text         string `msgpack:"text"`
        Language     string `msgpack:"language"`
        LanguageCode string `msgpack:"language_code"`
        AudioMS      int    `msgpack:"audio_ms"`
    }
    

### func (*ASREagerEndOfTurnEvent) EventType
    
    
    func (*ASREagerEndOfTurnEvent) EventType() string
    

## type ASRErrorEvent

ASRErrorEvent is an error the session survived (Recoverable is true), for example an audio message that was dropped. An error that ends the session is not delivered as an event: it is returned by ASRRealtimeStream.Err as an *ASRRealtimeError.
    
    
    type ASRErrorEvent struct {
        Seq int `msgpack:"seq"`
        // Code is an HTTP-style status.
        Code int `msgpack:"code"`
        // ErrorType identifies the error, such as "invalid_request". Match on
        // this field, not on Message.
        ErrorType string `msgpack:"error_type"`
        // Message is a short English description, for humans.
        Message   string `msgpack:"message"`
        RequestID string `msgpack:"request_id"`
        // Recoverable is true when the session continues. "server_restarting" is
        // recoverable but is followed by close code 1012: reconnect.
        Recoverable bool `msgpack:"recoverable"`
    }
    

### func (*ASRErrorEvent) EventType
    
    
    func (*ASRErrorEvent) EventType() string
    

## type ASREvent

ASREvent is a message from the server in a realtime speech-to-text session. Use a type switch on the concrete event types:
    
    
    switch e := stream.Event().(type) {
    case *fishaudio.ASRDraftEvent:
        fmt.Println("...", e.Text)
    case *fishaudio.ASRCommittedEvent:
        fmt.Println(e.Text)
    }
    

Fields the server left out have their zero value.
    
    
    type ASREvent interface {
        // EventType returns the message type on the wire, such as "committed".
        EventType() string
    }
    

## type ASRLimits

ASRLimits are the limits of a session.
    
    
    type ASRLimits struct {
        // MaxSessionMS is the maximum session length in milliseconds.
        MaxSessionMS int `msgpack:"max_session_ms"`
        // MaxTurnMS is the maximum turn length in milliseconds.
        MaxTurnMS int `msgpack:"max_turn_ms"`
        // MaxFrameBytes is the maximum size of one message in bytes.
        MaxFrameBytes int `msgpack:"max_frame_bytes"`
    }
    

## type ASRModel

ASRModel specifies a speech-to-text model.
    
    
    type ASRModel string
    
    
    
    const (
        // ASRModelTranscribe1 is the API's default model for file transcription.
        // It is deprecated and retires on 2026-12-31; after that date, the
        // requests it serves, including those with no model header, are served by
        // transcribe-2-pro.
        ASRModelTranscribe1 ASRModel = "transcribe-1"
        // ASRModelTranscribe1Pro is the Transcribe 1 Pro model for file transcription.
        ASRModelTranscribe1Pro ASRModel = "transcribe-1-pro"
        // ASRModelTranscribe2Pro is the recommended model for file transcription.
        ASRModelTranscribe2Pro ASRModel = "transcribe-2-pro"
        // ASRModelTranscribeStream1 is the realtime model (Preview), used by
        // ASRService.StreamWebSocket.
        ASRModelTranscribeStream1 ASRModel = "transcribe-stream-1"
    )
    

## type ASRProgressEvent

ASRProgressEvent carries watermarks only, sent every 5 seconds while the client sends nothing.
    
    
    type ASRProgressEvent struct {
        Seq              int `msgpack:"seq"`
        AudioReceivedMS  int `msgpack:"audio_received_ms"`
        AudioProcessedMS int `msgpack:"audio_processed_ms"`
        AudioCommittedMS int `msgpack:"audio_committed_ms"`
    }
    

### func (*ASRProgressEvent) EventType
    
    
    func (*ASRProgressEvent) EventType() string
    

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
    

## type ASRRealtimeParams

ASRRealtimeParams contains parameters for a realtime speech-to-text session. The zero value is a valid session: 16 kHz audio, auto turn detection, and the server’s defaults for everything else.
    
    
    type ASRRealtimeParams struct {
        // Model is the realtime model, sent as the "model" header.
        // Default: ASRModelTranscribeStream1.
        Model ASRModel
        // SampleRate is the sample rate of your audio in Hz: 8000, 12000, 16000,
        // 22050, 24000, 32000, 44100 or 48000. The server converts it, so do not
        // resample. Default: 16000.
        SampleRate int
        // TurnDetection configures when a turn ends.
        TurnDetection *ASRTurnDetection
        // Results selects what the server sends back. Transcripts carry speaker
        // tags such as "<|speaker:0|>" unless Results.Diarize is Bool(false).
        Results *ASRResults
        // Context gives the model vocabulary and earlier conversation.
        Context *ASRContext
        // ClientReferenceID is your own ID for the session, up to 256 characters.
        ClientReferenceID string
    }
    

## type ASRRealtimeStream

ASRRealtimeStream is a realtime speech-to-text session. Iterate it with Next, Event and Err from one goroutine. The control methods (Finalize, AgentSpeaking, AddContext, ReplaceContext, Configure, Keepalive) and Close are safe to call from any goroutine. A control message applies at its position in the audio stream: it is sent after every chunk the session has already taken from the audio channel, and before the chunks still waiting in it, because a waiting control message is always picked before more audio. With an unbuffered channel, a chunk is taken when your send on the channel returns, so Finalize called after that send follows the chunk. A chunk offered at the very moment of the call may land on either side. The stream ends when the server sends ASRSessionDoneEvent (after the audio channel is closed), when the session fails, when ctx is canceled, or when Close is called. The connection is closed by then, whichever it was. When the session ends on this side, the SDK first offers the server a close frame, for at most 250 ms if the server has stopped reading; when the server sent the close frame, the reply to it takes at most 1 s.
    
    
    type ASRRealtimeStream struct {
        // Header holds the headers of the handshake response that opened the
        // connection, for example x-fish-trace-id. It stays readable after the
        // session has ended and was closed.
        Header http.Header `json:"-"`
        // contains filtered or unexported fields
    }
    

### func (*ASRRealtimeStream) AddContext
    
    
    func (s *ASRRealtimeStream) AddContext(items ...ASRContextItem) error
    

AddContext adds conversation context, oldest first, up to 32 items: typically each line your agent speaks, as an ASRContextRoleAssistant item, right after the ASRCommittedEvent it answers. Committed user turns are added by the server.

### func (*ASRRealtimeStream) AgentSpeaking
    
    
    func (s *ASRRealtimeStream) AgentSpeaking(speaking bool) error
    

AgentSpeaking tells the server that your voice agent started or stopped speaking, so that it can tell an acknowledgement (“mm-hm”, ASRUserBackchannelEvent) from an interruption (ASRUserTurnTakenEvent). Send it only when the value changes.

### func (*ASRRealtimeStream) Close
    
    
    func (s *ASRRealtimeStream) Close() error
    

Close ends the session now and closes the connection, without waiting for the open turn to be committed. Events not yet read are dropped, and a goroutine blocked in Next returns false. It is safe to call more than once and after the session has ended. To end a session normally instead, close the audio channel and keep reading until Next returns false.

### func (*ASRRealtimeStream) Configure
    
    
    func (s *ASRRealtimeStream) Configure(params *ASRConfigureParams) error
    

Configure changes settings during the session. The server answers with an ASRConfiguredEvent; if any value is invalid, nothing is applied and its OK is false.

### func (*ASRRealtimeStream) Done
    
    
    func (s *ASRRealtimeStream) Done() <-chan struct{}
    

Done returns a channel that is closed when the session has ended, for any reason: session_done, a server error, a lost connection, ctx or Close. From then on the SDK reads no more audio, so a goroutine that sends audio should select on Done next to each send:
    
    
    select {
    case audio <- chunk:
    case <-stream.Done():
        return
    }
    

Events received before the end may still be waiting for Next.

### func (*ASRRealtimeStream) Err
    
    
    func (s *ASRRealtimeStream) Err() error
    

Err returns the error that ended the session, or nil if it ended normally, has not ended, or was ended by Close. It is an *ASRRealtimeError when the server ended the session with an error or closed the connection before session_done (its CloseCode is the code of the close frame), a *WebSocketError when the connection was lost or a write failed, and an error matching ctx.Err() and context.Cause(ctx) (with errors.Is) when ctx ended the session.

### func (*ASRRealtimeStream) Event
    
    
    func (s *ASRRealtimeStream) Event() ASREvent
    

Event returns the event Next advanced to.

### func (*ASRRealtimeStream) Finalize
    
    
    func (s *ASRRealtimeStream) Finalize() error
    

Finalize commits the current turn now. Use it for push-to-talk (ASRTurnDetectionManual) when the button is released.

### func (*ASRRealtimeStream) Keepalive
    
    
    func (s *ASRRealtimeStream) Keepalive() error
    

Keepalive keeps an idle session open. It is rarely needed: the WebSocket pings the SDK sends (WebSocketOptions.PingInterval) count as activity too.

### func (*ASRRealtimeStream) Next
    
    
    func (s *ASRRealtimeStream) Next() bool
    

Next advances to the next event. It returns false when the session has ended; check Err to see whether it ended with an error. Events the server sent before a normal end or a server-side failure are all delivered first, including a turn it commits after the error that ends the session (at the session’s duration limit, for one), and so are the events received before a send failed. After Close, or once a canceled ctx has ended the session, Next returns false at once. What ended the session decides: a ctx canceled after the session had already ended drops nothing.

### func (*ASRRealtimeStream) ReplaceContext
    
    
    func (s *ASRRealtimeStream) ReplaceContext(items ...ASRContextItem) error
    

ReplaceContext drops the items added before with AddContext or ReplaceContext, then adds items.

## type ASRResponse

ASRResponse contains the result of speech-to-text transcription.
    
    
    type ASRResponse struct {
        // Text is the complete transcription of the audio.
        Text string `json:"text"`
        // Duration is the total audio duration in seconds.
        Duration float64 `json:"duration"`
        // Segments contains timestamped text segments.
        Segments []ASRSegment `json:"segments"`
        // RequestID identifies this request; quote it when reporting a problem
        // with a transcription. Empty if the API did not return one.
        RequestID string `json:"request_id,omitempty"`
        // Header holds the headers of the HTTP response, for example
        // x-fish-trace-id.
        Header http.Header `json:"-"`
    }
    

## type ASRResults

ASRResults selects what the server sends back. A nil field is left out, so the server default (in ASRRealtimeParams) or the current value (in ASRConfigureParams) applies.
    
    
    type ASRResults struct {
        // Drafts sends live ASRDraftEvent messages while a turn is open.
        // Default: false.
        Drafts *bool `msgpack:"drafts,omitempty"`
        // IgnoreTimestamps set to false adds Words with timings to
        // ASRCommittedEvent. Default: true.
        IgnoreTimestamps *bool `msgpack:"ignore_timestamps,omitempty"`
        // Diarize controls speaker tags such as "<|speaker:0|>" in the text.
        // Default: true. Set it to Bool(false) for plain text.
        Diarize *bool `msgpack:"diarize,omitempty"`
        // TagAudioEvents controls sound tags such as "[laughter]" in the text.
        // Default: true.
        TagAudioEvents *bool `msgpack:"tag_audio_events,omitempty"`
        // VADEvents sends ASRVADEvent messages. Default: false.
        VADEvents *bool `msgpack:"vad_events,omitempty"`
        // EOTEvents sends ASREOTProbEvent messages. Default: false.
        EOTEvents *bool `msgpack:"eot_events,omitempty"`
    }
    

## type ASRSegment

ASRSegment represents a timestamped segment of transcribed text.
    
    
    type ASRSegment struct {
        // Text is the transcribed text for this segment.
        Text string `json:"text"`
        // Start is the segment start time in seconds.
        Start float64 `json:"start"`
        // End is the segment end time in seconds.
        End float64 `json:"end"`
    }
    

## type ASRService

ASRService provides speech-to-text operations.
    
    
    type ASRService struct {
        // contains filtered or unexported fields
    }
    

### func (*ASRService) StreamWebSocket
    
    
    func (s *ASRService) StreamWebSocket(ctx context.Context, audio <-chan []byte, params *ASRRealtimeParams, opts *WebSocketOptions) (*ASRRealtimeStream, error)
    

StreamWebSocket opens a realtime speech-to-text session and streams audio to it. Send 16-bit little-endian mono PCM on audio, 20-40 ms per chunk for live audio, at params.SampleRate. Close the channel when there is no more audio: the server commits the open turn, sends ASRSessionDoneEvent, and the stream ends. StreamWebSocket returns once the server has started the session, so a refused connection (*AuthenticationError, *RateLimitError, …) or an invalid configuration (*ASRRealtimeError) is returned here. No audio is read before it returns, so the producer can be started after it. A chunk sent on audio belongs to the SDK from then on: it is encoded after the send has returned. Send a new slice each time; do not read into one buffer and send it again. The session can end before the audio does: on a server error, a lost connection, ctx or Close. The SDK then stops reading audio, so a producer must also select on Done, or it blocks on its next send. Read the returned stream with Next, Event and Err:
    
    
    audio := make(chan []byte)
    stream, err := client.ASR.StreamWebSocket(ctx, audio, &fishaudio.ASRRealtimeParams{
        Results: &fishaudio.ASRResults{Drafts: fishaudio.Bool(true), Diarize: fishaudio.Bool(false)},
    }, nil)
    if err != nil {
        return err
    }
    defer stream.Close()
    go func() {
        defer close(audio)
        for chunk := range microphone { // a new slice for each chunk
            select {
            case audio <- chunk:
            case <-stream.Done(): // the session ended early
                return
            }
        }
    }()
    for stream.Next() {
        switch e := stream.Event().(type) {
        case *fishaudio.ASRDraftEvent:
            fmt.Println("...", e.Text)
        case *fishaudio.ASRCommittedEvent:
            fmt.Println(e.Text)
        }
    }
    return stream.Err()
    

Transcripts start with a speaker tag such as ”<|speaker:0|>” unless params.Results.Diarize is Bool(false). Canceling ctx, or reaching its deadline, ends the session at once, at any point from the dial on. The error, returned here or by Err, then matches context.Canceled or context.DeadlineExceeded with errors.Is, and context.Cause(ctx) too: to end a session because the audio source failed, cancel ctx with that error (context.WithCancelCause). This holds whichever way the end of ctx surfaced, including a connection timeout at ctx’s deadline during the dial; that error stays reachable with errors.As. A session that had already ended keeps its own result. With the default options the SDK sends a WebSocket ping every 20 seconds, which the server counts as activity: a session stays open, and billed, while the audio channel is idle. Close the channel or cancel ctx when your audio source stops, or set opts.PingInterval to 0 to let the server close a session after 30 idle seconds. opts.PingTimeout is not used: a ping that cannot be written ends the session, a missing pong does not.

### func (*ASRService) Transcribe
    
    
    func (s *ASRService) Transcribe(ctx context.Context, audio []byte, params *TranscribeParams) (*ASRResponse, error)
    

Transcribe converts audio to text. Example:
    
    
    audio, _ := os.ReadFile("audio.mp3")
    result, err := client.ASR.Transcribe(ctx, audio, &fishaudio.TranscribeParams{
        Model:    fishaudio.ASRModelTranscribe2Pro,
        Language: "en",
    })
    fmt.Println(result.Text)
    

## type ASRSessionDoneEvent

ASRSessionDoneEvent is the last event of a session that ended normally.
    
    
    type ASRSessionDoneEvent struct {
        Seq   int             `msgpack:"seq"`
        Stats ASRSessionStats `msgpack:"stats"`
    }
    

### func (*ASRSessionDoneEvent) EventType
    
    
    func (*ASRSessionDoneEvent) EventType() string
    

## type ASRSessionStartedEvent

ASRSessionStartedEvent says the session is ready. It is always the first event of a stream.
    
    
    type ASRSessionStartedEvent struct {
        // Seq is the message sequence number, increasing by one per server message.
        Seq int `msgpack:"seq"`
        // SessionID is the session's ID.
        SessionID string `msgpack:"session_id"`
        // RequestID identifies the session to Fish Audio support.
        RequestID string `msgpack:"request_id"`
        // Config is the configuration in effect, with defaults filled in.
        Config map[string]interface{} `msgpack:"config"`
        // Limits are the limits of the session.
        Limits ASRLimits `msgpack:"limits"`
    }
    

### func (*ASRSessionStartedEvent) EventType
    
    
    func (*ASRSessionStartedEvent) EventType() string
    

## type ASRSessionStats

ASRSessionStats summarizes a finished session.
    
    
    type ASRSessionStats struct {
        // AudioMS is the audio received in the session, in milliseconds.
        AudioMS int `msgpack:"audio_ms"`
        // Turns counts every committed turn, user turn or not.
        Turns     int    `msgpack:"turns"`
        RequestID string `msgpack:"request_id"`
    }
    

## type ASRSpeechStartEvent

ASRSpeechStartEvent says a turn opened on voice activity. In auto mode, noise and other voices open turns too: wait for ASRUserTurnTakenEvent before treating it as the user’s turn.
    
    
    type ASRSpeechStartEvent struct {
        Seq int `msgpack:"seq"`
        // TurnIndex is the turn that opened, counting from 0.
        TurnIndex int `msgpack:"turn_index"`
        // AudioMS is where the turn starts, slightly before the speech.
        AudioMS int `msgpack:"audio_ms"`
    }
    

### func (*ASRSpeechStartEvent) EventType
    
    
    func (*ASRSpeechStartEvent) EventType() string
    

## type ASRTurnDetection

ASRTurnDetection configures turn detection. Zero-valued fields are left out, so the server default (in ASRRealtimeParams) or the current value (in ASRConfigureParams) applies.
    
    
    type ASRTurnDetection struct {
        // Mode is the turn detection mode. Default: ASRTurnDetectionAuto.
        Mode ASRTurnDetectionMode `msgpack:"mode,omitempty"`
        // Eager sends ASREagerEndOfTurnEvent in auto mode as soon as a turn has
        // probably ended. Default: false.
        Eager *bool `msgpack:"eager,omitempty"`
        // SilenceTimeoutMS is the silence that ends a turn (vad), or a safety net
        // (auto, manual). Defaults: auto 5000, vad 700, manual 60000.
        SilenceTimeoutMS int `msgpack:"silence_timeout_ms,omitempty"`
    }
    

## type ASRTurnDetectionMode

ASRTurnDetectionMode selects how the server decides that a turn has ended.
    
    
    type ASRTurnDetectionMode string
    
    
    
    const (
        // ASRTurnDetectionAuto lets the server's turn detection decide when the
        // user has finished, and tell user turns from noise and other voices.
        // This is the default.
        ASRTurnDetectionAuto ASRTurnDetectionMode = "auto"
        // ASRTurnDetectionVAD ends a turn after SilenceTimeoutMS of silence.
        ASRTurnDetectionVAD ASRTurnDetectionMode = "vad"
        // ASRTurnDetectionManual ends a turn when you call Finalize (push-to-talk).
        ASRTurnDetectionManual ASRTurnDetectionMode = "manual"
    )
    

## type ASRTurnResumedEvent

ASRTurnResumedEvent says the speaker went on after an ASREagerEndOfTurnEvent: discard that text.
    
    
    type ASRTurnResumedEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
    }
    

### func (*ASRTurnResumedEvent) EventType
    
    
    func (*ASRTurnResumedEvent) EventType() string
    

## type ASRUserBackchannelEvent

ASRUserBackchannelEvent says the user acknowledged (“mm-hm”) without taking the turn, while your agent is speaking (auto mode only). Keep talking.
    
    
    type ASRUserBackchannelEvent struct {
        Seq int `msgpack:"seq"`
        // TurnIndex is the open turn, or the index the next turn will get.
        TurnIndex int `msgpack:"turn_index"`
        // AudioMS is where the acknowledgement is in the audio.
        AudioMS int `msgpack:"audio_ms"`
    }
    

### func (*ASRUserBackchannelEvent) EventType
    
    
    func (*ASRUserBackchannelEvent) EventType() string
    

## type ASRUserTurnTakenEvent

ASRUserTurnTakenEvent says the server judged that the user is taking their turn (auto mode only). For a voice agent that is speaking, this is the signal to stop.
    
    
    type ASRUserTurnTakenEvent struct {
        Seq       int `msgpack:"seq"`
        TurnIndex int `msgpack:"turn_index"`
        // AudioMS is where the server judged that the user took the turn.
        AudioMS int `msgpack:"audio_ms"`
    }
    

### func (*ASRUserTurnTakenEvent) EventType
    
    
    func (*ASRUserTurnTakenEvent) EventType() string
    

## type ASRVADEvent

ASRVADEvent reports voice activity, sent when Results.VADEvents is on.
    
    
    type ASRVADEvent struct {
        Seq     int `msgpack:"seq"`
        AudioMS int `msgpack:"audio_ms"`
        // Score is the voice activity, from 0 to 1.
        Score float64 `msgpack:"score"`
    }
    

### func (*ASRVADEvent) EventType
    
    
    func (*ASRVADEvent) EventType() string
    

## type ASRWord

ASRWord is one word of a committed transcript, with its timing.
    
    
    type ASRWord struct {
        Text    string `msgpack:"text"`
        StartMS int    `msgpack:"start_ms"`
        EndMS   int    `msgpack:"end_ms"`
    }
    

## type AccountService

AccountService provides account and billing operations.
    
    
    type AccountService struct {
        // contains filtered or unexported fields
    }
    

### func (*AccountService) GetCredits
    
    
    func (s *AccountService) GetCredits(ctx context.Context, params *GetCreditsParams) (*Credits, error)
    

GetCredits returns the API credit balance. Example:
    
    
    credits, err := client.Account.GetCredits(ctx, nil)
    fmt.Printf("Available credits: %s\n", credits.Credit)
    

### func (*AccountService) GetPackage
    
    
    func (s *AccountService) GetPackage(ctx context.Context) (*Package, error)
    

GetPackage returns the user’s package information. Example:
    
    
    pkg, err := client.Account.GetPackage(ctx)
    fmt.Printf("Balance: %d/%d\n", pkg.Balance, pkg.Total)
    

## type AudioFormat

AudioFormat specifies the output audio format.
    
    
    type AudioFormat string
    
    
    
    const (
        AudioFormatMP3  AudioFormat = "mp3"
        AudioFormatWAV  AudioFormat = "wav"
        AudioFormatPCM  AudioFormat = "pcm"
        AudioFormatOpus AudioFormat = "opus"
    )
    

## type AudioStream

AudioStream wraps an HTTP response for streaming audio data. It provides two ways to consume audio:

  * Iterate chunk-by-chunk using Next() and Bytes()
  * Collect all chunks at once using Collect()

Example:
    
    
    // Stream chunks
    stream, _ := client.TTS.Stream(ctx, params)
    defer stream.Close()
    for stream.Next() {
        chunk := stream.Bytes()
        // process chunk
    }
    if err := stream.Err(); err != nil {
        // handle error
    }
    
    // Or collect all at once
    stream, _ := client.TTS.Stream(ctx, params)
    audio, err := stream.Collect()
    
    
    
    type AudioStream struct {
        // Header holds the headers of the HTTP response that opened the stream,
        // for example x-fish-trace-id. It stays readable after the stream is
        // closed or has failed.
        Header http.Header `json:"-"`
        // contains filtered or unexported fields
    }
    

### func (*AudioStream) Bytes
    
    
    func (s *AudioStream) Bytes() []byte
    

Bytes returns the current chunk of audio data. Only valid after a successful call to Next().

### func (*AudioStream) Close
    
    
    func (s *AudioStream) Close() error
    

Close closes the underlying response body.

### func (*AudioStream) Collect
    
    
    func (s *AudioStream) Collect() ([]byte, error)
    

Collect reads all remaining audio data and returns it as a single byte slice. This consumes the stream and closes it automatically.

### func (*AudioStream) Err
    
    
    func (s *AudioStream) Err() error
    

Err returns any error that occurred during iteration.

### func (*AudioStream) Next
    
    
    func (s *AudioStream) Next() bool
    

Next advances to the next chunk of audio data. A read can provide a final chunk and a terminal error together. Check Err after iteration.

### func (*AudioStream) Read
    
    
    func (s *AudioStream) Read(p []byte) (n int, err error)
    

Read implements io.Reader interface.

## type AuthenticationError

AuthenticationError is raised when authentication fails (401).
    
    
    type AuthenticationError struct {
        *APIError
    }
    

### func (*AuthenticationError) Unwrap
    
    
    func (e *AuthenticationError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type Author

Author represents voice model author information.
    
    
    type Author struct {
        ID       string `json:"_id"`
        Nickname string `json:"nickname"`
        Avatar   string `json:"avatar"`
    }
    

## type Client

Client is the Fish Audio API client.
    
    
    type Client struct {
    
        // Services
        TTS     *TTSService
        ASR     *ASRService
        Voices  *VoicesService
        Account *AccountService
        // contains filtered or unexported fields
    }
    

### func NewClient
    
    
    func NewClient(opts ...ClientOption) *Client
    

NewClient creates a new Fish Audio API client. If no API key is provided via WithAPIKey, it will fall back to the FISH_API_KEY environment variable.

### func (*Client) Close
    
    
    func (c *Client) Close() error
    

Close closes the HTTP client’s idle connections.

## type ClientOption

ClientOption is a function that configures the Client.
    
    
    type ClientOption func(*Client)
    

### func WithAPIKey
    
    
    func WithAPIKey(apiKey string) ClientOption
    

WithAPIKey sets the API key for authentication.

### func WithBaseURL
    
    
    func WithBaseURL(url string) ClientOption
    

WithBaseURL sets a custom base URL for the API.

### func WithHTTPClient
    
    
    func WithHTTPClient(httpClient *http.Client) ClientOption
    

WithHTTPClient sets the HTTP client the SDK uses for HTTP requests; the SDK never modifies it, and nil means the SDK’s default client. If the client has no Timeout and WithTimeout is not given, the SDK uses a copy of it with DefaultTimeout. Whenever the SDK uses a copy (also with WithTimeout), it takes it in NewClient, so later changes to the client’s fields do not reach the SDK, while the Transport and Jar values the copy holds stay shared.

### func WithTimeout
    
    
    func WithTimeout(timeout time.Duration) ClientOption
    

WithTimeout sets the time limit for each HTTP request, including reading the response body, and wins over the Timeout of a client from WithHTTPClient in either order. WithTimeout(0) means no limit.

## type ConvertParams

ConvertParams contains parameters for TTS conversion.
    
    
    type ConvertParams struct {
        // Text is the text to synthesize into speech (required).
        Text string `json:"text"`
        // Model is the TTS model to use. Options: "s3-pro", "s3-pro-free", "s2.1-pro", "drama-3", "s2-pro", "s1" (retires 2026-12-31, then served by "s3-pro"); "s2.1-pro-free" is the earlier name of "s3-pro-free". Default: "s3-pro".
        Model Model `json:"model,omitempty"`
        // ReferenceID is the voice model ID to use.
        ReferenceID string `json:"reference_id,omitempty"`
        // References is a list of reference audio for voice cloning.
        References []ReferenceAudio `json:"references,omitempty"`
        // Format is the audio output format.
        Format AudioFormat `json:"format,omitempty"`
        // Latency is the generation mode.
        Latency LatencyMode `json:"latency,omitempty"`
        // Language is the BCP-47 tag of the text's language, such as "en", "es-MX"
        // or "zh-CN". It changes how text normalization spells out numbers,
        // dates, units and symbols; it does not change the voice. It is sent as
        // given and the API checks it. When set, it overrides Config.Language;
        // when empty, Config.Language is used. When both are empty, the field is
        // not sent and the API detects the language of each chunk; "auto" asks
        // for detection even when Config.Language is set.
        Language string `json:"language,omitempty"`
        // Speed is a shorthand for setting prosody speed (0.5-2.0).
        Speed float64 `json:"-"`
        // Config provides additional TTS configuration.
        Config *TTSConfig `json:"-"`
    }
    

## type CreateVoiceParams

CreateVoiceParams contains parameters for creating a voice.
    
    
    type CreateVoiceParams struct {
        // Title is the voice model name (required).
        Title string
        // Voices is a list of audio file bytes for training (required).
        Voices [][]byte
        // Description is the voice description.
        Description string
        // Texts are transcripts for voice samples.
        Texts []string
        // Tags are tags for categorization.
        Tags []string
        // CoverImage is the cover image bytes.
        CoverImage []byte
        // Visibility is the visibility setting. Default: "private".
        Visibility Visibility
        // TrainMode is the training mode. Default: "fast".
        TrainMode TrainMode
        // EnhanceAudioQuality indicates whether to enhance audio quality. Default: true.
        EnhanceAudioQuality *bool
    }
    

## type Credits

Credits represents the user’s API credit balance.
    
    
    type Credits struct {
        ID             string `json:"_id"`
        UserID         string `json:"user_id"`
        Credit         string `json:"credit"`
        CreatedAt      string `json:"created_at"`
        UpdatedAt      string `json:"updated_at"`
        HasPhoneSHA256 *bool  `json:"has_phone_sha256,omitempty"`
        HasFreeCredit  *bool  `json:"has_free_credit,omitempty"`
    }
    

## type FishAudioError

FishAudioError is the base interface for all Fish Audio SDK errors.
    
    
    type FishAudioError interface {
        IsFishAudioError()
        // contains filtered or unexported methods
    }
    

## type GetCreditsParams

GetCreditsParams contains parameters for getting credits.
    
    
    type GetCreditsParams struct {
        // CheckFreeCredit indicates whether to check free credit availability.
        CheckFreeCredit bool
    }
    

## type LatencyMode

LatencyMode specifies the generation latency mode.
    
    
    type LatencyMode string
    
    
    
    const (
        LatencyNormal   LatencyMode = "normal"
        LatencyBalanced LatencyMode = "balanced"
        // LatencyLow gives earlier first audio on s3-pro. It is not available on
        // s3-pro-free, which accepts it without a speed-up; s2.1-pro showed no
        // speed-up either.
        LatencyLow LatencyMode = "low"
    )
    

## type ListVoicesParams

ListVoicesParams contains parameters for listing voices.
    
    
    type ListVoicesParams struct {
        // PageSize is the number of results per page. Default: 10.
        PageSize int
        // PageNumber is the page number (1-indexed). Default: 1.
        PageNumber int
        // Title filters by title.
        Title string
        // Tags filters by tags.
        Tags []string
        // SelfOnly returns only the user's own voices.
        SelfOnly bool
        // AuthorID filters by author ID.
        AuthorID string
        // Language filters by language(s).
        Language []string
        // TitleLanguage filters by title language(s).
        TitleLanguage []string
        // SortBy is the sort field. Options: "task_count", "created_at". Default: "task_count".
        SortBy string
    }
    

## type Model

Model specifies the TTS model to use.
    
    
    type Model string
    
    
    
    const (
        // Deprecated: Use ModelS3Pro instead.
        ModelSpeech15 Model = "speech-1.5"
        // Deprecated: Use ModelS3Pro instead.
        ModelSpeech16 Model = "speech-1.6"
        // ModelS1 is the S1 model.
        //
        // Deprecated: s1 retires on 2026-12-31; after that date, requests that
        // specify it are served by s3-pro. Use ModelS3Pro instead.
        ModelS1 Model = "s1"
        // ModelS2Pro is the previous-generation S2 Pro model.
        ModelS2Pro Model = "s2-pro"
        // ModelS21Pro is the S2.1 Pro model, the SDK default in v1.2.x.
        ModelS21Pro Model = "s2.1-pro"
        // ModelS21ProFree is the earlier name of ModelS3ProFree. The API still
        // accepts it and serves it with s3-pro-free. Use ModelS3ProFree instead.
        ModelS21ProFree Model = "s2.1-pro-free"
        // ModelDrama3 is the Drama 3 model.
        ModelDrama3 Model = "drama-3"
        // ModelS3Pro is the S3 Pro model and the SDK default.
        ModelS3Pro Model = "s3-pro"
        // ModelS3ProFree is the free tier of S3 Pro: the same model at $0 under
        // fair-use limits, for testing and prototyping.
        ModelS3ProFree Model = "s3-pro-free"
    )
    

## type ModelState

ModelState specifies the state of a voice model.
    
    
    type ModelState string
    
    
    
    const (
        ModelStateCreated  ModelState = "created"
        ModelStateTraining ModelState = "training"
        ModelStateTrained  ModelState = "trained"
        ModelStateFailed   ModelState = "failed"
    )
    

## type NotFoundError

NotFoundError is raised when a resource is not found (404).
    
    
    type NotFoundError struct {
        *APIError
    }
    

### func (*NotFoundError) Unwrap
    
    
    func (e *NotFoundError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type Package

Package represents the user’s prepaid package information.
    
    
    type Package struct {
        ID         string  `json:"_id"`
        UserID     string  `json:"user_id"`
        Type       string  `json:"type"`
        Total      int     `json:"total"`
        Balance    int     `json:"balance"`
        CreatedAt  string  `json:"created_at"`
        UpdatedAt  string  `json:"updated_at"`
        FinishedAt *string `json:"finished_at,omitempty"`
    }
    

## type PaginatedResponse

PaginatedResponse wraps paginated API responses.
    
    
    type PaginatedResponse[T any] struct {
        Total int `json:"total"`
        Items []T `json:"items"`
    }
    

## type PermissionError

PermissionError is raised when permission is denied (403).
    
    
    type PermissionError struct {
        *APIError
    }
    

### func (*PermissionError) Unwrap
    
    
    func (e *PermissionError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type Prosody

Prosody contains speech prosody settings (speed and volume).
    
    
    type Prosody struct {
        // Speed is the speech speed multiplier. Range: 0.5-2.0. Default: 1.0.
        Speed float64 `json:"speed,omitempty" msgpack:"speed,omitempty"`
        // Volume is the volume adjustment in decibels. Range: -20.0 to 20.0. Default: 0.0.
        Volume float64 `json:"volume,omitempty" msgpack:"volume,omitempty"`
    }
    

## type RateLimitError

RateLimitError is raised when rate limit is exceeded (429).
    
    
    type RateLimitError struct {
        *APIError
    }
    

### func (*RateLimitError) Unwrap
    
    
    func (e *RateLimitError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type ReferenceAudio

ReferenceAudio contains reference audio for voice cloning.
    
    
    type ReferenceAudio struct {
        // Audio is the audio file bytes for the reference sample.
        Audio []byte `json:"audio" msgpack:"audio"`
        // Text is the transcription of what is spoken in the reference audio.
        Text string `json:"text" msgpack:"text"`
    }
    

## type RequestOptions

RequestOptions holds per-request overrides of client defaults. It is not accepted by any exported method; its Timeout field is not applied.
    
    
    type RequestOptions struct {
        // Timeout is not applied in this version.
        Timeout time.Duration
    
        // AdditionalHeaders are extra headers to include in the request.
        AdditionalHeaders map[string]string
    
        // AdditionalQueryParams are extra query parameters to include.
        AdditionalQueryParams map[string]string
    }
    

## type Sample

Sample represents a sample audio for a voice model.
    
    
    type Sample struct {
        Title  string `json:"title"`
        Text   string `json:"text"`
        TaskID string `json:"task_id"`
        Audio  string `json:"audio"`
    }
    

## type ServerError

ServerError is raised when the server encounters an error (5xx).
    
    
    type ServerError struct {
        *APIError
    }
    

### func (*ServerError) Unwrap
    
    
    func (e *ServerError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type StreamParams

StreamParams contains parameters for TTS streaming.
    
    
    type StreamParams struct {
        // Text is the text to synthesize into speech (required).
        Text string `json:"text"`
        // Model is the TTS model to use. Options: "s3-pro", "s3-pro-free", "s2.1-pro", "drama-3", "s2-pro", "s1" (retires 2026-12-31, then served by "s3-pro"); "s2.1-pro-free" is the earlier name of "s3-pro-free". Default: "s3-pro".
        Model Model `json:"-"`
        // ReferenceID is the voice model ID to use.
        ReferenceID string `json:"reference_id,omitempty"`
        // References is a list of reference audio for voice cloning.
        References []ReferenceAudio `json:"references,omitempty"`
        // Format is the audio output format.
        Format AudioFormat `json:"format,omitempty"`
        // Latency is the generation mode.
        Latency LatencyMode `json:"latency,omitempty"`
        // Language is the BCP-47 tag of the text's language, such as "en", "es-MX"
        // or "zh-CN". It changes how text normalization spells out numbers,
        // dates, units and symbols; it does not change the voice. It is sent as
        // given and the API checks it. When set, it overrides Config.Language;
        // when empty, Config.Language is used. When both are empty, the field is
        // not sent and the API detects the language of each chunk; "auto" asks
        // for detection even when Config.Language is set.
        Language string `json:"language,omitempty"`
        // Speed is a shorthand for setting prosody speed (0.5-2.0).
        Speed float64 `json:"-"`
        // Config provides additional TTS configuration.
        Config *TTSConfig `json:"-"`
    }
    

## type TTSConfig

TTSConfig is reusable configuration for text-to-speech requests.
    
    
    type TTSConfig struct {
        // Model is the TTS model to use. Options: "s3-pro", "s3-pro-free", "s2.1-pro", "drama-3", "s2-pro", "s1" (retires 2026-12-31, then served by "s3-pro"); "s2.1-pro-free" is the earlier name of "s3-pro-free". Default: "s3-pro".
        Model Model `json:"model,omitempty"`
        // Format is the audio output format. Options: "mp3", "wav", "pcm", "opus". Default: "mp3".
        Format AudioFormat `json:"format,omitempty"`
        // SampleRate is the audio sample rate in Hz.
        SampleRate int `json:"sample_rate,omitempty"`
        // MP3Bitrate is the MP3 bitrate in kbps. Options: 64, 128, 192. Default: 128.
        MP3Bitrate int `json:"mp3_bitrate,omitempty"`
        // OpusBitrate is the Opus bitrate in bits per second, used when Format is "opus".
        // Options: -1000 (automatic), 24000, 32000, 48000, 64000. When zero, the field is
        // not sent and the API uses -1000 (automatic).
        OpusBitrate int `json:"opus_bitrate,omitempty"`
        // Normalize indicates whether to normalize/clean the input text. Default: true.
        Normalize *bool `json:"normalize,omitempty"`
        // Language is the BCP-47 tag of the text's language, such as "en", "es-MX"
        // or "zh-CN". See ConvertParams.Language.
        Language string `json:"language,omitempty"`
        // ChunkLength is the text segment size for processing. Range: 100-300. When
        // zero, the field is not sent and the API uses 300.
        ChunkLength int `json:"chunk_length,omitempty"`
        // Latency is the generation mode. Options: "normal", "balanced", "low"
        // (LatencyLow, earlier first audio on s3-pro). Default: "balanced".
        Latency LatencyMode `json:"latency,omitempty"`
        // ReferenceID is the voice model ID from fish.audio.
        ReferenceID string `json:"reference_id,omitempty"`
        // References is a list of reference audio samples for instant voice cloning.
        References []ReferenceAudio `json:"references,omitempty"`
        // Prosody contains speech speed and volume settings.
        Prosody *Prosody `json:"prosody,omitempty"`
        // TopP is the nucleus sampling parameter. Range: 0.0-1.0. Default: 0.7.
        TopP float64 `json:"top_p,omitempty"`
        // Temperature is the randomness in generation. Range: 0.0-1.0. Default: 0.7.
        Temperature float64 `json:"temperature,omitempty"`
    }
    

## type TTSService

TTSService provides text-to-speech operations.
    
    
    type TTSService struct {
        // contains filtered or unexported fields
    }
    

### func (*TTSService) Convert
    
    
    func (s *TTSService) Convert(ctx context.Context, params *ConvertParams) ([]byte, error)
    

Convert generates speech from text and returns the complete audio.

### func (*TTSService) Stream
    
    
    func (s *TTSService) Stream(ctx context.Context, params *StreamParams) (*AudioStream, error)
    

Stream generates speech from text and returns an audio stream.

### func (*TTSService) StreamWebSocket
    
    
    func (s *TTSService) StreamWebSocket(ctx context.Context, textChan <-chan string, params *StreamParams, opts *WebSocketOptions) (*WebSocketAudioStream, error)
    

StreamWebSocket streams text to speech over WebSocket for real-time generation. If the connection cannot be opened or the start message cannot be sent, it returns a nil stream and the error. The textChan receives text chunks to synthesize. Close the channel to end streaming. Returns a WebSocketAudioStream that can be iterated for audio chunks. ctx is passed to the dial, and cancelling it interrupts the start event. It does not end a stream that has started; call Close to stop one.

## type TrainMode

TrainMode specifies the training mode for voice models.
    
    
    type TrainMode string
    
    
    
    const (
        TrainModeFast TrainMode = "fast"
    )
    

## type TranscribeParams

TranscribeParams contains parameters for ASR transcription.
    
    
    type TranscribeParams struct {
        // Model is the ASR model, e.g. ASRModelTranscribe2Pro (recommended). It is
        // sent as the "model" header. If empty, no header is sent and the request
        // runs on the API's default model.
        Model ASRModel
        // Language is the language code (e.g., "en", "zh"). Auto-detected if empty.
        Language string
        // IncludeTimestamps indicates whether to include timestamp information. Default: true.
        IncludeTimestamps *bool
    }
    

## type UpdateVoiceParams

UpdateVoiceParams contains parameters for updating a voice.
    
    
    type UpdateVoiceParams struct {
        // Title is the new title.
        Title string
        // Description is the new description.
        Description string
        // CoverImage is the new cover image bytes.
        CoverImage []byte
        // Visibility is the new visibility setting.
        Visibility Visibility
        // Tags are the new tags.
        Tags []string
    }
    

## type ValidationError

ValidationError is raised when request validation fails (422).
    
    
    type ValidationError struct {
        *APIError
    }
    

### func (*ValidationError) Unwrap
    
    
    func (e *ValidationError) Unwrap() error
    

Unwrap lets errors.As match the embedded *APIError.

## type Visibility

Visibility specifies the visibility of a voice model.
    
    
    type Visibility string
    
    
    
    const (
        VisibilityPublic  Visibility = "public"
        VisibilityUnlist  Visibility = "unlist"
        VisibilityPrivate Visibility = "private"
    )
    

## type Voice

Voice represents a voice model.
    
    
    type Voice struct {
        ID             string     `json:"_id"`
        Type           string     `json:"type"`
        Title          string     `json:"title"`
        Description    string     `json:"description"`
        CoverImage     string     `json:"cover_image"`
        TrainMode      TrainMode  `json:"train_mode"`
        State          ModelState `json:"state"`
        Tags           []string   `json:"tags"`
        Samples        []Sample   `json:"samples"`
        CreatedAt      time.Time  `json:"created_at"`
        UpdatedAt      time.Time  `json:"updated_at"`
        Languages      []string   `json:"languages"`
        Visibility     Visibility `json:"visibility"`
        LockVisibility bool       `json:"lock_visibility"`
        LikeCount      int        `json:"like_count"`
        MarkCount      int        `json:"mark_count"`
        SharedCount    int        `json:"shared_count"`
        TaskCount      int        `json:"task_count"`
        Liked          bool       `json:"liked"`
        Marked         bool       `json:"marked"`
        Author         Author     `json:"author"`
    }
    

## type VoicesService

VoicesService provides voice management operations.
    
    
    type VoicesService struct {
        // contains filtered or unexported fields
    }
    

### func (*VoicesService) Create
    
    
    func (s *VoicesService) Create(ctx context.Context, params *CreateVoiceParams) (*Voice, error)
    

Create creates/clones a new voice.

### func (*VoicesService) Delete
    
    
    func (s *VoicesService) Delete(ctx context.Context, voiceID string) error
    

Delete deletes a voice.

### func (*VoicesService) Get
    
    
    func (s *VoicesService) Get(ctx context.Context, voiceID string) (*Voice, error)
    

Get returns a voice by ID.

### func (*VoicesService) List
    
    
    func (s *VoicesService) List(ctx context.Context, params *ListVoicesParams) (*PaginatedResponse[Voice], error)
    

List returns available voices/models.

### func (*VoicesService) Update
    
    
    func (s *VoicesService) Update(ctx context.Context, voiceID string, params *UpdateVoiceParams) error
    

Update updates voice metadata.

## type WebSocketAudioStream

WebSocketAudioStream wraps WebSocket audio chunks for iteration. A stream that fails reports an error to a caller that reads it to its end: a *WebSocketError when the server ended it with an error, otherwise the error of the connection or of the send that failed, whichever the SDK saw first. Check for any non-nil error from Err, Collect or Read. Use Next, Bytes, Read and Collect from one goroutine. Err and Close may be called from any goroutine. Call Close when you stop reading before the stream has ended; it releases the connection. When Next has returned false, or Read has returned an error or io.EOF, the connection is already closed.
    
    
    type WebSocketAudioStream struct {
        // Header holds the headers of the handshake response that opened the
        // connection, for example x-fish-trace-id. It stays readable after the
        // stream has ended and was closed.
        Header http.Header `json:"-"`
        // contains filtered or unexported fields
    }
    

### func (*WebSocketAudioStream) Bytes
    
    
    func (s *WebSocketAudioStream) Bytes() []byte
    

Bytes returns the current chunk of audio data.

### func (*WebSocketAudioStream) Close
    
    
    func (s *WebSocketAudioStream) Close() error
    

Close ends the stream and releases its connection. When it returns, the connection is closed and the stream’s goroutines have exited. Calls made after that get no more audio: Next returns false, and Read returns the error the stream had already ended with, or io.EOF. A Next or Read that was already waiting in another goroutine returns too; it may still return one chunk, or the error the stream had ended with. If the stream had already ended, Err still returns how it ended. It is safe to call more than once and from any goroutine.

### func (*WebSocketAudioStream) Collect
    
    
    func (s *WebSocketAudioStream) Collect() ([]byte, error)
    

Collect reads all audio chunks and returns them as a single byte slice. If the stream ended with an error it returns that error and no audio.

### func (*WebSocketAudioStream) Err
    
    
    func (s *WebSocketAudioStream) Err() error
    

Err returns the error that ended the stream. It is nil until the caller has reached the end of the audio (Next returned false, or Read returned an error or io.EOF) or has called Close, and nil after a stream that finished normally or that Close ended. It does not wait for audio.

### func (*WebSocketAudioStream) Next
    
    
    func (s *WebSocketAudioStream) Next() bool
    

Next advances to the next chunk of audio data. Returns false when there are no more chunks: the stream finished, failed or was closed. Chunks received before a failure are returned before it.

### func (*WebSocketAudioStream) Read
    
    
    func (s *WebSocketAudioStream) Read(p []byte) (n int, err error)
    

Read implements io.Reader interface. After the audio it returns the error that ended the stream, also after Close, or io.EOF if the stream finished normally or Close ended it.

## type WebSocketError

WebSocketError is a WebSocket failure. On a TTS WebSocket stream it is the error of a stream that the server ended with an error. For a server “error” message, Message is the message’s text, or a text of the SDK’s own when it has none; for a “finish” message with the reason “error” it is always the SDK’s own text. A TTS stream can also fail with the error of the connection or of a send, which are not WebSocketErrors, so check for any non-nil error. On a realtime speech-to-text session it is a failure on the SDK’s side of the connection: the dial, a send, a ping or pong, a lost connection, a message that cannot be decoded, or a send after the session ended. Err is the underlying error, if any. An error the server reports, or a close by the server before session_done, is an ASRRealtimeError.
    
    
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

## type WebSocketOptions

WebSocketOptions configures WebSocket connections.
    
    
    type WebSocketOptions struct {
        // PingTimeout is not used by text to speech in this version.
        // DefaultWebSocketOptions sets it to 20 seconds.
        PingTimeout time.Duration
    
        // PingInterval is not used by text to speech in this version.
        // DefaultWebSocketOptions sets it to 20 seconds.
        PingInterval time.Duration
    
        // MaxMessageSize is the largest message in bytes the SDK reads from the
        // server; it bounds each incoming message, not what the SDK sends. The
        // size is counted on the wire: a compressed message is measured before
        // it is decompressed.
        // Zero means the default (10 MiB). A negative value means no limit.
        MaxMessageSize int64
    
        // ReadBufferSize is the size of the read buffer.
        ReadBufferSize int
    
        // WriteBufferSize is the size of the write buffer.
        WriteBufferSize int
    
        // Header holds extra headers sent on the WebSocket handshake, for
        // example a W3C traceparent. It is copied when the connection is made.
        // Other headers are sent as given, with every value.
        //
        // Three names are handled differently, in any casing:
        //   - Authorization replaces the "Bearer <API key>" the client sends
        //     otherwise. Only the last value of the entry is sent, even when it
        //     is an empty string. An entry with no values is ignored. If the
        //     name appears in more than one casing, the entry whose key sorts
        //     last in byte order and has a value is used.
        //   - model is ignored: the model is the one the stream parameters
        //     choose.
        //   - User-Agent values are appended to the SDK's own User-Agent,
        //     separated by spaces, with keys in byte order.
        Header http.Header
    }
    

### func DefaultWebSocketOptions
    
    
    func DefaultWebSocketOptions() *WebSocketOptions
    

DefaultWebSocketOptions returns WebSocketOptions with default values. Generated by [gomarkdoc](https://github.com/princjef/gomarkdoc)

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/go/api-reference.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/go/api-reference)

[Reference](https://docs.fish.audio/api-reference/sdk/javascript/api-reference)
