---
url: https://docs.fish.audio/api-reference/sdk/python/core/
title: Core - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-07T20:56:43.009061+00:00
---

# Core - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/python/core/

## On this page

Back to top

  * fishaudio.core.websocket_options
    * DEFAULT_MAX_MESSAGE_SIZE_BYTES
    * MESSAGE_TOO_BIG
    * MESSAGE_TOO_BIG_ERROR
  * WebSocketOptions Objects
    * to_httpx_ws_kwargs
    * httpx_ws_kwargs
    * disconnect_message
  * fishaudio.core._sse
  * ServerSentEvent Objects
  * SSEDecoder Objects
    * feed
  * fishaudio.core.omit
  * fishaudio.core.client_wrapper
    * iter_body
    * aiter_body
    * PRODUCT
    * build_user_agent
    * USER_AGENT
    * user_agent
  * BaseClientWrapper Objects
    * get_headers
  * ClientWrapper Objects
    * request
    * client
    * close
  * AsyncClientWrapper Objects
    * request
    * client
    * close
  * fishaudio.core.request_options
  * RequestOptions Objects
    * get_timeout
  * fishaudio.core.iterators
  * AudioStream Objects
    * __init__
    * __iter__
    * close
    * collect
  * AsyncAudioStream Objects
    * __init__
    * __aiter__
    * aclose
    * collect
  * _Timeline Objects
    * duration
  * TTSTimestampStream Objects
    * __init__
    * segments
    * close
    * collect
  * AsyncTTSTimestampStream Objects
    * __init__
    * segments
    * aclose
    * collect
  * fishaudio.core._ws_utils
    * interrupt_writes
    * drain_reader



Reference

# Core

Copy pageCopy page

Copy pageCopy page

# fishaudio.core.websocket_options

WebSocket-level options for WebSocket connections.

#### DEFAULT_MAX_MESSAGE_SIZE_BYTES

The largest message the SDK accepts from the server unless `WebSocketOptions.max_message_size_bytes` says otherwise: 64 MiB. The server sends each piece of audio as one message, and how big that is depends on the request. With `latency="balanced"` or `"low"` a message holds at most about 3 seconds of audio (measured: 512 KiB of PCM at speed 0.5). With `latency="normal"` a message holds a whole generated segment, which grows with the text up to the next sentence break: 540 KB of PCM for ordinary sentences, 7.1 MB for 100 words without punctuation at speed 0.5. httpx-ws 0.10 closes the connection (code 1009) on a larger message than its own default of 64 KiB, which is too small for any of these. 64 MiB is about 12 minutes of 44.1 kHz PCM in one message. It is a guard against a broken server or proxy, not a budget: the SDK holds each message whole anyway, so memory follows what the server sends, and that follows the text you send.

#### MESSAGE_TOO_BIG

WebSocket close code for a message larger than the receiver accepts.

#### MESSAGE_TOO_BIG_ERROR

The error text when httpx-ws closed the connection over a server message.

## WebSocketOptions Objects
    
    
    class WebSocketOptions()
    

Options for configuring WebSocket connections. All options except `additional_headers` are passed to httpx_ws’s connect_ws/aconnect_ws functions when they are set. An option left as None is not passed, so httpx-ws’s own default is used (for `max_message_size_bytes` the SDK’s default, see below). For complete documentation, see <https://frankie567.github.io/httpx-ws/reference/httpx_ws/> **Attributes** :

  * `keepalive_ping_timeout_seconds` \- Maximum delay the client will wait for an answer to its Ping event. If the delay is exceeded, the connection is closed and the SDK raises `WebSocketConnectionError`. Default: 20 seconds.
  * `keepalive_ping_interval_seconds` \- Interval at which the client will automatically send a Ping event to keep the connection alive. Default: 20 seconds. None means the default, so pings cannot be turned off with this option; to make them rare, pass a large interval.
  * `max_message_size_bytes` \- The largest message, in bytes, accepted from the server. A larger one closes the connection with a WebSocketError that says so (with httpx-ws 0.10 and later; older httpx-ws accepts any size). Default: 64 MiB, see `DEFAULT_MAX_MESSAGE_SIZE_BYTES`. The SDK passes this default itself, so httpx-ws’s own default of 64 KiB is never used.
  * `queue_size` \- Size of the queue where received messages will be held until they are consumed. If the queue is full, the client will stop receiving messages from the server until the queue has room available. Default: 512.
  * `additional_headers` \- Extra headers to send on the WebSocket handshake, for example `{"traceparent": ...}`. They are merged as `RequestOptions.additional_headers` are on an HTTP call: an `Authorization` here replaces the API key and a `User-Agent` is appended to the SDK’s own, in any casing; each is sent once, and with two spellings the last one given is used. `model` is always the method’s argument. The dict is not modified.

**Notes** : Descriptions of the httpx_ws options adapted from httpx_ws documentation.

#### to_httpx_ws_kwargs
    
    
    def to_httpx_ws_kwargs() -> dict[str, Any]
    

Convert to kwargs dict for httpx_ws aconnect_ws/connect_ws.

#### httpx_ws_kwargs
    
    
    def httpx_ws_kwargs(ws_options: Optional[WebSocketOptions]) -> dict[str, Any]
    

The httpx-ws connect arguments for `ws_options`, or for the defaults when it is None. Every WebSocket connection of the SDK is opened with these.

#### disconnect_message
    
    
    def disconnect_message(code: int, reason: Optional[str]) -> str
    

The error text for a connection that closed with `code` and `reason` while the SDK still expected messages.

# fishaudio.core._sse

Minimal Server-Sent Events decoder.

## ServerSentEvent Objects
    
    
    class ServerSentEvent(NamedTuple)
    

One dispatched SSE event.

## SSEDecoder Objects
    
    
    class SSEDecoder()
    

Incrementally decode a Server-Sent Events byte stream. Feed raw response bytes with `feed()`; each call returns the events that were completed by those bytes. Lines end with CRLF, LF or CR, the three endings the SSE specification allows; other Unicode line separators stay inside the payload. An event left unterminated when the stream ends is dropped, as the specification requires.

#### feed
    
    
    def feed(chunk: bytes) -> list[ServerSentEvent]
    

Add bytes from the stream and return the events they complete.

# fishaudio.core.omit

OMIT sentinel for distinguishing None from not-provided parameters.

# fishaudio.core.client_wrapper

HTTP client wrapper for managing requests and authentication.

#### iter_body
    
    
    def iter_body(response: httpx.Response) -> Iterator[bytes]
    

`response.iter_bytes()`, with a connection that breaks off raising `APIConnectionError` as on the request itself, with the response’s trace id.

#### aiter_body
    
    
    async def aiter_body(response: httpx.Response) -> AsyncIterator[bytes]
    

`response.aiter_bytes()`, as `iter_body`.

#### PRODUCT

The SDK’s product, `fish-audio-<language>/<version>`: the format every Fish Audio SDK sends, so the API can tell which SDK and version made a request.

#### build_user_agent
    
    
    def build_user_agent(python_version: object, sys_platform: object) -> str
    

Return `fish-audio-python/<version> (python <python version>; <os>)`. Only the runtime, its version and the OS family are included: nothing that identifies a person or machine.

#### USER_AGENT

The User-Agent the SDK sends, computed once at import, e.g. `fish-audio-python/1.6.0 (python 3.12.1; linux)`.

#### user_agent
    
    
    def user_agent(caller: Optional[str] = None) -> str
    

Return the User-Agent to send: the SDK’s own, then `caller` if set. A caller’s value is appended after the SDK’s product and runtime comment rather than allowed to replace them, so an app can name itself without hiding which SDK made the request. A value that already starts with the SDK’s User-Agent is not doubled.

## BaseClientWrapper Objects
    
    
    class BaseClientWrapper()
    

Base wrapper with shared logic for sync/async clients.

#### get_headers
    
    
    def get_headers(
            additional_headers: Optional[dict[str, str]] = None) -> dict[str, str]
    

Build headers including authentication and user agent. A name in `additional_headers` replaces the SDK’s header of that name whatever its case, so the two are never sent side by side. The exception is `User-Agent`: one in `additional_headers` (any casing), or else one set on a user-supplied httpx client, is appended to the SDK’s own. `Authorization` and `User-Agent` are each sent once: given in two spellings, the last one given is used.

## ClientWrapper Objects
    
    
    class ClientWrapper(BaseClientWrapper)
    

Wrapper for httpx.Client that handles authentication and error handling.

#### request
    
    
    def request(method: str,
                path: str,
                *,
                request_options: Optional[RequestOptions] = None,
                stream: bool = False,
                **kwargs: Any) -> httpx.Response
    

Make an HTTP request with error handling. **Arguments** :

  * `method` \- HTTP method (GET, POST, etc.)
  * `path` \- API endpoint path
  * `request_options` \- Optional request-level overrides
  * `stream` \- If True, return as soon as the response headers arrive and leave the body unread. The caller must consume it with `iter_bytes()` and then call `close()` on the response.
  * `**kwargs` \- Additional arguments to pass to httpx.request

**Returns** : httpx.Response object **Raises** :

  * `APIError` \- On non-2xx responses (the subclass for the status)
  * `APIConnectionError` \- If the connection fails, breaks or times out (APITimeoutError)



#### client
    
    
    @property
    def client() -> httpx.Client
    

Get underlying httpx.Client for advanced usage (e.g., WebSockets).

#### close
    
    
    def close() -> None
    

Close the HTTP client.

## AsyncClientWrapper Objects
    
    
    class AsyncClientWrapper(BaseClientWrapper)
    

Wrapper for httpx.AsyncClient that handles authentication and error handling.

#### request
    
    
    async def request(method: str,
                      path: str,
                      *,
                      request_options: Optional[RequestOptions] = None,
                      stream: bool = False,
                      **kwargs: Any) -> httpx.Response
    

Make an async HTTP request with error handling. **Arguments** :

  * `method` \- HTTP method (GET, POST, etc.)
  * `path` \- API endpoint path
  * `request_options` \- Optional request-level overrides
  * `stream` \- If True, return as soon as the response headers arrive and leave the body unread. The caller must consume it with `aiter_bytes()` and then call `aclose()` on the response.
  * `**kwargs` \- Additional arguments to pass to httpx.request

**Returns** : httpx.Response object **Raises** :

  * `APIError` \- On non-2xx responses (the subclass for the status)
  * `APIConnectionError` \- If the connection fails, breaks or times out (APITimeoutError)



#### client
    
    
    @property
    def client() -> httpx.AsyncClient
    

Get underlying httpx.AsyncClient for advanced usage (e.g., WebSockets).

#### close
    
    
    async def close() -> None
    

Close the HTTP client.

# fishaudio.core.request_options

Request-level options for API calls.

## RequestOptions Objects
    
    
    class RequestOptions()
    

Options that can be provided on a per-request basis to override client defaults. **Attributes** :

  * `timeout` \- Override the client’s default timeout (in seconds)
  * `max_retries` \- Not used. The SDK does not retry requests, and the client has no retry setting, so this value is stored but ignored. To retry, catch the error and call again, or pass the client an `httpx_client` whose transport retries, for example `FishAudio(httpx_client=httpx.Client(base_url="https://api.fish.audio", timeout=240.0, transport=httpx.HTTPTransport(retries=3)))`; with `AsyncFishAudio` use `httpx.AsyncClient` and `httpx.AsyncHTTPTransport`. A client you pass in is used as it is, so give it the base URL and timeout. httpx retries only failed connection attempts, not error responses.
  * `additional_headers` \- Additional headers to include in the request
  * `additional_query_params` \- Additional query parameters to include



#### get_timeout
    
    
    def get_timeout() -> Optional[httpx.Timeout]
    

Convert timeout to httpx.Timeout if set.

# fishaudio.core.iterators

Audio stream wrappers with collection utilities.

## AudioStream Objects
    
    
    class AudioStream()
    

Wrapper for sync audio byte streams with collection utilities. This class wraps an iterator of audio bytes and provides a convenient `.collect()` method to gather all chunks into a single bytes object. **Examples** :
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(api_key="...")
    
    # Collect all audio at once
    audio = client.tts.stream(text="Hello!").collect()
    
    # Or stream chunks manually
    for chunk in client.tts.stream(text="Hello!"):
        process_chunk(chunk)
    
    # Use a with-block (or call close()) if you may stop early,
    # so the HTTP connection is released right away
    with client.tts.stream(text="Hello!") as stream:
        for chunk in stream:
            if done(chunk):
                break
    

#### __init__
    
    
    def __init__(iterator: Iterator[bytes],
                 *,
                 on_close: Optional[Callable[[], None]] = None,
                 headers: Optional[httpx.Headers] = None)
    

Initialize the audio iterator wrapper. **Arguments** :

  * `iterator` \- The underlying iterator of audio bytes
  * `on_close` \- Called by close() to release the underlying resource, for example the open HTTP response
  * `headers` \- Headers of the HTTP response that opened the stream



#### __iter__
    
    
    def __iter__() -> Iterator[bytes]
    

Allow direct iteration over audio chunks.

#### close
    
    
    def close() -> None
    

Stop the stream and release the underlying connection. Safe to call more than once, and before iteration has started.

#### collect
    
    
    def collect() -> bytes
    

Collect all audio chunks into a single bytes object. This consumes the iterator and returns all audio data as bytes. After calling this method, the iterator cannot be used again. **Returns** : Complete audio data as bytes **Examples** :
    
    
    audio = client.tts.stream(text="Hello!").collect()
    with open("output.mp3", "wb") as f:
        f.write(audio)
    

## AsyncAudioStream Objects
    
    
    class AsyncAudioStream()
    

Wrapper for async audio byte streams with collection utilities. This class wraps an async iterator of audio bytes and provides a convenient `.collect()` method to gather all chunks into a single bytes object. **Examples** :
    
    
    from fishaudio import AsyncFishAudio
    
    client = AsyncFishAudio(api_key="...")
    
    # Collect all audio at once
    stream = await client.tts.stream(text="Hello!")
    audio = await stream.collect()
    
    # Or stream chunks manually
    async for chunk in await client.tts.stream(text="Hello!"):
        await process_chunk(chunk)
    
    # Use async with (or await aclose()) if you may stop early,
    # so the HTTP connection is released right away
    async with await client.tts.stream(text="Hello!") as stream:
        async for chunk in stream:
            if done(chunk):
                break
    

#### __init__
    
    
    def __init__(async_iterator: AsyncIterator[bytes],
                 *,
                 on_close: Optional[Callable[[], Awaitable[None]]] = None,
                 headers: Optional[httpx.Headers] = None)
    

Initialize the async audio iterator wrapper. **Arguments** :

  * `async_iterator` \- The underlying async iterator of audio bytes
  * `on_close` \- Awaited by aclose() to release the underlying resource, for example the open HTTP response
  * `headers` \- Headers of the HTTP response that opened the stream



#### __aiter__
    
    
    def __aiter__() -> AsyncIterator[bytes]
    

Allow direct async iteration over audio chunks.

#### aclose
    
    
    async def aclose() -> None
    

Stop the stream and release the underlying connection. Safe to call more than once, and before iteration has started.

#### collect
    
    
    async def collect() -> bytes
    

Collect all audio chunks into a single bytes object. This consumes the async iterator and returns all audio data as bytes. After calling this method, the iterator cannot be used again. **Returns** : Complete audio data as bytes **Examples** :
    
    
    stream = await client.tts.stream(text="Hello!")
    audio = await stream.collect()
    with open("output.mp3", "wb") as f:
        f.write(audio)
    

## _Timeline Objects
    
    
    class _Timeline()
    

Keeps the newest timing snapshot of every text chunk.

#### duration
    
    
    @property
    def duration() -> Optional[float]
    

End of the last text chunk, or None when the API did not report it. The API reports audio length only inside timing snapshots. Without a snapshot for the last chunk, the end of the audio is unknown: earlier chunks would give a length that is too short, and no chunk gives none.

## TTSTimestampStream Objects
    
    
    class TTSTimestampStream()
    

Sync stream of text-to-speech audio with timestamps. Iterating yields `TTSTimestampEvent` objects as the server produces them. While you iterate, `segments` holds the timings received so far, measured from the start of the complete audio. Alternatively, call `collect()` instead of iterating to get the complete audio with its final timings. **Examples** :
    
    
    from fishaudio import FishAudio
    
    client = FishAudio(api_key="...")
    
    # Play audio as it arrives and keep the timings up to date
    with client.tts.stream_with_timestamps(text="Hello world") as stream:
        for event in stream:
            player.write(event.audio)
            show_captions(stream.segments)
    
    # Or collect everything at once
    result = client.tts.stream_with_timestamps(text="Hello world").collect()
    

#### __init__
    
    
    def __init__(iterator: Iterator[TTSTimestampEvent],
                 *,
                 on_close: Optional[Callable[[], None]] = None,
                 headers: Optional[httpx.Headers] = None)
    

Initialize the stream. **Arguments** :

  * `iterator` \- The underlying iterator of events
  * `on_close` \- Called by close() to release the underlying resource, for example the open HTTP response
  * `headers` \- Headers of the HTTP response that opened the stream



#### segments
    
    
    @property
    def segments() -> list[TTSTimestampSegment]
    

Timings received so far, in speaking order. Times are in seconds from the start of the complete audio. Entries near the end can still be corrected by later events, so read this again after each event instead of appending to an earlier copy. Empty until the first timings arrive, and it stays empty when the API has no timings for the text (for example text without words). The audio still arrives in full.

#### close
    
    
    def close() -> None
    

Stop the stream and release the underlying connection. Safe to call more than once, and before iteration has started.

#### collect
    
    
    def collect() -> TTSTimestampResult
    

Read the whole stream and return the complete audio with its timings. Call this instead of iterating, not after it. Events that were already yielded are not kept, so the complete audio can no longer be returned once iteration has started; in that case use the audio you received and read `segments` when the stream ends. **Returns** : TTSTimestampResult with the complete audio and final timings. When the API has no timings for the text, `segments` is empty and `duration` is None; the audio is still complete. **Raises** :

  * `RuntimeError` \- If iteration has already started



## AsyncTTSTimestampStream Objects
    
    
    class AsyncTTSTimestampStream()
    

Async stream of text-to-speech audio with timestamps. Iterating yields `TTSTimestampEvent` objects as the server produces them. While you iterate, `segments` holds the timings received so far, measured from the start of the complete audio. Alternatively, call `collect()` instead of iterating to get the complete audio with its final timings. **Examples** :
    
    
    from fishaudio import AsyncFishAudio
    
    client = AsyncFishAudio(api_key="...")
    
    # Play audio as it arrives and keep the timings up to date
    async with await client.tts.stream_with_timestamps(text="Hello world") as stream:
        async for event in stream:
            await player.write(event.audio)
            show_captions(stream.segments)
    
    # Or collect everything at once
    stream = await client.tts.stream_with_timestamps(text="Hello world")
    result = await stream.collect()
    

#### __init__
    
    
    def __init__(async_iterator: AsyncIterator[TTSTimestampEvent],
                 *,
                 on_close: Optional[Callable[[], Awaitable[None]]] = None,
                 headers: Optional[httpx.Headers] = None)
    

Initialize the stream. **Arguments** :

  * `async_iterator` \- The underlying async iterator of events
  * `on_close` \- Awaited by aclose() to release the underlying resource, for example the open HTTP response
  * `headers` \- Headers of the HTTP response that opened the stream



#### segments
    
    
    @property
    def segments() -> list[TTSTimestampSegment]
    

Timings received so far, in speaking order. Times are in seconds from the start of the complete audio. Entries near the end can still be corrected by later events, so read this again after each event instead of appending to an earlier copy. Empty until the first timings arrive, and it stays empty when the API has no timings for the text (for example text without words). The audio still arrives in full.

#### aclose
    
    
    async def aclose() -> None
    

Stop the stream and release the underlying connection. Safe to call more than once, and before iteration has started.

#### collect
    
    
    async def collect() -> TTSTimestampResult
    

Read the whole stream and return the complete audio with its timings. Call this instead of iterating, not after it. Events that were already yielded are not kept, so the complete audio can no longer be returned once iteration has started; in that case use the audio you received and read `segments` when the stream ends. **Returns** : TTSTimestampResult with the complete audio and final timings. When the API has no timings for the text, `segments` is empty and `duration` is None; the audio is still complete. **Raises** :

  * `RuntimeError` \- If iteration has already started



# fishaudio.core._ws_utils

Internal helpers for synchronous httpx-ws sessions.

#### interrupt_writes
    
    
    def interrupt_writes(ws: Any) -> None
    

Make a socket write that is blocked in another thread fail now. A write blocks for as long as the peer does not read, and httpx-ws holds its write lock meanwhile, so nothing else can be sent either, not even the close frame. Shutting the socket down is the only way to end that from outside.

#### drain_reader
    
    
    def drain_reader(ws: Any) -> None
    

Send the close frame, shut the socket down, and wait for httpx-ws’s reader thread to exit before the session’s own `close()` frees the fd. Why this is needed (Linux only in practice): httpx-ws’s sync `WebSocketSession` reads on a background thread and closes the socket from the calling thread. A read that has _not started yet_ is harmless: CPython’s `SSLSocket._real_close` sets `_sslobj = None` before closing the fd, so a later read falls through to `socket.recv` on fd `-1` and fails with `EBADF`. The problem is the read that is _already in flight_. On Linux, `close()` does not interrupt a thread blocked in `recv()`. OpenSSL (with read_ahead off) fetches a TLS record header and body with separate `read(fd)` calls on the fd number cached in its BIO, so when the server’s close-frame reply arrives the second `read()` can land on a brand-new connection that has since reused the same fd number, and that new session fails with `[SSL: WRONG_VERSION_NUMBER]` or a similar TLS error. macOS wakes the blocked reader with `EBADF` on `close()`, so it is unaffected. The fix is to end the in-flight read _before_ the fd is freed: send the close frame (so the server still sees a clean 1000 close rather than 1006; a peer that has stopped reading does not get one, see below), then `shutdown(SHUT_RDWR)` the socket, which wakes the blocked reader with EOF, and join the reader thread. The later `close()` sees `LOCAL_CLOSING` and skips sending a second frame. Residual risk: if httpx-ws has already closed the socket on one of its own error paths (keepalive ping timeout, or a sender `WriteError` triggering `close()`), the fd is already freed, `shutdown()` fails with `EBADF`, and the in-flight read can still race. That can only be fixed inside httpx-ws’s `close()`.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/python/core.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/python/core)

[Types](https://docs.fish.audio/api-reference/sdk/python/types)[Utils](https://docs.fish.audio/api-reference/sdk/python/utils)
